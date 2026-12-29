---
date_modified: 2026-11-23 12:00
date_published: 2015-09-01 19:29
description: Deploy Sage themes by building assets for production, running `composer install` for dependencies, and ensuring PHP version consistency across environments.
title: Deploying the Sage WordPress Theme
authors:
  - alwaysblank
  - ben
  - kero
  - Log1x
  - MWDelaney
---

# Deploying the Sage WordPress Theme

::: warning PHP versions must match
Make sure the PHP version of your development environment matches the PHP version of your production environment, or you may hit a fatal error due to your Composer dependencies requiring a different PHP version.
:::

## Deploying a Sage-based WordPress theme

1. Build theme assets (`npm run build`)
2. Install Composer dependencies (`composer install --no-dev  --optimize-autoloader`)
3. Upload all files and folders in your theme except the `node_modules` directory to your host

## Optimization

Similar to deploying a Laravel app, Acorn supports an `optimize` command that will cache your configuration and views. This command should be run as part of your deployment process:

```shell
$ wp acorn optimize
```

`optimize` writes its caches to Acorn's [storage directory](/acorn/docs/directory-structure/). Run it on every server that handles web requests, as a user that can write to that directory, and make sure WP-CLI and PHP-FPM share the same storage directory. If your host doesn't give you WP-CLI access, or the codebase is read-only after deploy, see [Hosting Acorn](/acorn/docs/hosting/).

::: tip
On multisite, `optimize` only caches the configuration of the current site. Use `--network` to cache every site:

```shell
$ wp acorn optimize --network
```

Sites without cached configuration still work, but take longer to load. `config:clear` and `optimize:clear` clear the cached configuration of every site.
:::

## Server configuration

::: tip Using Trellis or Radicle?
If you are using [Trellis](/trellis/) to provision your production environment, or you are using [Radicle](/radicle/), you can **skip** this section.
:::

### Securing Blade templates

Due to the nature of WordPress, any file residing in the theme folder is publicly accessible. By default, webservers will return any requests made to a `*.blade.php` template as plain-text.

**This can create an opening for potential security risks as well as unwanted snooping.**

To prevent this from happening, we will need to add configuration to the web server to deny access to the file extension.

#### Nginx

If you are using Nginx, add the following to your site configuration before the final location directive:

```nginx
location ~* \.(blade\.php)$ {
    deny all;
}
```

#### Apache

If you are using Apache, add the following to your virtual host configuration or the `.htaccess` file at the root of your web application:

```apache
<FilesMatch ".+\.(blade\.php)$">
    # Apache 2.4
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>

    # Apache 2.2
    <IfModule !mod_authz_core.c>
        Order deny,allow
        Deny from all
    </IfModule>
</FilesMatch>
```

## Deploying Sage with Trellis

If you use [Trellis](https://roots.io/trellis/), you can build your assets locally (or on a CI server), then copy them to the remote server during deployment. 
[See the `build-before.yml` example hook](https://github.com/roots/trellis/blob/master/deploy-hooks/build-before.yml) in Trellis.

## Deploying Sage on Kinsta

[Kinsta supports Bedrock and Trellis](https://kinsta.com/blog/bedrock-trellis/?kaid=OFDHAJIXUDIV), so deploying Sage with Trellis on [Kinsta](https://kinsta.com/?kaid=OFDHAJIXUDIV) is possible by following a few extra steps.
