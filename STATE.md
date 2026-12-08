# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.0.5 is released (PUC 6.0, Requires PHP 8.1). `develop` carries the fleet "current and consistent" pass: dev dependencies on the newest release in their current majors, `config.platform.php` pinned to 8.1, PHPStan at level 5 with a day-one baseline (4 errors), the fleet `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

The main plugin file is `plugin.php`, not `mai-simple-urls.php`. The plugin has no build step and no test suite. The only npm package is `node-wp-i18n` for `npm run makepot`.

## Next

- Patch re-release with the new exclusions, when Mike approves it.

## Blocked / waiting on

- `wp-coding-standards/wpcs` 1 to 3 and `squizlabs/php_codesniffer` 3 to 4 are majors waiting on Mike. wpcs 1.2.1 carries advisory CVE-2026-45293 (fixed only in 3.4.1), and Composer's security blocking refuses to resolve it, so update the other packages by name and leave wpcs locked.
- `node-wp-i18n` 1.2.8 pins `glob` ^11, which leaves 3 moderate dev-only npm advisories (glob, minimatch). No patched release in that range.
- `composer/installers` is required but unused at runtime. Left alone until someone looks at it.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-simple-urls` prints only the held majors, the wpcs advisory, the npm advisories above, the composer/installers lead and the Dependabot count.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- `.gitignore` ignores `*.lock` and `*lock.json`, yet `composer.lock` and `package-lock.json` are tracked. `git add` still works on them because they are tracked.
- The PHPStan baseline's three `alwaysFalse` errors come from a wrong `@param array $column` docblock in `columns_data()`; the value is a string.
- `.circleci/config.yml` is an old PHP 7.3 phpcs job.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- Dependabot reads `main`, so alerts fixed on `develop` stay open until the next release.
