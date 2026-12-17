# lepoc design notes

These design notes explain why lepoc keeps its peer lint report sorted, small and free of runtime dependencies.

Covers peer lint for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Pre-release versions sort before the release with the same core version, so this case is handled explicitly.
