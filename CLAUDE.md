# Rules

## Changelog format: Keep a Changelog subsections

Both `CHANGELOG.md` and `docs/ORCACLOUD_CHANGELOG.md` group every version
section's bullets under level-3 category headings, in this order, skipping
categories with no bullets:

```
## [1.5.0] - 2026-11-08

### Added
- bullet

### Changed
- bullet

### Fixed
- bullet
```

Only `### Added`, `### Changed`, `### Fixed`, `### Removed` are allowed as
category headings. Bullets stay verbatim (never reword or re-wrap them while
reformatting). Version headings stay level 2 (`##`), always with one blank
line before and after.

## OrcaCloud changelog must not repeat the version heading

OrcaCloud renders its own version/date chip above the changelog, so a
`## [x.y.z] - date` line at the top of the payload reads as a duplicate.
`publish-orcacloud.yml` strips level-2 headings (`sed '/^## /d'`) from the
changelog right before upload; level-3 subsections pass through. Keep this
strip when editing the workflow. The GitHub release body itself still carries
the full section including its heading (rule below) - only the OrcaCloud
payload is stripped.

## Release notes must carry the changelog

Every GitHub release body must include the matching `CHANGELOG.md` section for that version (the `## [x.y.z] - date` block, verbatim). The generated `--generate-notes` output and the `**Full Changelog**` compare link may be appended, but never used as the whole body.

Publishing flow, in order:

1. Bump `PLUGIN_VERSION`, `tools/build_release.py` `VERSION`, `CHANGELOG.md`, `docs/ORCACLOUD_CHANGELOG.md`.
2. Push `main`, then tag `vX.Y.Z` and push the tag.
3. `release.yml` creates a bot release. Delete it: `gh release delete vX.Y.Z --yes`.
4. Recreate from your own credentials with the changelog section in the body:

   ```
   gh release create vX.Y.Z --notes-file <(awk -v v="## [X.Y.Z] " '$0 ~ "^"v {p=1; next} /^## / {p=0} p' CHANGELOG.md) dist/*.whl dist/*.zip SHA256SUMS.txt
   ```

   (Prepend the `**Full Changelog**` compare link to the notes if wanted.)

Only a release created with your credentials triggers `publish-orcacloud.yml`; a bot release publishes nothing to OrcaCloud.
