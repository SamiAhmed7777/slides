# Slides

Revision-aware notebook in native Blood.

## Implemented

Immutable note revisions, stale update protection, restore historical text, search current notes.

## Verify

Blood 0.0.27 (b574eb11):

```sh
blood check
blood lint
blood test --engine vm
```

Three executable VM tests exercise the application-specific API.

## Limits

In-memory only. No markdown renderer, rich editor or synchronization. Reuse upstream md and Heritage/Bloodline for storage and sync.

Pre-alpha development library. [Ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md). MIT software license.
