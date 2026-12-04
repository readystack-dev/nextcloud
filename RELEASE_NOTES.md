# Nextcloud v35.0.3 — ReadyStack release `v35.0.3-CE-ubuntu24.04-r8`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/nextcloud:v35.0.3-CE-ubuntu24.04-r8` (linux/amd64). Index digest `sha256:04fe175ba5988e63ec3876cf821e50df864ba8d033fb94fb5b2762a6191e4583` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:d8ef337f793ec7d45c032b9244a4cd28cfc2c95b8080d555515613579e5cbd05` [`TARGET_DIGEST.txt`].
- **Upstream:** Nextcloud v35.0.3 built from source at `v35.0.3` of https://github.com/nextcloud/server — upstream notes: https://github.com/nextcloud/server/releases/tag/v35.0.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `www-data`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v35.0.3-CE-ubuntu24.04-r7`.

## What changed in this release

- Upstream version unchanged (v35.0.3); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `symfony/http-foundation` at least `7.4.23` (shipped: `v7.4.23`)
- Nextcloud v35.0.3 is unchanged from the release this supersedes (v35.0.3-CE-ubuntu24.04-r7); this release rebuilds it. Settings, ports and data volumes are those of v35.0.3-CE-ubuntu24.04-r7: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `www-data` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nextcloud:v35.0.3-CE-ubuntu24.04-r8` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Without NEXTCLOUD_ADMIN_USER/NEXTCLOUD_ADMIN_PASSWORD, the web installer lets whoever reaches it first create the administrator. Set them, or install before exposing the port.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:d8ef337f793ec7d45c032b9244a4cd28cfc2c95b8080d555515613579e5cbd05`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /status.php` (200), `GET /robots.txt` (200), `GET /index.php/login` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-nextcloud-d25dfb1f5e`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/nextcloud:v35.0.3-CE-ubuntu24.04-r8
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

