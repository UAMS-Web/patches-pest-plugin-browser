One entry per symptom, as you meet it in a consumer: the message or behavior, its cause, and the fix.

- [Composer cannot resolve `pestphp/pest-plugin-browser`](#composer-cannot-resolve-pestphppest-plugin-browser)
- [A patch file is missing after an update](#a-patch-file-is-missing-after-an-update)
- [Fixed](#fixed)

## Composer cannot resolve `pestphp/pest-plugin-browser`

`composer require` or `composer update` refuses to install the package because of `pestphp/pest-plugin-browser`.

**Cause:** this package pins `pestphp/pest-plugin-browser` to one exact version (`5.3.0` in v1.1.0). A consumer constraint, or another package, that needs a different version cannot be satisfied at the same time.

**Fix:** remove this package, which no longer carries patches, as [Updating a consumer](Updating-a-consumer.md) describes.

## A patch file is missing after an update

Applying patches fails on a path under `vendor/uams-web/patches-pest-plugin-browser/patches/`.

**Cause:** v1.1.0 removed every patch file, and the consumer still lists one, under `extra.patches` in its root `composer.json` or in a root `patches.json`.

**Fix:** delete those entries and the package, as [Updating a consumer](Updating-a-consumer.md) describes.

## Fixed

Problems fixed in a release are kept here, with the release that fixed them, instead of being deleted. Each of these is fixed in `pest-plugin-browser` 5.3.0, which v1.1.0 pins.

- **The `browser` job hangs on Linux until it times out**, leaving a `node` process for `playwright run-server`.
- **A navigation fails with `net::ERR_NO_BUFFER_SPACE` on Windows.** Upstream sends the navigation again twice without logging it.
- **A slow step is retried and still times out**, because each attempt was cut off after one second.
