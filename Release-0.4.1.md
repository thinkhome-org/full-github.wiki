# Release 0.4.1 verification

[Full GitHub 0.4.1](https://github.com/thinkhome-org/full-github/releases/tag/v0.4.1) adds active GFM/GitHub writing decisions and real application across documentation, conversations and delivery. [PR19](https://github.com/thinkhome-org/full-github/pull/19) closes [issue18](https://github.com/thinkhome-org/full-github/issues/18).

| Evidence | Result |
| --- | --- |
| Source commit | b2a611d659e67688e275b6c110f0ef356197d437 |
| Release workflow | [43715474791](https://github.com/thinkhome-org/full-github/actions/runs/43715474791), build/publish passed |
| PR checks and CodeQL | Passed |
| Installed0.4.1 tests | 78 passed |
| Registry and generated catalogs | Passed; 469 choices in83 groups |
| Native GFM HTML previews | README, Writing Wiki source, PR template, release notes and runbook passed |
| Downloaded ZIP SHA-256 | e99687fbb4ed9e53aa3e0a0b510ffdd59dd7ad29eacfe98339d3fe0a48ac8270 |
| Archive integrity/source/version | Matched |
| Shipped writing instructions/options | Byte matched reviewed source |
| Installed writing discovery | All10 new decisions returned |
| Build provenance | Expected workflow and hosted-runner constraint verified |
| Native immutable release | gh release verify passed; stable/published/immutable confirmed |
| Marketplace | Upgraded and installed0.4.1 |
| Work tracking | Issue18 closed, ProjectDone, milestone0.4.1 closed |

## Actual browser evidence

- README shows a semantic comparison table, real Mermaid SVG, explanatory text and working disclosure with shell examples/links.
- PR19 shows a real table, four checked acceptance inputs and expanded verification detail.
- Published Wiki Writing shows a native TIP alert, comparison table, real six-node Mermaid SVG without errors and a working six-checkbox example disclosure. Navigation/footer links render.
- Issue18 shows distinct chronological progress comments, tables and a native NOTE alert.
- Published release0.4.1 shows install/upgrade commands, generated PR history, visible limitations and expandable native verification commands.

Server-rendered HTML checks and client-rendered destination checks are separate observations. Preview alone was not treated as publication or diagram proof.

<details>
<summary>Reproduce artifact verification</summary>

Download the ZIP/checksum from the release, then run:

```sh
shasum -a 256 -c full-github-0.4.1.zip.sha256
gh attestation verify full-github-0.4.1.zip --repo thinkhome-org/full-github --signer-workflow thinkhome-org/full-github/.github/workflows/release.yml --deny-self-hosted-runners
gh release verify v0.4.1 --repo thinkhome-org/full-github
```

</details>

## Boundaries

Specialist equations/maps/meshes, theme-specific images, attachment uploads and applying review suggestions are documented with their actual native contexts and permissions. They were not invented or live exercised for this unrelated documentation change. Wiki footnotes and file/Wiki conversation shorthand are unsupported. Host skill loading remains required. No new parser or runtime dependency was introduced.

See [[Writing]], [[Workflow]] and [[Verification]].
