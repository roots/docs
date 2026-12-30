---
date_modified: 2026-12-30 12:00
date_published: 2025-10-27 10:00
title: Laravel Redis Configuration for Acorn
description: Configure Redis with Laravel and Acorn in WordPress. Enable high-performance caching using PhpRedis or Predis with your WordPress sites.
authors:
  - ben
  - Log1x
---

# Laravel Redis Configuration for Acorn

Acorn provides [Laravel integration with WordPress](/acorn/), which means that Laravel's Redis setup can be configured to work on your WordPress sites.

We recommend referencing the [Laravel docs on Redis](https://laravel.com/docs/13.x/redis) for a complete understanding of the integration.

## Requirements

The [PhpRedis PECL extension](https://github.com/phpredis/phpredis), or the [`predis/predis`](https://github.com/predis/predis) package are required in order to use Redis.

## Configuration

Add the Laravel Redis package as a dependency:

```shell
$ composer require illuminate/redis
```

Add your Redis connection to `.env`, and set the cache to use it:

```env
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

CACHE_STORE=redis
```

If you use Predis, also add:

```env
REDIS_CLIENT=predis
```

To use Redis directly, import the facade:

```php
use Illuminate\Support\Facades\Redis;

Redis::set('key', 'value');
```
