# Release 0.4.0 verification

[Full GitHub 0.4.0](https://github.com/thinkhome-org/full-github/releases/tag/v0.4.0) implements active feature assessment and chronological issue participation. [PR17](https://github.com/thinkhome-org/full-github/pull/17) closed parent14 and children15/16.

| Evidence | Result |
| --- | --- |
| Source commit | 26cbd1f17cd9866b32ed7918ae31d58c02945bca |
| Release run | [43714413931](https://github.com/thinkhome-org/full-github/actions/runs/43714413931), build/publish passed |
| PR checks and CodeQL | Passed |
| Regression suite in installed0.4.0 | 78 passed |
| Registry/generated docs checks | Passed |
| ZIP SHA-256 | 609b2dd8a6b67fb620c614eff3df94a202586187c32740ab3d85dd51dd38cdb5 |
| Downloaded checksum, ZIP CRC/source/version | Matched |
| Shipped gate/audit/runbooks/footer | Byte matched source |
| Original OpenAPI source digest | Matched recorded source SHA-256 |
| Build provenance | Verified expected Release workflow with hosted-runner constraint |
| Native immutable release | gh release verify passed; stable/published/immutable API state confirmed |
| Marketplace | Upgraded and installed0.4.0 |
| Installed issue audit | Read comments, children15/16, Project membership and populated metadata |
| Fresh Codex read-only session | Loaded0.4.0 runbooks, read actual native issue/children/dependency/artifact/PR/release, correctly identified missing final delivery comment while verification was pending |
| Fresh-session behavior | Selected new create-comment checkpoints and independent worker comments; distinguished completed ledger claims from actual read-back evidence |
| Native collaboration | Parent14 with children15/16, 16 blocked by15, attached plan1, native linked branch and PR17 |
| Native history | Three material comments preceded this delivery; historical issues received explicitly retrospective receipts without invented chronology |
| Artifact | Completion updated after verification, read back eight checked tasks and two retained versions |
| Project | README/status update published, existing four views preserved; Overview Type/Milestone/public Priority persisted after canonical-view reload |
| Wiki | Home/Workflow/sidebar/footer rendered and browser verified, with help/contribution/security/release/verification links |
| Access | Restricted owner fields retained their visibility; no new rights/bypass actors |
| Work tracking | Parent and children closed, Project Done, milestone0.4.0 closed |

## Reproduce artifact verification

```sh
shasum -a 256 -c full-github-0.4.0.zip.sha256
gh attestation verify full-github-0.4.0.zip --repo thinkhome-org/full-github --signer-workflow thinkhome-org/full-github/.github/workflows/release.yml --deny-self-hosted-runners
gh release verify v0.4.0 --repo thinkhome-org/full-github
```

The fresh session was read-only; it did not create the final comments or rerun the parent session's tests. The parent independently ran the installed tests and release validation, then updated the native plan and posted verified delivery evidence. Built-in Type is visible and persisted in the UI but omitted by the inspected GraphQL field response; no duplicate custom Type was created.

The completion gate verifies recorded completeness and explicit evidence claims, not remote evidence truth. No fabricated all-feature repository ledger was generated. This release verifies the changed behavior and observed repository controls, not every paid/admin mutation on every GitHub tenant. Host skill invocation and actual permissions still matter. Original content licensing remains pending the owner's choice. See [[Workflow]] and [[Verification]].
