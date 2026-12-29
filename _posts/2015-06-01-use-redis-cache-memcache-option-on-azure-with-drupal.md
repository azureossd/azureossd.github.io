---
title: "Use Redis Cache Memcache Option on Azure with Drupal 7"
tags:
  - memcache drupal
categories:
  - Drupal
  - Memcache
date: 2015-06-01 13:58:00
author_name: Yi Wang
---

> **Historical guidance:** [Drupal 7 has reached end of life](https://www.drupal.org/association/blog/faqs-about-drupal-7s-end-of-life), and PHP is no longer supported as a built-in runtime on App Service on Windows. Move to a supported Drupal release on [App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php). For new Redis deployments, see [Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview).
{: .notice--warning}

This post records a legacy workaround that used a Memcache shim with Azure Cache for Redis. Do not use it as a new deployment guide.

1\. Setup Redis Cache Service on Azure:

[![](/media/2019/03/7180.redis-00.PNG)](/media/2019/03/7180.redis-00.PNG)

 

2\. Enable Memcache shim from Redis Cache:

From Azure management portal, add following app settings in CONFIGURE:

[![](/media/2019/03/0121.memcache-1.PNG)](/media/2019/03/0121.memcache-1.PNG)

Copy REDIS\_HOST, REDIS\_KEY values from your Redis Cache subscription

Set MEMCACHESHIM\_REDIS\_ENABLE to true

If the legacy client does not support TLS, replace or upgrade it instead of enabling a non-TLS port.

 

3\. Install PHP memcache extension (php\_memcache.dll) for your website, (download memcache extension for windows from <http://pecl.php.net/package/memcache/3.0.8/windows> )

To add the PHP extension, copy the downloaded php\_memcache.dll to wwwroot/bin/ folder, add PHP EXTENSIONS to "app settings" in Azure management portal.

4\. The Drupal 7 [Memcache module](https://www.drupal.org/project/memcache) used these settings in `settings.php`:

```php
$conf['memcache_servers'] = array('localhost:' . getenv('MEMCACHESHIM_PORT') => 'default');
$conf['cache_backends'][] = 'sites/all/modules/memcache/memcache.inc';
$conf['cache_default_class'] = 'MemCacheDrupal';
$conf['cache_class_cache_form'] = 'DrupalDatabaseCache';
$conf['memcache_key_prefix'] = 'something_unique';
```

 
