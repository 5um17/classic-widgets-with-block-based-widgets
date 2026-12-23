# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Classic Widgets with Block-based Widgets is a WordPress plugin, published on wordpress.org as `classic-widgets-with-block-based-widgets`. It adds the classic widgets screen at `Appearance > Classic Widgets` and leaves the block-based screen at `Appearance > Widgets`.

- **First goal: lightweight.** The whole plugin is one PHP file, `classic-and-block-widgets.php`, with no settings, assets or runtime dependencies. It loads on every request, so attach hooks only where they're needed and don't add queries or files without a good reason.
- It doesn't implement a widgets screen. It only switches core's own classic screen on through filters, so it works as long as WordPress ships that screen.
- **Minimum supported: PHP 7.4 and WordPress 5.9** (see the plugin header). WordPress 5.8 introduced the block-based widgets screen, and 5.9 adds polyfills for the PHP 8 string functions.
  - PHP 7.4 features are fine: typed properties, arrow functions (`fn`), `??=`, nullable types, `void`.
  - Don't use 8.0+ features: union types, `mixed`, `match`, `?->`, named arguments, constructor property promotion, attributes, trailing commas in parameter lists, enums, `readonly`, first-class callables (`foo(...)`). `composer wpcs` catches these.
  - `str_contains()`, `str_starts_with()` and `str_ends_with()` are fine, because WordPress polyfills them.
  - Don't use WP APIs newer than 5.9 unless you guard them with `function_exists`/`class_exists`.
  - The code must also run cleanly on PHP 8.x. The linter can't see behaviour differences, so use strict comparisons.

## Commands

```bash
composer install                        # PHPCS 3.13 + WPCS 3.4 + PHPCompatibilityWP (dev only)
composer wpcs                           # lint the plugin (WPCS + PHP 7.4 compatibility)
composer wpcb                           # auto-fix what phpcbf can

npm install
npx grunt                               # regenerate the .pot file in languages/ (gitignored)
npx grunt build                         # makepot, then copy distributable files to ./build
```

- **The ruleset is `.phpcs.xml.dist`**, which PHPCS finds automatically. It checks `classic-and-block-widgets.php` only, so add a `<file>` entry when you add a PHP file.
- **The lint is clean: `composer wpcs` must exit 0.** Composer reports violations as "returned with error code 2", which is not a crash. `composer wpcb` exits 1 when it has fixed everything it found.
- Composer's platform is pinned to PHP 7.4 (`config.platform.php`), so `composer update` only locks dev tools that run on 7.4. PHPCompatibility 10 is still alpha, so `composer.json` sets `minimum-stability: alpha` with `prefer-stable: true`.
- There is no automated test suite, and the plugin is small enough not to need one. Lint, then check both widgets screens in the browser, using a theme that supports widgets.

## Architecture

Everything is attached inside one `init` callback. After adding the "More Plugins" link, it returns early unless the user has `edit_theme_options` and the theme supports widgets.

- Keep the permission check before the transient is changed, because `init` runs before core checks the login on `widgets.php`.
- Keep the default `init` priority. `register_sidebar()` adds theme support for widgets during `widgets_init`, which runs at `init` priority 1.

### Switching between the screens
Both menu items open core's `widgets.php`. The classic one adds `?cw=1`.

1. When `$pagenow` is `widgets.php` in the admin, a non-empty `cw` sets the transient `classic_and_block_widgets` for one hour. Without `cw`, the transient is deleted.
2. On every request by a user who passes the early return, if the transient is set, `use_widgets_block_editor` (core) and `gutenberg_use_widgets_block_editor` (Gutenberg plugin) are filtered to return false.

What follows from this:
- The transient is site-wide, not per user. The last visit to either screen decides the mode for every user who can manage widgets, until it's changed or expires. Other users and logged-out requests always get the site's normal setting.
- It affects more than `widgets.php`. The Customizer also calls `wp_use_widgets_block_editor()`, so it shows classic widgets while the transient is set.
- Core's own links and forms on the classic screen (e.g. accessibility mode) point to plain `widgets.php` without `cw`, so following them switches back to the block-based screen.
- The transient must be updated before it's read, so that the switch applies to the current request. Keep that order.

### Admin menu highlighting
Core compares the global `$self` with each submenu slug, and `$self` never includes the query string. The `submenu_file` filter is used only as a hook that runs at the right time: on `widgets.php` with a non-empty `cw`, it sets `$self` to `widgets.php?cw=1` and returns its value unchanged. That `$self` value, the slug in `add_submenu_page()` and the link in the plugin's row actions must all stay `widgets.php?cw=1`.

## Coding conventions

- Follow WordPress Coding Standards: tabs, Yoda conditions, `array()` long syntax, spaces inside parentheses, strict comparisons.
- Prefix new functions, hooks and options with `cbw_`. Existing constants use `CLASSIC_AND_BLOCK_WIDGETS_`.
- Hook callbacks are closures, so other code can't unhook them. Named functions get a docblock with `@since`. For anything new, write `@since dev`, never a version number; the release replaces it.
- The text domain is `classic-widgets-with-block-based-widgets`. It matches the wordpress.org slug, not the main file's name.
- Escape new output (`esc_html`, `esc_attr`, `esc_url`). The ruleset doesn't include the WPCS security sniffs, so missing escaping isn't reported.

## Releases and versioning

- Bump the version in **`classic-and-block-widgets.php`** (the `Version:` header), **`readme.txt`** (`Stable tag:`), **`package.json`** and **`package-lock.json`** together, and replace every `@since dev` with the new version. Do this only as part of a release, not in ordinary changes.
- Add a changelog entry at the top of the `== Changelog ==` section in `readme.txt`, formatted as `= X.Y.Z - YYYY-MM-DD =` followed by `* ` bullets. Update `Tested up to:` when you verify against a new WordPress release.
- `readme.txt` is the wordpress.org readme and `README.md` is the GitHub one. They share the same description, so update both when it changes.
- `grunt build` excludes dotfiles (including `.phpcs.xml.dist`), `README.md`, `CLAUDE.md`, `CLAUDE.local.md`, `tmp/`, Composer/npm files, `vendor/` and `node_modules/`. If you add another dev-only file, add it to the excludes in `Gruntfile.js`, or it ships to wordpress.org.
