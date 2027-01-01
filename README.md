# Slides

Revision-aware notebook in native Blood.

## Implemented

Immutable note revisions, stale update protection, restore historical text, search current notes. Versioned notebook JSON export/import validates all revision sequences, fields and bounds. `backup`/`open_backup` integrate Heritage's independently versioned content store, and recovering a serialized Heritage vault preserves both the notebook history and backup versions.

## Verify

Blood 0.0.27 (b574eb11):

```sh
blood check
blood lint
blood test --engine vm
```

Six executable VM tests exercise the application-specific API.

## Limits

Notebook data can be serialized and stored in the existing Heritage vault (pinned dependency). Snapshot size bounded at 4 MiB. The VM acceptance reconstructs the vault in memory; actual process restart, on-disk durability and UI remain unverified. Heritage owns the filesystem adapter. No markdown renderer, rich editor or synchronization yet; reuse upstream md and Bloodline.

Pre-alpha development library. [Ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md). MIT software license.
