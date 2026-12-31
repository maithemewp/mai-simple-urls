# Changelog

## 1.0.6 (12/31/26)
* Changed: [Developers] Updated composer/installers to 2.4.0.
* Fixed: On PHP older than 8.1 the plugin now turns itself off with a notice in the Dashboard, instead of taking the whole site down.

## 1.0.5 (12/6/26)
* Changed: Requires PHP 8.1 or newer.
* Changed: Updated the plugin updater to version 6.0.

## 1.0.4 (5/26/26)
* Changed: Removed `node_modules` from version control (dev-only files committed in error; not used at runtime).

## 1.0.3 (5/26/26)
* Changed: Updated the updater for PHP 8.4 support.

## 1.0.2 (12/5/24)
* Changed: Updated the updater.

## 1.0.1 (11/27/23)
* Changed: Updated the updater.

## 1.0.0 (9/1/22)
* Added: Show admin notice and stop running this plugin if Simple URLs by Lasso is active.
* Changed: Updated to Mai Simple URLs to keep the functionality how StudioPress had it prior to it becoming Lasso.
* Changed: No longer updates counts for Editors and Admins.
* Changed: Simple URLs menu now uses the link icon.

## 0.9.9
* Fixed URLs not properly redirecting.

## 0.9.8
* Coding standards.
* Added composer.
* Added Circle CI integration.
* Added new filter to change the slug.
* Added REST support to ensure Simple URLs appear in list when linking text.
* Added cast string to int to avoid type error.

## 0.9.7
* WordPress compatibility.

## 0.9.6
* Add plugin header i18n
* Add textdomain loader

## 0.9.5
* Changed messages and labels.
* Updated textdomain.
* Generated POT file.

## 0.9.4
* Fixed saving bug

## 0.9.3
* Removed capability line from the register function. Users with permission to edit posts can create/edit URLs.
* Bumped to show compatibility with WordPress 3.0.4

## 0.9.2
* Fixed a type in the plugin URL
* Bumped to show compatibility with WordPress 3.0.2

## 0.9.1
* Fixed bug with URLs with ampersands in them
* Added `'with_front' => false` to the post type registration

## 0.9
* Initial Beta Release
