# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

1.0.6 is released: the PHP version check turns the plugin off with a notice instead of a fatal, composer/installers 2.4.0, and the fleet "current and consistent" pass: dev dependencies on the newest release in their current majors, `config.platform.php` pinned to 8.1, PHPStan at level 5 with a day-one baseline (4 errors), the fleet `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

The main plugin file is `plugin.php`, not `mai-simple-urls.php`. The plugin has no build step and no test suite. The only npm package is `node-wp-i18n` for `npm run makepot`.

## Next

- The phpcs cleanup in `TODO.md`.

## Blocked / waiting on

- `squizlabs/php_codesniffer` 4 is held in `composer.json` until wpcs allows it. The hold only counts while the lock is on the newest 3.x, so update that first when the gate lists it.
- `node-wp-i18n` 1.2.8 pins `glob` ^11, which leaves 3 moderate dev-only npm advisories (glob, minimatch). No patched release in that range.
- `composer/installers` is required but unused at runtime. Left alone until someone looks at it.

## Verify

- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- `.gitignore` ignores `*.lock` and `*lock.json`, yet `composer.lock` and `package-lock.json` are tracked. `git add` still works on them because they are tracked.
- The PHPStan baseline's three `alwaysFalse` errors come from a wrong `@param array $column` docblock in `columns_data()`; the value is a string.
- `.circleci/config.yml` is an old PHP 7.3 phpcs job.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- Dependabot reads `main`, so alerts fixed on `develop` stay open until the next release.
