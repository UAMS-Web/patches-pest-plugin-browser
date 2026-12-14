# uams-web/patches-pest-plugin-browser

Patches that UAMS-Web repositories applied to [`pestphp/pest-plugin-browser`](https://github.com/pestphp/pest-plugin-browser) with [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) 2.x.

**Every patch is retired.** `pest-plugin-browser` 5.3.0 carries all three fixes, so from v1.1.0 this package ships no patches and pins `pestphp/pest-plugin-browser` to exactly `5.3.0`. Do not add it to a new project.

## Remove it from a consumer

1. Remove `uams-web/patches-pest-plugin-browser` and its `vcs` entry under `repositories`.
2. Remove every patch entry whose path starts `vendor/uams-web/patches-pest-plugin-browser/patches/`, from `extra.patches` in the root `composer.json` and from any `patches.json`, then refresh the lock with `composer patches-relock`.
3. Require `pestphp/pest-plugin-browser:^5.3` directly where the consumer still uses it.

A consumer that stays on the package with `^1.0` moves to v1.1.0 on its next `composer update` of it with `--with-dependencies`. A patch entry left behind then names a file that no longer exists.

## Documentation

The [wiki](https://github.com/UAMS-Web/patches-pest-plugin-browser/wiki) records each retired patch ([Patches](https://github.com/UAMS-Web/patches-pest-plugin-browser/wiki/Patches)) and how releases are versioned ([Versioning](https://github.com/UAMS-Web/patches-pest-plugin-browser/wiki/Versioning)). Its pages are kept in [`docs/wiki/`](docs/wiki/) and published from there.

## License

MIT, see [`LICENSE`](LICENSE). The retired patches modified `pestphp/pest-plugin-browser`, which is also MIT licensed.
