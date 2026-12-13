# Troubleshooting

- Missing or incompatible actions: check native context menus; not all edits support native undo.
- Thumbnail updates: idle capture is gated while outputs are active. Cached-only mode avoids new capture; this is not zero-cost background rendering.
- Missing external media after import: JSON does not bundle files or remap third-party references.
- Cross-parent drag and full scene/group management are not supported; use native OBS where needed. Runtime-tested Linux OBS 32.2; other platforms have package/build evidence only.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/unscene/issues)

---

Documented against [public source f7db374](https://github.com/myrqyry/unscene/tree/f7db374a4da32dfe660db0bf2956f0739f5bdf4d) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/unscene/blob/main/README.md).
