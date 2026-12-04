---
date_modified: 2026-12-04 12:00
date_published: 2015-09-06 07:42
description: Enable HTTPS in Trellis with automatic Let's Encrypt certificates, manually provided SSL certificates, or self-signed certificates for local development.
title: SSL Certificates in Trellis
authors:
  - aitor
  - ben
  - dalepgrant
  - fullyint
  - joshf
  - Log1x
  - MWDelaney
  - qwatts-dev
  - runofthemill
  - swalkinshaw
---

# SSL Certificates in Trellis

HTTPS is now more important than ever. Strong encryption through HTTPS creates a safer and more secure web while protecting your site's users.

Roots believes in security so we've always made SSL/HTTPS a priority in Trellis. Our implementation is designed to score an A+ on the [Qualys SSL Labs Test](https://www.ssllabs.com/ssltest/).

In the past many people avoided going HTTPS for technical and convenience reasons:

- Certificates were expensive
- Annoying and complicated web-server configuration
- HTTPS sites were much slower than HTTP

Trellis has features to make it as easy, cheap, and painless as possible to use HTTPS giving you no excuse *not* to use it.

There are three supported certificate *providers* in Trellis:

- [Let's Encrypt](#lets-encrypt)
- [Manual](#manual)
- [Self-signed](#self-signed)

HTTPS can be enabled on a per-site basis. However, by default, enabling SSL on a site will make that site HTTPS **only**. Meaning that all HTTP requests will be redirected to HTTPS with the proper HSTS headers set as well. Unless you have a good reason to change this default, you shouldn't. See the section on [HSTS](#hsts) for more details.

CloudFlare Origin CA support can be added with [trellis-cloudflare-origin-ca](https://github.com/TypistTech/trellis-cloudflare-origin-ca).

## Configuration

Any SSL provider starts with the same basic configuration. Add the following to a WP site:

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: <name>
```

### Let's Encrypt

[Let's Encrypt](https://letsencrypt.org/) (LE) is a Certificate Authority that is free, automated, and open.

Unless you already have an SSL certificate purchased, Let's Encrypt should be your provider choice. Let's Encrypt is appropriate for your production and staging environments, but not for development (see [DNS records](#dns-records)).

Trellis has complete automated integration. The only required setting is the `provider` itself:

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: letsencrypt
```

Certificates are requested and renewed by Nginx itself, using its [ACME module](https://nginx.org/en/docs/http/ngx_http_acme_module.html) ([roots/trellis#1634](https://github.com/roots/trellis/pull/1634)). Nginx requests a site's certificate shortly after it starts or reloads with the site's config, and renews it before it expires, so you never have to renew certificates manually. Let's Encrypt certificates are short-lived (90 days, dropping to 64 days in February 2027), and Nginx follows the renewal times Let's Encrypt suggests.

Certificates and keys are stored in `/var/lib/nginx/acme`.

After applying the Nginx config, provisioning waits for each Let's Encrypt site to serve a valid certificate for all of its hosts. If a certificate isn't issued within `acme_certificate_timeout` seconds (default: `120`), provisioning fails and shows the recent errors from Nginx's error log. See [Troubleshooting Let's Encrypt](#troubleshooting-let-s-encrypt).

#### Key types

Certificate and account keys default to ECDSA P-384, which Let's Encrypt recommends. To change them:

```yaml
# group_vars/all/main.yml (example)
acme_certificate_key_type: ecdsa:384
acme_account_key_type: ecdsa:384
```

Valid values are `ecdsa:256`, `ecdsa:384`, `ecdsa:521`, `rsa:2048`, `rsa:3072` and `rsa:4096`. An account key that already exists isn't replaced.

#### DNS records

Let's Encrypt verifies and creates certificates through a publicly accessible web server for *every* domain you want on the certificate.

This means you need valid and working DNS records for every site host/domain you have configured for your WP site.

```yaml
# group_vars/production/wordpress_sites.yml (example)

mydomain.com:
  site_hosts:
    - canonical: mydomain.com
      redirects:
        - www.mydomain.com
        - mydomaintoredirect.com
        - www.mydomaintoredirect.com
  ssl:
    enabled: true
    provider: letsencrypt
```

In the example above, Trellis will try to automatically create 1 certificate with the following hosts: `mydomain.com`, `www.mydomain.com`, `mydomaintoredirect.com` and `www.mydomaintoredirect.com`.

All you need to do is make sure those DNS records exist and point to the web server's IP. Trellis takes care of the rest.

If you want "www" subdomains to redirect to your canonical domain, they MUST be included in redirects.

::: warning Note
If any host fails Let's Encrypt's verification, no certificate is issued and the site has no HTTPS. Make sure every host's DNS points to the server before adding it.
:::

#### Challenges

Let's Encrypt verifies each host with an HTTP-01 challenge: it requests a token from `http://<host>/.well-known/acme-challenge/` on port 80. Nginx answers these requests itself, before any redirects, so port 80 must stay open to the internet.

#### Multiple servers

Trellis' LE integration is designed by default for a single server. If you have multiple web servers behind a load balancer, each server requests and renews its own certificates, and a challenge sent to one server can be routed to another and fail.

This process is beyond the scope of the documentation right now.

#### Staging

Let's Encrypt has rate limits for their production/real certificates. If you want to test out LE integration, you can use their staging server to get a "fake" certificate.

::: warning Note
Note that browsers will display an error/warning that they don't recognize the Certificate Authority so this should only be used for testing purposes.
:::

Just set the following variable:

```yaml
# in a group_vars file
acme_server: https://acme-staging-v02.api.letsencrypt.org/directory
```

`acme_server` replaces `letsencrypt_ca`, which is no longer used.

#### Troubleshooting Let's Encrypt

If provisioning fails waiting for a certificate, or a site doesn't have a valid certificate:

1. Make sure DNS for every host in the site's `site_hosts` points to the server.
2. Check the end of Nginx's error log on the server for the reason:

    ```shell
    $ sudo tail -n 50 /var/log/nginx/error.log
    ```

3. After fixing the cause, restart Nginx to request the certificate again:

    ```shell
    $ sudo systemctl restart nginx
    ```

When changing a site's SSL settings or hosts, run a full provision (`trellis provision <environment>`). The `letsencrypt` tag no longer exists, and provisioning with only `--tags wordpress` or `--tags nginx` can leave the Nginx config invalid.

### Manual

This provider means you're providing both the SSL certificate and private key. This was the original method included in Trellis.

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: manual
    cert: ~/ssl/example.com.crt
    key: ~/ssl/example.com.key
```

`cert` and `key` are **local** relative paths to those files. They will be copied to the remote servers. This is done so your private key does not need to be stored in your Git repository for security reasons.

### Self-signed

The self-signed provider **should only be used for development or internal server purposes**. Trellis will generate a "fake" (or "snake-oil") certificate which is not recognized by browsers.

Browsers will prompt you with an error/warning that they don't recognize the Certificate Authority (which is yourself in this case).

```yaml
# group_vars/development/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: self-signed
```

#### Lima

Trust the Lima VM's self-signed certificate so browsers and host-side tooling stop showing warnings:

```shell
$ trellis vm trust
```

This pulls the cert and key out of the VM, exports them to `~/.local/share/trellis/ssl/<vm>-<hash>/`, and trusts the cert in the macOS login keychain and every Firefox profile. Re-runs are safe: if the cert is already trusted, the command reports it and does nothing.

Firefox support requires `certutil` (install via `brew install nss` on macOS or `apt install libnss3-tools` on Linux). On Linux, pass `--trust-system` to also add the cert to the system trust store.

Available flags:

- `--site` — only trust the cert for the named site
- `--no-export-key` — skip exporting the private key to the host

To reverse trust entries added by this project:

```shell
$ trellis vm untrust
```

To print the host paths of the exported cert and key per site:

```shell
$ trellis vm trust paths
```

## HSTS

Trellis sets [HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security) headers for better security. HSTS will ensure all traffic to your site is being served over HTTPS automatically.

There are a few defaults set which you can override if need be:

- `hsts_max_age` - how long the header lasts (default: `31536000` (1 year))
- `hsts_include_subdomains` - also make *all* subdomains be served over HTTPS (default: `false`)
- `hsts_preload` - indicates the site owner's consent to have their domain preloaded (default: `false`)

These variables are configured on a site's `ssl` object:

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: letsencrypt
    hsts_max_age: 31536000
    hsts_include_subdomains: true
    hsts_preload: true
```

### Preload lists

What is HSTS Preloading?

> HSTS Preloading is a mechanism whereby a list of hosts that wish to enforce the use of SSL/TLS on their site is built into a browser. This list is compiled by Google and is utilised by Chrome, Firefox, Opera, Safari, IE11 and Edge. These sites do not depend on the issuing of the HSTS response header to enforce the policy, instead the browser is aleady aware that the host requires the use of SSL/TLS before any connection or communication even takes place. This removes the opportunity an attacker has to intercept and tamper with redirects that take place over HTTP. This isn't to say that the host needs to stop issuing the HSTS response header, this must be left in place for those browsers that don't use preloaded HSTS lists.
>
> - https://scotthelme.co.uk/hsts-preloading/

Using preloading is a two-step process:

1. Enable the `preload` option shown above by setting `hsts_preload: true`
2. Submit your site/domain to the official browser preload list: [https://hstspreload.org/](https://hstspreload.org/)

More information:

- [https://hstspreload.org/](https://hstspreload.org/)
- [HSTS Preloading](https://scotthelme.co.uk/hsts-preloading/)

### `max-age`

Trellis defaults to a long `max-age` of `31536000` seconds (1 year).

You may want to test out HSTS with much shorter max-ages and then ramp up the value in stages until you're confident everything works.

This deployment ramp up process is detailed here: [https://hstspreload.org/#deployment-recommendations](https://hstspreload.org/#deployment-recommendations)

### Disabling HSTS

The only way to disable HSTS is to set the `max-age` header to `0`:

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: letsencrypt
    hsts_max_age: 0
```

### `hsts_include_subdomains`

HSTS should ideally be applied to all subdomains as well when possible. This means that if you have HSTS enabled on `example.com`, then *all- its subdomains (`*.example.com`) will also be forced over HTTPS.

However, it's a common enough scenario for a subdomain to host another non-HTTPS
site for various reasons (maybe it's externally managed and out of your
control). For example, you might deploy a Trellis based WordPress site to `example.com` but also host another application from a subdomain such as `internalapp.example.com` which isn't secured by HTTPS.

Since HSTS' `includeSubdomains` option would break any subdomains in those
situations, Trellis _disables_ the `hsts_include_subdomains` option by default.

::: tip
If you are in control of your domain and all its subdomains, we **highly
recommend** you consider enabling the `includeSubdomains` option since it does
provide stricter guarantees and security for your users.
:::

This can be done by setting the `hsts_include_subdomains` option to `true`
(either globally or a per-site basis).


Per-site:
```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    enabled: true
    provider: letsencrypt
    hsts_include_subdomains: true
```

Globally:
```yaml
# group_vars/production/main.yml

nginx_hsts_include_subdomains: true
```

## Client certificates

You may want to set up TLS Client Authentication, especially when using [Cloudflare Authenticated Origin Pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/). To enable, simply set the `client_cert_url` variable to the URL of the certificate authority (CA) that will be used to verify clients with.

```yaml
# group_vars/production/wordpress_sites.yml (example)

example.com:
  # rest of site config
  ssl:
    # rest of ssl config
    client_cert_url: https://developers.cloudflare.com/ssl/static/authenticated_origin_pull_ca.pem
```

## Performance

Our HTTPS implementation uses all performance optimizations possible to ensure your sites remain fast despite the small overhead of SSL. This includes the following features:

- HTTP/3 support with QUIC (fallback to HTTP/2 and HTTP/1.1 for older browsers)
- SSL session cache
- OCSP stapling
- 1400 byte TLS records
- Longer keepalives

HTTP/3 requires UDP port 443 to be open. If you have a cloud or hardware firewall in front of your server (eg: AWS security groups, DigitalOcean cloud firewalls), ensure it allows UDP/443 inbound traffic.

See [Is TLS Fast Yet?](https://istlsfastyet.com/) for more information on fast TLS/SSL.

## Browser support

Since our implementation is designed to be modern and score an A+ on the [Qualys SSL Labs Test](https://www.ssllabs.com/ssltest/), this does mean that a few older browsers such as IE6 won't be able to access your site due to the cipher suites used.
