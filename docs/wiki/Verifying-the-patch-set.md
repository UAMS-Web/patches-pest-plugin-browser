From v1.1.0 the package carries no patches, so there is nothing to apply or verify. [Patches](Patches.md) lists the retired ones.

A patch added again is verified by cloning the pinned upstream tag, applying every patch in the order `composer.json` lists them with `git apply -p1`, and applying the first a second time, which must fail.

## Going further

- [Changing a patch](Changing-a-patch.md): what to re-cut when a patch changes.
- [Patches](Patches.md): what was carried and what replaced it.
