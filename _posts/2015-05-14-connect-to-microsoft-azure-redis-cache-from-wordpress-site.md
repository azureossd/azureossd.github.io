---
title: "Connect to Microsoft Azure Redis Cache from WordPress site"
tags:
  - Redis Cache
  - Web Apps
  - WordPress Azure CDN
categories:
  - WordPress
  - Redis
  - How-To
date: 2015-05-14 14:50:00
author_name: Yi Wang
---

The original article used Azure Cache for Redis with PHP 5 on App Service on Windows. Do not follow the old Windows DLL or plaintext Redis setup. For an existing Azure Cache for Redis instance, follow the [retirement guidance for your tier](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq). For a new cache, see [Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview).

For WordPress on App Service on Linux:

1. Check whether your WordPress image already includes object caching. If you install a plugin, such as [Redis Object Cache](https://wordpress.org/plugins/redis-cache/), confirm that your chosen plugin and client support your cache's TLS and authentication settings.
2. Use the endpoint and port from your cache resource and configure the client to use TLS. Verify network access from the web app. Put any credentials in App Service application settings or [Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references), not directly in `wp-config.php` or source control. See [TLS settings for Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/tls-configuration).
3. Before moving production traffic, check the plugin diagnostics and cache metrics. Verify that WordPress still works with the cache disabled or unavailable.
