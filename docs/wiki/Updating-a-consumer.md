From v1.1.0 the package carries no patches, so a consumer moves off it.

1. **Remove the package and require the upstream release directly.** Take `uams-web/patches-pest-plugin-browser` and its `vcs` entry out of `composer.json`, and require `pestphp/pest-plugin-browser:^5.3` where the consumer still uses it.

2. **Remove the patch entries.** A consumer may list the patch files itself, under `extra.patches` in its root `composer.json` or in a root `patches.json`. Delete the entries whose path starts `vendor/uams-web/patches-pest-plugin-browser/patches/` from both, then run the consumer's own patch commands (`composer patches-relock`), as its `upstream-patch-lifecycle` skill describes.

3. **Read the lock back.** In `composer.lock`, `pestphp/pest-plugin-browser` shows `5.3.0` or later and `uams-web/patches-pest-plugin-browser` is gone. A matching exit status is not enough.

4. **Remove anything that only served a patch**, such as a test that asserts the patched source, then run the consumer's browser suite on the platforms it supports.

## Reference

- [Patches](Patches.md)
- [Versioning](Versioning.md)
- [Troubleshooting](Troubleshooting.md)
