# Security

This file is the durable record for the toolchain's supply-chain policy and
for deliberate exceptions to it. Decisions that would otherwise live only in a
shell history or a chat belong here.

## Policy

The default is a **14-day minimum release age**:

| Manager | Setting | Location |
| --- | --- | --- |
| mise | `minimum_release_age = "14d"` | `~/.config/mise/config.toml`, set by `template/setup-mise.sh` |
| npm | `min-release-age=14` | dotfiles `.npmrc` |
| pnpm | `minimumReleaseAge: 20160` | dotfiles `pnpm.config.yaml` |
| uv | `exclude-newer = "14 days"` | dotfiles `uv.toml` |

A floating pin (`node@24`, `uv@0.13`) cannot resolve to a version younger than
the window. Exact versions and `mise.lock` entries are not filtered by mise;
npm/pnpm/uv apply their gate to the install itself, so an exact version younger
than the window needs a one-command override.

Prefer a one-command override over a persistent exclude. A persistent list
weakens the gate for every future version of that package; a one-shot command
is scoped to the change that needs it.

## Exception log

All dates UTC. "Gate opens" is the first day the version passes the 14-day
window.

| Date | Component | Exception | Reason | Gate opens | Status |
| --- | --- | --- | --- | --- | --- |
| 2026-11-05 | uv `0.12` -> `0.13.5` | none; minor pin bump | GHSA-hq85-5cpj-mr62 / PYSEC-2026-4321: the vendored CA store trusted a compromised eMudhra/emSign root. Fixed in 0.13.4. | already eligible | installed; pin committed in `setup-mise.sh` |
| 2026-11-05 | Python `3.14.9` -> `3.14.10` | `mise upgrade --minimum-release-age 0s python` | CVE-2026-115557 (compromised-cert denylist; NVD 9.4) and CVE-2026-114583 (`tarfile.tar_filter` traversal; NVD 6.9). | 2026-11-08 | installed; exception ages out |
| 2026-11-05 | Terraform `1.16.6` -> `1.16.7` | none; eligible | Built with Go 1.26.10, which includes GO-2026-6809 / CVE-2026-111943 (eMudhra CA denylist). | already eligible | installed |
| 2026-11-05 | kubectl `1.37.1` -> `1.37.2` | `mise upgrade --minimum-release-age 0s kubectl` | Rebuilt with Go 1.26.10 for GO-2026-6809; the gate would have delayed it. | 2026-11-11 | installed via one-shot |
| 2026-11-05 | Flux `2.8.7` / `2.9.6` -> `2.10.0` | `mise upgrade --minimum-release-age 0s flux2` | Rebuilt with Go 1.27.3 for GO-2026-6809. Host pin also corrected from exact `2.8.7` to `2`. | 2026-11-09 | installed via one-shot |
| 2026-11-05 | Pi `1.1.0` -> `1.5.0` | exact pin, plus `npm_config_min_release_age=0` for the install | 1.1.0 bundled `undici 8.10.2` (8 advisories, including the TLS certificate-validation bypass GHSA-2m5v-pch6-74hx) and `minimatch 10.2.6` (ReDoS GHSA-g3hv-75wg-m249). 1.5.0 pins `undici 8.12.3` and `minimatch 11.0.3`. | 2026-11-16 | installed; review by 2026-11-16 |
| 2026-11-05 | Node `24.22.1` | none | Already the 2026-10-21 security release, including the eMudhra ca-cert update. The next security release is 2026-11-11. | next release 2026-11-25 | monitoring |
| 2026-11-25 | helm `4.3.1` -> `4.3.2` | `mise upgrade --minimum-release-age 0s helm` | Rebuilt with Go 1.27.4 for GO-2026-6859 (`net/http` `MaxBytesReader` header race); the gate would have delayed it two days. | 2026-11-27 | installed via one-shot |
| 2026-11-25 | Flux `2.10.0` -> `2.10.1` | `mise upgrade --minimum-release-age 0s flux2` | Rebuilt with Go 1.27.4 for GO-2026-6859. The CI runner installs fresh from the floating `flux2@2` pin, so it stays on the Go 1.27.3 build until the gate opens; that window is carried as a dated line in the scan baseline. | 2026-12-04 | installed via one-shot |
| 2026-11-25 | flate `0.6.5` -> `0.8.0` | exact pin `github:home-operations/flate@0.8.0` | 0.8.0 is the first release built with Go 1.27.4 (GO-2026-6859); 0.6.5 shipped Go 1.27.0. Not a gate override by choice — exact pins bypass `minimum_release_age` by design — and it is also the only working form: `@0.8` is unresolvable while 0.8.0 is inside the window. | 2026-12-03 | installed; relax to `0.8` on 2026-12-03 |

| 2026-12-22 | fzf `0.74.5` -> `0.76.0` | exact pin `fzf@0.76.0`, plus `mise use --minimum-release-age 0s` for the install | 0.76.0 is the first release built with Go 1.27.5, clearing the six 2026-12-08 `net/http` advisories for fzf (0.74.5 shipped Go 1.27.2). Exact-pinned for the same reason as flate: `@0.76` resolves to nothing while 0.76.0 sits inside the window. | 2026-12-28 | installed; relax to `0.76` on 2026-12-28 |
| 2026-12-22 | kubectl `1.37.2` -> `1.37.4` | `mise upgrade --minimum-release-age 0s kubectl` | Rebuilt with Go 1.26.11 — **not** a fix for the 2026-12-08 advisories (that needs 1.26.12). Taken because the floating `kubectl@1.37` pin puts the CI runner on it on 2026-12-23 anyway, and the baseline has to name the build the gate will actually see. | 2026-12-23 | installed via one-shot |
| 2026-12-22 | flate `0.8.0` -> `0.8.2` | none; pin relaxed | The 2026-11-25 exact pin was for the Go 1.27.4 rebuild; relaxed to `0.8` once its 2026-12-03 gate date had passed, and a fresh install now resolves 0.8.2 (still Go 1.27.4, so no key change). | already eligible | installed; pin relaxed in `setup-mise.sh` |

Notes:

- The Python and kubectl/Flux one-shot installs are not downgraded by later
  `mise upgrade` runs; the exception expires when the version ages past the
  window.
- The Pi bump is an exact-pin exception, not a gate override: exact pins bypass
  `minimum_release_age` by design. The npm gate was separately overridden for
  the install because 1.5.0 was three days old.
- The flate bump is the same exact-pin form as Pi, for a different reason: the
  new minor's only release is inside the window, so the floating form resolves
  to nothing and fails the install step outright rather than lagging behind it
  (verified 2026-11-25). Relax it to `0.8` when the gate admits 0.8.0.
- Pi 1.5.0's installed dependency tree was scanned with OSV: 0 hits across 126
  packages. A fresh Pi session is required to pick it up.

## Supply-chain controls

Added on 2026-11-05/06:

- **DevPod CLI**: pinned to `v0.6.15`. Every bootstrap hashes the installed
  `/usr/local/bin/devpod` against the per-arch SHA-256 hardcoded in
  `lib/common.sh` and replaces it on mismatch, so hosts bootstrapped before the
  pin are verified too; a devpod installed elsewhere is left alone with a
  warning. The stable pin deliberately wins over a newer or alpha build at that
  path. Upstream publishes no CLI checksum file or attestation. armv7 fails
  closed, as no asset is published.
- **mise**: bootstrapped from a pinned release; the `.tar.gz` archive is
  verified against a SHA-256 hardcoded in `template/setup-mise.sh`, with the
  official installer as the fallback for an unknown arch or a failed download.
  The archive hash covers first install; after that the self-updated binary
  tracks the release channel, held to releases older than 14 days via
  `self_update.minimum_release_age` (`self_update.auto = true`). The fallback
  verifies against the release's own `SHASUMS256.txt` (same origin as the
  archive), so it detects transport corruption, not a swapped release.
- **Dependabot / GitHub Actions**: `.github/dependabot.yml` covers the
  devcontainer definition and GitHub Actions. The workflow action
  (`actions/checkout`) is pinned by commit SHA with a version comment, and the
  Dependabot `github-actions` ecosystem updates it.
- **Devcontainer features**: refs pinned to exact tags and tool versions
  (`docker-outside-of-docker:1.10.1` -> moby 29.9.2, buildx 0.38.1, compose
  v2; `github-cli:1.1.3` -> gh 2.97.0). The base image stays `ubuntu-24.04`.
- **Skill packs**: pinned to commit SHAs; `--ref` rejects a non-SHA value.
- **ca-certificates**: upgraded explicitly on host bootstrap and container
  post-create (GO-2026-6809 mitigation for tools built below Go 1.26.10).
- **Toolchain pins**: uv moved to 0.13 and Pi to 1.5.0 in
  `template/setup-mise.sh`, committing the exception-log entries above.

## Accepted or deferred risk

These are known and not blocked on a decision. Review them at the next monthly
security pass.

- **Go tools without a fixed release — second round.** The 2026-12-08 Go
  release (1.27.5 / 1.26.12) fixes six `net/http` advisories: GO-2026-7037,
  -7038, -7039, -7049, -7051 and -7052 (allocation and CPU exhaustion in media
  type parsing, IDNA, `ReverseProxy` trailers and proxy connection pooling). As
  of 2026-12-22 **no upstream release carries the fix** for `helm` (4.3.3,
  Go 1.27.4), `flux2` (2.10.2, Go 1.27.4), `flate` (0.8.2, Go 1.27.4),
  `lazygit` (0.68.0, Go 1.27.4), `kubectl` (1.37.4, Go 1.26.11), `terraform`
  (1.16.7, Go 1.26.10), `k9s` (0.51.0, Go 1.26.1) or `sops` (3.13.3,
  Go 1.26.5) — each newest release read with `go version -m`, and `helm 4.3.3`,
  `flate 0.8.2`, `k9s 0.60.0` and `terraform 1.17.3` predate the Go release
  outright, so they cannot carry it at all. `fzf` is the exception and was
  bumped to 0.76.0 (Go 1.27.5) on 2026-12-22, which also closes the
  GO-2026-6859 round that opened this work.
  Reachability rests on the same argument as that round: every one of the six
  is a *server*-side `net/http` pattern, and these are interactive CLIs, not
  servers. Expect the baseline keys to shift as upstream patches land; refresh
  them at the next monthly pass, or sooner if a rebuild appears.
- **The 1.26 branch is only partly gated.** The vuln DB index carries a 1.26.12
  fix for GO-2026-7051/-7052, so those two do gate on the 1.26-built tools; for
  GO-2026-7037/-7038/-7039/-7049 it carries only the 1.27.5 fix, so a 1.26
  build surfaces as a non-gating `unevaluated` entry. Same under-reporting
  shape as the GO-2026-6859 round: affected, and the gate does not say so.
- **The GO-2026-6809 mitigation still stands for that advisory:** neither the
  Fedora 44 bundle nor the Ubuntu 24.04 devcontainer base image trusts
  `emSign ECC Root CA - G3`, the root named in the uv advisory, so that chain
  is not trusted here. Keep `ca-certificates` current.
- **Go transitive dependencies.** The same binaries bundle older `x/net`,
  `x/crypto`, `go-jose`, and (in Flux 2.8.x) Helm/go-git/containerd modules
  with module-level OSV hits. Reachability is not established. Flux 2.10.0,
  kubectl 1.37.2, and Terraform 1.16.7 cut the exposure substantially; the
  remaining hits are upstream build choices, not local pins.
- **Mason-installed tools.** The scan reads the installed Mason packages and
  reports advisories in their dependency trees and Go build versions; these
  are **report-only**, not part of the gate, because Mason is host-local. As of
  2026-11-06: `undici 6.26.0` in a Mason tree carries
  GHSA-2m5v-pch6-74hx, the same TLS-validation-bypass advisory that motivated
  the Pi 1.5.0 bump; plus transitive npm hits (`brace-expansion`, `fast-uri`,
  `glob`, `ip-address`, `katex`, `markdown-it`, `minimatch`,
  `postcss-selector-parser`, `smol-toml`, `tar`, `toml`, `zod`) and Go stdlib
  build versions below the fix threshold in `helm-ls`, `terraform-ls`,
  `tflint`, `shfmt`, and `golangci-lint`. Reachability is not established; the
  fix path is `:MasonUpdate` or a reinstall of the affected tool. Review at the
  next monthly pass. `ruff`, `stylua`, `taplo`, `hadolint`, `shellcheck`,
  `lua-language-server`, `marksman`, and `js-debug-adapter` ship no
  machine-readable manifest and stay manual.
- **Exact pins do not move.** `pi` and `pi-venice` are exact, and Pi is the hot
  target; review monthly (Pi review date above). `sops` and `flate` float at
  their minor boundary again, so the 14-day gate covers their patches.
- **Host config.** Reconciled on 2026-11-06: `sops = "3.13"`,
  `github:home-operations/flate = "0.6"`, and the self-update settings are in
  `~/.config/mise/config.toml`. Keep it matching `template/setup-mise.sh`.
- **Open item.** The devcontainer base image is still a tag (`ubuntu-24.04`);
  a digest pin is not in place. The features and their tool versions are
  pinned, the mise installer is pinned and verified, and the workflow runs the
  scan on the declared pins.

## Verification

Checked on 2026-11-05 in a freshly activated shell:

```text
mise settings get minimum_release_age   -> 14d
mise settings get locked_scopes         -> ["project"]
uv --version                            -> 0.13.5
python3 -VV                             -> 3.14.10
terraform version                       -> 1.16.7 (go1.26.10)
kubectl version --client                -> v1.37.2
flux --version                          -> 2.10.0
pi --version                            -> 1.5.0
devpod version                          -> v0.6.15
node --version                          -> v24.22.1
go version                              -> go1.27.3
```

Checked on 2026-11-25 for the GO-2026-6859 rebuilds — the values are the
build versions from `go version -m`, which is what the scan gates on:

```text
helm 4.3.2    -> go1.27.4
flux 2.10.1   -> go1.27.4
flate 0.8.0   -> go1.27.4
fzf 0.74.5    -> go1.27.2 (no 1.27.4 build exists)
go version    -> go1.27.3
```

The host `go` stays at 1.27.3. Nothing in this repository compiles cgo, so the
open `LDFLAGS` regression is inert here (golang/go#83307, still open and
milestoned Go 1.28; its narrower #83136 — Rust static libraries — was fixed in
1.27.5), and the host compiles no Go either: the toolchain is used to read
build metadata. The CI runner resolves the floating `go@1.27` pin, which on
2026-12-22 is still 1.27.4, with 1.27.5 becoming eligible as its 14-day window
closes the same day.

Checked on 2026-12-22 for the six `net/http` advisories fixed in Go 1.27.5 /
1.26.12 — build versions from `go version -m`, which is what the scan gates on:

```text
fzf 0.76.0        -> go1.27.5   (the only tool on a fixed build)
helm 4.3.3        -> go1.27.4
flux 2.10.1       -> go1.27.4   (2.10.2 is also Go 1.27.4; CI takes it 2026-12-24)
flate 0.8.2       -> go1.27.4
kubectl 1.37.4    -> go1.26.11
terraform 1.16.7  -> go1.26.10
k9s 0.51.0        -> go1.26.1
sops 3.13.3       -> go1.26.5
lazygit 0.66.2    -> go1.26.9
```

## Scan baseline

`scripts/security-scan.py` reads the block below. A finding listed here is
expected and does not fail the gate; a finding not listed does. Keys are
precise — `<section>|<identity>|<advisory-id>` — so a new advisory on the same
build, or the same advisory on a new build, is a new key. Stale keys (listed
but no longer reported) are printed without failing, so a pin bump flags the
line to remove. Mason findings — npm/pip transitive versions and Mason-only Go
build versions — are report-only and are not listed. Regenerate the current
keys with `scripts/security-scan.py --print-keys`.

<!-- security-scan-accepted
stdlib|go1.26.1|GO-2026-4864
stdlib|go1.26.1|GO-2026-4865
stdlib|go1.26.1|GO-2026-4866
stdlib|go1.26.1|GO-2026-4869
stdlib|go1.26.1|GO-2026-4870
stdlib|go1.26.1|GO-2026-4918
stdlib|go1.26.1|GO-2026-4946
stdlib|go1.26.1|GO-2026-4947
stdlib|go1.26.1|GO-2026-4971
stdlib|go1.26.1|GO-2026-4976
stdlib|go1.26.1|GO-2026-4977
stdlib|go1.26.1|GO-2026-4980
stdlib|go1.26.1|GO-2026-4981
stdlib|go1.26.1|GO-2026-4982
stdlib|go1.26.1|GO-2026-4986
stdlib|go1.26.1|GO-2026-5037
stdlib|go1.26.1|GO-2026-5038
stdlib|go1.26.1|GO-2026-5039
stdlib|go1.26.1|GO-2026-6603
stdlib|go1.26.1|GO-2026-6610
stdlib|go1.26.1|GO-2026-6611
stdlib|go1.26.1|GO-2026-6612
stdlib|go1.26.1|GO-2026-6617
stdlib|go1.26.5|GO-2026-6603
stdlib|go1.26.5|GO-2026-6610
stdlib|go1.26.5|GO-2026-6611
stdlib|go1.26.5|GO-2026-6612
stdlib|go1.26.5|GO-2026-6617
# GO-2026-6859 is cleared: `fzf 0.76.0` ships Go 1.27.5, and 0.75.0's Go
# 1.27.3 had already cleared GO-2026-6809, so no 1.27.2 build remains.
#
# The 2026-12-08 Go release fixes six net/http advisories (GO-2026-7037,
# -7038, -7039, -7049, -7051, -7052). No upstream release below carries the fix
# yet, so the build versions actually in use are listed. Verified 2026-12-22 by
# reading each tool's newest release with `go version -m`: fzf 0.76.0 is the
# only tool on a fixed build. Tool -> build version:
#   k9s 0.51.0 -> 1.26.1       sops 3.13.3 -> 1.26.5
#   lazygit 0.66.2 -> 1.26.9   terraform 1.16.7 -> 1.26.10
#   kubectl 1.37.4 -> 1.26.11  helm 4.3.3 / flux2 / flate 0.8.2 -> 1.27.4
stdlib|go1.26.1|GO-2026-7051
stdlib|go1.26.1|GO-2026-7052
stdlib|go1.26.5|GO-2026-7051
stdlib|go1.26.5|GO-2026-7052
stdlib|go1.26.9|GO-2026-7051
stdlib|go1.26.9|GO-2026-7052
stdlib|go1.26.10|GO-2026-7051
stdlib|go1.26.10|GO-2026-7052
stdlib|go1.26.11|GO-2026-7051
stdlib|go1.26.11|GO-2026-7052
stdlib|go1.27.4|GO-2026-7037
stdlib|go1.27.4|GO-2026-7038
stdlib|go1.27.4|GO-2026-7039
stdlib|go1.27.4|GO-2026-7049
stdlib|go1.27.4|GO-2026-7051
stdlib|go1.27.4|GO-2026-7052
-->

## Recurring checks

Two-weekly, aligned with the 14-day gate:

```bash
scripts/security-scan.py                     # gate: fails only on a new (non-baseline) finding
scripts/security-scan.py --deep --warn-only  # deep triage report, never fails
scripts/security-scan.py --no-accepted       # strict: every finding fails
scripts/security-scan.py --print-keys        # regenerate the baseline block
```

The scan resolves the mise pins to the installed versions, queries OSV for
npm, PyPI, crates.io and Go modules, and checks each Go tool's stdlib build
version against the Go vuln DB. It also reads the installed Mason packages
(npm and pip manifests, plus each Go binary's build info). It prints manual
upstream links for the pins OSV cannot cover (node, python, neovim, herdr,
devcontainer features, skill packs, the base image, and Mason tools without a
manifest). It requires `mise` and `go` on PATH; a missing one is exit 2, not a
finding. A failed Go vuln index fetch or a missing `stdlib` entry fails the
run (exit 2) rather than reporting green; advisories the index cannot place on
the build's branch are printed as `UNEVALUATED` and are report-only.

`.github/workflows/security-scan.yml` runs the scan on the 1st and 15th and on
every pull request (required to merge); it fails only on a finding that is not in the baseline below, so the accepted
upstream build versions keep the job green while a genuinely new hit fails it.
It installs the pinned toolchain so floating pins resolve to real versions.
Mason coverage is not available there (Mason is a host-side nvim install) and
is report-only locally too, so the local run stays the complete one.
`.github/workflows/tests.yml` runs `tests/run.sh` on every push and pull
request, so the SHA-ref guard, the atomic skill checkout, and the scan's
fail-closed stdlib behaviour are enforced before merge. The scan itself only
runs on its schedule. `.github/dependabot.yml` opens version-update PRs for the
devcontainer definition and GitHub Actions; both workflows pin
`actions/checkout` by commit SHA and Dependabot keeps it current. Dependabot
follows upstream tags, the scan follows advisories.

## Adding an exception

1. Prefer a one-shot override: `mise upgrade --minimum-release-age 0s <tool>`,
   `npm install --min-release-age=0`,
   `pnpm install --config.minimumReleaseAge=0`, or
   `uv ... --exclude-newer false`.
2. Add a row to the exception log before or with the change: component,
   from/to version, advisory, reason, gate date, review date.
3. Use a persistent exclusion (`minimum_release_age_excludes`,
   `min-release-age-exclude`, `minimumReleaseAgeExclude`,
   `exclude-newer-package`) only when the same package repeatedly needs to
   lead the gate. Record why, and revisit it.
4. For exact pins, record the review date; the gate cannot protect them.

## References

- uv: <https://github.com/advisories/GHSA-hq85-5cpj-mr62>
- Go: GO-2026-6809 / CVE-2026-111943, <https://go.dev/issue/82345>
- Python: CVE-2026-115557, CVE-2026-114583
- Pi: GHSA-2m5v-pch6-74hx, GHSA-g3hv-75wg-m249
- Node.js October 2026 security release:
  <https://nodejs.org/en/blog/vulnerability/october-2026-security-releases>
