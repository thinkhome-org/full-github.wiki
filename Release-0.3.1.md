# Release 0.3.1 verification

Published artifact [Full GitHub 0.3.1](https://github.com/thinkhome-org/full-github/releases/tag/v0.3.1).

Three additional independent agents reviewed runtime behavior, configuration guidance and delivery. All twelve concrete findings were corrected. See the [review record](https://github.com/thinkhome-org/full-github/blob/main/docs/REVIEW-0.3.1.md).

| Evidence | Result |
| --- | --- |
| Reviewed PR | [13](https://github.com/thinkhome-org/full-github/pull/13) |
| Source commit | 6121ec0e81e4f58b3b3d77ce871dac4a07676e4b |
| Release workflow | [43713048912](https://github.com/thinkhome-org/full-github/actions/runs/43713048912), build and publish succeeded |
| PR checks and CodeQL | Passed |
| ZIP SHA-256 | cd5f59082c396fa9f7f915a1b41eb96cbf96db93b8a5e62ad9f4eb94bee6bf94 |
| Downloaded checksum and ZIP CRC | Matched |
| Archive source identity | Matched reviewed commit and peeled tag |
| Hidden plugin manifest | Version 0.3.1 verified |
| Full original OpenAPI digest | f7a3de68869181d34b232d88840d31f8157ade45cad1746eaab90cd3c801b31c, matched downloaded schema |
| Build provenance | Verified expected Release workflow and hosted-runner constraint |
| Native immutable release | gh release verify passed; API confirmed immutable, stable and published |
| Release notes | Installation, validation, limitations and generated change history present |
| Codex marketplace installation | Upgraded to 0.3.1 successfully |
| Installed regression suite | 65 tests passed |
| Installed registry and generated documentation | Passed |
| Installed runtime smoke | Timezone options and nested repository schema inspected; authenticated repository read passed |
| Release tag ruleset | Active, update/deletion blocked for refs/tags/v*, no bypass actors; settings read back |
| Work tracking | Issue 12 closed, Project Done, milestone v0.3.1 closed |

## Reproduce artifact verification

Download the ZIP and checksum from the release.

```sh
shasum -a 256 -c full-github-0.3.1.zip.sha256
gh attestation verify full-github-0.3.1.zip --repo thinkhome-org/full-github --signer-workflow thinkhome-org/full-github/.github/workflows/release.yml --deny-self-hosted-runners
gh release verify v0.3.1 --repo thinkhome-org/full-github
```

The review verifies these concrete corrections and observed runtime paths. Administrative, paid and enterprise mutations still depend on target credentials and entitlements; they were not universally executed. Existing third-party draft release prose is preserved and requires review before publication. Original content licensing remains pending the owner's choice. See [[Verification]] for historical execution and human participation evidence.
