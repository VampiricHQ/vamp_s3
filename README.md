# vamp_s3

A Blood 0.0.24 connector for private objects in S3-compatible buckets. It signs one HTTPS request per operation using AWS Signature Version 4. Binary bodies stay as bytes throughout. The examples run offline with fictional credentials.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Choose a private bucket and configure your provider and credentials on the server.

From a generated app with S3 in `vamp docs extensions`, run

```sh
vamp add s3 --dry-run --json
vamp add s3
vamp check
vamp test
```

The starter adds `app/services/vamp_s3.blood` with an editable `S3Storage` provider for `vamp_server.BlobStorage`. It leaves the existing storage provider in place. For a standalone package or an older CLI, add just the connector.

```sh
blood pkg add github:VampiricHQ/vamp_s3@v0.0.1 --caps Clock,Fs,Net,Process,Random,Scheduler
blood pkg why vamp_s3
```

The package depends on Blood's `http` package. The host grants cover its network, TLS trust store, scheduling, randomness, process and clock requirements. The caller supplies `http.Client` and `std.sys.Clock`. There is no native extension. No operation reads a credentials file, environment variable or instance metadata service.

Generated Vampiric apps already include the HTTP grants. In a standalone package without a direct HTTP dependency, Blood also requires approval for each transitive dependency. Review the suggested grants, merge them into your existing `workspace.blood` or standalone `package.blood` and rerun the install. For Blood 0.0.24 the grant list is

```blood
    grants: [
        Grant { via: ["vamp_s3", "http"], caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] },
        Grant { via: ["vamp_s3", "http", "schedule"], caps: [.Clock] },
        Grant { via: ["vamp_s3", "http", "tls"], caps: [.Fs] },
        Grant { via: ["vamp_s3", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
```

The parent package must allow the same capabilities. If your app calls `http.Client.Stub` directly, declare `http` as a direct dependency and use the grant paths Blood reports for your workspace.

## Try a binary round trip

Add this test to the generated app, replacing `garden` with your namespace. Run it with `vamp test`.

```blood
namespace garden

test "round trip a small private object" {
    let site = vamp_s3.Config {
        endpoint: "https://objects.example", bucket: "journal", signing_region: "us-east-1",
    }
    let keys = vamp_s3.Credentials { access_key: "fixture", secret_key: "fictional" }
    provide { http.Client.Stub(.{}), std.sys.Clock.Fixed } {
        let path = "/journal/covers/blue%20hour.png"
        http.ClientStubCtrl.on_put(path, 200, "")
        http.ClientStubCtrl.on_bytes(.Get, .Exact { path: path.clone() }, 200, [0, 255, 3])
        http.ClientStubCtrl.on_delete(path, 204, "")
        let key = "covers/blue hour.png"
        vamp_s3.put_new(site, keys, key, [0, 255, 3])?
        assert vamp_s3.get(site, keys, key)? == [0u8, 255, 3]
        vamp_s3.delete(site, keys, key)?
        assert (try vamp_s3.get(site, keys, "../bad")) is .Err(.Key)
    }
}
```

## Use it with private attachments

Run `vamp generate storage --dry-run --json` first to inspect the framework's metadata, purge and route changes. Keep the authorization checks and private bucket policy. The provider takes only the opaque, server-generated storage key. Never use the original upload name as that key. In an app that installed the starter, this test exercises the provider layer itself.

```blood
namespace garden

test "private binary attachments use conditional S3 uploads" {
    let config = vamp_s3.Config { endpoint: "https://objects.example", bucket: "private-blobs", signing_region: "us-east-1" }
    let keys = vamp_s3.Credentials { access_key: "fixture", secret_key: "fictional" }
    let key = "0123456789abcdef0123456789abcdef0123456789abcdef"
    let path = "/private-blobs/$key"
    provide { http.Client.Stub(.{}), std.sys.Clock.Fixed, S3Storage(config, keys) } {
        http.ClientStubCtrl.on_put(path, 200, "")
        http.ClientStubCtrl.on_bytes(.Get, .Exact { path: path.clone() }, 200, [0, 255, 3])
        http.ClientStubCtrl.on_delete(path, 204, "")
        assert (try vamp_server.BlobStorage.put("../wrong", [])) is .Err(.Key)
        vamp_server.BlobStorage.put(key, [0, 255, 3])?
        assert vamp_server.BlobStorage.read(key)? == [0u8, 255, 3]
        vamp_server.BlobStorage.remove(key)?
        let calls = http.ClientStubCtrl.requests()
        assert calls.len() == 3
        assert calls[0].headers.get("if-none-match") == .Some("*")
    }
}
```

Use the same provider and bucket for uploads, authorized downloads and the purge worker. The existing framework stages an upload inside a database write transaction. Network latency can hold that transaction open. Review lock times, cleanup after an uncertain result and retry behavior in an isolated environment before enabling remote storage. An S3-compatible service must honor `If-None-Match: *` for this provider to preserve immutable keys.

## Request contract

- Use a trusted lower-case HTTPS endpoint without a path or trailing slash. Omit the default port. Path addressing sends `/bucket/key`. For a bucket on a dedicated hostname, use `addressing: .VirtualHost` with a single-label bucket and the base endpoint, for example `https://s3.us-east-1.amazonaws.com`. This produces `bucket.s3.us-east-1.amazonaws.com`.
- Supply a raw UTF-8 key of 1 to 1,024 bytes. Each segment is escaped once, including literal percent signs. Repeated slashes are preserved. ASCII controls and dot segments are rejected.
- Supply the provider's signing region and server-side access and secret keys. Temporary credentials also require `session_token`. Refresh them outside the connector. Keep credentials, request headers and object contents out of logs. Use an accurate UTC clock and a single-hop client that preserves the signed host, path, headers and body. Disable redirect and request-rewriting middleware.
- [PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html) uses `put` for an ordinary write and `put_new` for a conditional create. A failed create precondition returns `.Exists`. A 409 conflict stays visible to the caller. [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) requires a complete 200 response and reports a 404 as `.NotFound`. [DeleteObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObject.html) requires 204. A versioned bucket may retain prior versions.
- Uploads and downloads are buffered, with an 8 MiB default and a 64 MiB configuration ceiling. The attachment provider keeps the framework's 8 MiB cap. Unexpected statuses return `.Rejected { status }`. Transport failures omit response details. Reconcile ambiguous writes before retrying. Multipart uploads, listings, presigned URLs, bucket administration and deleting specific versions remain outside the connector.

## Versioned objects in the development checkout

The following functions require the local [version operations](versions.blood). The published `v0.0.1` package has only the original operations. Enable versioning on a private bucket and verify the provider enforces conditional creates before relying on this workflow.

1. Call `put_new_version(config, keys, key, bytes)` for a conditional write. Record the returned opaque ID alongside your key and expected digest. Check the exact version before publishing that record.
2. After a lost reply or a pre-existing object, call `get_current_version(config, keys, key)`. Verify the returned `body` against your independent inventory. Use its `version` only after an exact read verifies the same content.
3. Call `get_version(config, keys, key, version)` with the raw ID for later reads. This signs the encoded `versionId` query and compares the response version to the requested ID. A missing or changed version fails without fetching the latest bytes.

`VersionError.Provider` wraps the original `S3Error`. A missing, repeated, empty or null version header returns `InvalidVersion`. Accepted IDs are 1–1,024 printable ASCII bytes without whitespace or commas. An exact read with the wrong version header returns `VersionMismatch`. A write followed by an invalid response might still have created an object. Reconcile it before retrying.

## Verification and limits

Run `blood check --frozen`, `blood lint`, `blood test` and `blood test --engine native`. The two signature tests use the [public AWS GET and PUT examples](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sig-v4-header-based-auth.html) with the published example key pair. Transport tests use `http.Client.Stub`. No real account, endpoint or credentials were used. Blood 0.0.24 describes its TLS and cryptography as unaudited pre-alpha. Treat this package as experimental.

To remove it, migrate or preserve any stored objects first. Replace the provider in the app and workers, remove the editable starter and its callers, run `blood pkg remove vamp_s3` and review the lockfile. Keep applied storage migrations.

## Roadmap

- [x] Publish conditional versioned writes, current-version inspection and exact-version reads on the development branch.
- [ ] Qualify historical reads and conditional writes against an authorized regional Spaces test bucket, including scoped credentials, a lost reply and a denied version read. Release the versioned contract after provider verification.
