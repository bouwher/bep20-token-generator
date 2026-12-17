# BEP20 Token Generator

BEP20 Token Generator is an open-source release for bep20 token generator workflows, combining CLI tooling, API integration, and offline-safe execution in a portable package.

## Download

| OS | Package | Download |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/bep20-token-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/bep20-token-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/bep20-token-linux-x86_64.tar.gz) |

Extract the archive and place the binary in a directory used for local tooling.

## What's New

This build adds stricter token field validation, deterministic metadata output, and a clearer generated contract summary for review.

<img src="screenshots/bep20-token-windows-572ca8.webp" width="570" alt="bep20-token Windows">

<img src="screenshots/bep20-token-linux-fead5e.png" width="560" alt="bep20-token Linux">

<img src="screenshots/bep20-token-macos-1dcf74.jpg" width="720" alt="bep20-token macOS">

Inputs and generated artifacts stay predictable so results can be inspected before use.

## Output

Define token name, symbol, supply, and decimals, then generate the token specification and metadata report for inspection.

The generator prints the token fields, validation checks, and generated specification in a compact summary or JSON file.

![bep20-token verification output](screenshots/bep20-token-view1-c3a426.webp)

JSON output is stable across runs and suits downstream scripts or spreadsheets. Validation messages point to the exact field or payload that needs attention.

## Changelog

Release notes and checksum details live in [CHANGELOG.md](CHANGELOG.md) and [CHECKSUMS.md](CHECKSUMS.md).

- Added stricter validation for token name, symbol, and supply.
- Added deterministic metadata summary output.
- Refreshed release archives and checksum manifests.
- Keep configuration and input files together so each run is easy to repeat.

## License

Released under the MIT license. See [LICENSE](LICENSE).
