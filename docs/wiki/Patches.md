From v1.1.0 the package carries no patches. It pins `pestphp/pest-plugin-browser` to exactly `5.3.0`, which carries all three fixes upstream.

## Retired patches

| File | Replaced upstream by | Tracking ticket | Last release carrying it |
| --- | --- | --- | --- |
| `pest-plugin-browser-per-attempt-timeout.patch` | [pestphp/pest-plugin-browser#276](https://github.com/pestphp/pest-plugin-browser/pull/276) | [#2](https://github.com/UAMS-Web/patches-pest-plugin-browser/issues/2) | v1.0.1 |
| `pest-plugin-browser-server-no-shell.patch` | [pestphp/pest-plugin-browser#254](https://github.com/pestphp/pest-plugin-browser/pull/254) | [#3](https://github.com/UAMS-Web/patches-pest-plugin-browser/issues/3) | v1.0.1 |
| `pest-plugin-browser-navigation-no-buffer-space-retry.patch` | [pestphp/pest-plugin-browser#332](https://github.com/pestphp/pest-plugin-browser/pull/332) | [#4](https://github.com/UAMS-Web/patches-pest-plugin-browser/issues/4) | v1.0.1 |

## Where the upstream fix differs

- **Playwright server.** The patch started the server from an argument list. Upstream instead prefixes the shell command with `exec` on Linux and macOS, so the shell hands its process to the server, and waits up to 2 seconds for it to stop.
- **Navigation retry.** The patch added a `NavigationRetry` class and wrote a line to standard error for each retry. Upstream retries inside `Page::goto()`, twice, and writes nothing. A test or a log search that looks for the class or the line finds neither.

## Reference

- [Updating a consumer](Updating-a-consumer.md)
- [Troubleshooting](Troubleshooting.md)
