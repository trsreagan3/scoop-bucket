# trsreagan3/scoop-bucket

Scoop bucket for the [Bounce suite](https://github.com/trsreagan3/iam-roles) — agent-safety proxies for AWS, Kubernetes, SQL, and HTTP.

## Add this bucket

```powershell
scoop bucket add trsreagan3 https://github.com/trsreagan3/scoop-bucket
```

## Available packages

| Package | Description |
|---------|-------------|
| `kbounce` | Kubernetes API-call gating proxy |
| `dbounce` | SQL-wire-protocol safety proxy (PostgreSQL + MySQL) |
| `gbounce` | Generic HTTP/HTTPS forward-proxy safety layer |
| `ibounce` | AWS API-call gating proxy (use `pip install iam-jit` on Windows for v1.0) |

## Install

```powershell
scoop install trsreagan3/kbounce
scoop install trsreagan3/dbounce
scoop install trsreagan3/gbounce
```

## Status

Manifests are scaffolds with placeholder hashes pending v1.0.0 tags. goreleaser
will auto-update manifests and open PRs when tags are cut. See
[docs/INSTALL-SCOOP.md](https://github.com/trsreagan3/iam-roles/blob/main/docs/INSTALL-SCOOP.md)
for details.

Per [[vendor-integration-claim-qualifier]]: bucket structure is correct; not yet
submitted to the main Scoop bucket registry.
