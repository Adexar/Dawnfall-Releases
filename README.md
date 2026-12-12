# Dawnfall Releases

This public repository hosts the update manifest and downloadable Windows releases for Dawnfall.

## Update manifest

The game checks:

`https://raw.githubusercontent.com/Adexar/Dawnfall-Releases/main/latest.json`

Fields:

- `version`: latest public game version (semantic version, e.g. `0.1.1`)
- `release_notes`: short update summary
- `download_url`: direct HTTPS URL to the update package
- `sha256`: SHA-256 checksum of the downloaded package
- `mandatory`: whether the update must be installed before continuing

Do not publish a non-empty download URL until the matching package has been uploaded and tested.

## Publishing a release

1. Export and package the Windows game build.
2. Upload the package to a GitHub Release or another stable HTTPS host.
3. Calculate the package SHA-256 checksum.
4. Update `latest.json` with the new version, direct download URL, checksum, and release notes.

The updater implementation must validate the checksum before applying an update.
