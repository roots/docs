---
date_modified: 2026-12-18 12:00
date_published: 2016-11-07 16:30
description: Trellis no longer installs Xdebug. Learn why it was removed and how to install it yourself with php_extensions_custom if you still need step debugging.
title: Debugging PHP in Trellis
authors:
  - ben
  - Log1x
  - swalkinshaw
---

# Debugging PHP in Trellis

Trellis no longer installs [Xdebug](https://xdebug.org/). Earlier versions installed it in development with step debugging turned on, which added 40–50% to the response time of every PHP request, even with no debugger connected.

Provisioning removes any installed `php*-xdebug` package unless you install Xdebug yourself as shown below.

The `trellis xdebug-tunnel` commands only work with Trellis versions that include `xdebug-tunnel.yml`.

## Installing Xdebug yourself

Add the Xdebug package to `php_extensions_custom` in `group_vars/development/php.yml`. If you already set `php_extensions_custom` in `group_vars/all`, include those extensions here too, since this replaces it in development:

```yaml
php_extensions_custom:
  "php{{ php_version }}-xdebug": "{{ apt_package_state }}"
```

Then provision:

```bash
trellis provision --tags php development
```

Xdebug loads for both PHP-FPM and the CLI, so WP-CLI and Composer also run with it. It starts in its default `develop` mode because Trellis doesn't manage Xdebug's settings. To configure step debugging, edit `/etc/php/<version>/mods-available/xdebug.ini` on the server and reload PHP-FPM. See the [Xdebug settings documentation](https://xdebug.org/docs/all_settings) for the available options.

Remove the package from `php_extensions_custom` when you no longer need it, and the next provision uninstalls it.
