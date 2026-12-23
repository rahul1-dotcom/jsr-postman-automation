# Changelog

## [Unreleased]

## [1.2.9]

### Added
- `handlePostResponse` and `handlePostResponseXML`: capture entries may include a user-defined collection variable name using the `NAME:path` format (e.g. `"UD_PK:data[0].PK"`). Entries without a prefix keep the existing naming.


### Changed
- 5e18231 - Replace DOMParser with lightweight XML parser (2026-08-14 14:36:10 -0500)
