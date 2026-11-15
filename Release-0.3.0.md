# Release 0.3.0 verification

Published artifact [Full GitHub 0.3.0](https://github.com/thinkhome-org/full-github/releases/tag/v0.3.0).

| Evidence | Result |
| --- | --- |
| Source commit | 2c4d3c8fd3e4529fc2b28cf02de3df0b955562a6 |
| CI release run | [43680437733](https://github.com/thinkhome-org/full-github/actions/runs/43680437733) |
| Build job | Success |
| Publish job | Success |
| ZIP SHA-256 | d0a496883319453f8eed515289ce73b1b8c74076ab76699b652f8b11e4770cbe |
| Downloaded checksum | Matched |
| ZIP integrity and hidden manifests | Verified |
| Full original schema source digest | Matched |
| GitHub build provenance | Verified with expected release workflow and hosted-runner constraint |
| Native release attestation | gh release verify succeeded |
| Native release state | Published, stable, immutable |
| Installed package tests | 49 passed |
| Fresh Codex session | Loaded 0.3.0, inspected nested configuration and collected all 12 repository labels |
| Q&A participation form | Actual GitHub UI loaded expected fields, category and question label |
| Human entry point | [Pinned discussion 10](https://github.com/thinkhome-org/full-github/discussions/10) |
| Historical work | [Issue 9](https://github.com/thinkhome-org/full-github/issues/9), [PR 11](https://github.com/thinkhome-org/full-github/pull/11) |

## Reproduce integrity verification

Download the ZIP and checksum from the release.

```sh
gh attestation verify full-github-0.3.0.zip --repo thinkhome-org/full-github --signer-workflow thinkhome-org/full-github/.github/workflows/release.yml --deny-self-hosted-runners
gh release verify v0.3.0 --repo thinkhome-org/full-github
```

The read-only fresh Codex test distinguished provider defaults from actual target configuration and CLI success from read-back evidence and human approval. Runtime mutation/read-back verification was exercised separately through the executor and native GitHub records.

Native release immutability freezes the published tag/assets. Corrections use a new version. The local execution journal retains attempts/results and later verification references, with payloads and header values excluded.

Host-specific administrative permissions and paid/enterprise entitlements remain target-specific. Consult [[Verification]] and [[Configuration]] for source and execution boundaries. This receipt records this released artifact and its observed verification.
