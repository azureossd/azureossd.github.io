---
title: " Use Microsoft Azure Redis Cache with Drupal 7"
tags:
  - Drupal Redis Module
  - Microsoft Azure Redis Cache
  - Predis
categories:
  - PHP
  - Drupal
  - Redis
date: 2015-07-14 12:58:00
author_name: Yi Wang
---

> **Historical Drupal 7 guidance:** [Drupal 7 has reached end of life](https://www.drupal.org/association/blog/faqs-about-drupal-7s-end-of-life). Follow [Drupal's migration guidance](https://www.drupal.org/docs/upgrading-drupal/upgrading-from-drupal-6-or-drupal-7/preparation) and use a supported Drupal release on [App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php). For a new cache, see [Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview); for an existing Azure Cache for Redis instance, check the [retirement timeline for your tier](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq).
{: .notice--warning}

The original Windows example used the Drupal Redis module and Predis to configure Drupal 7. The old file paths and cache setup below are historical.

1\. Install Drupal Redis Module: <https://www.drupal.org/project/redis>

2\. Install Predis package:\
- Download: <https://github.com/nrk/predis/>\
- Install: Unzip predis-1.0.zip (downloaded from above link), create a folder "predis" at wwwroot, copy contents in "predis-1.0" to "wwwroot/predis"\
- Run "php composer.phar install" (in the same directory with composer.json)

[![](/media/2019/03/8117.install-predis.PNG)](/media/2019/03/8117.install-predis.PNG)

 

(If you do not have composer.phar installed, install it at wwwroot, download site: <https://getcomposer.org/download/>, you can use the curl command on Azure)

[![](/media/2019/03/4572.download-composer.PNG)](/media/2019/03/4572.download-composer.PNG)

\- Modify include\_path in `.user.ini`: add include\_path='.;D:\\home\\site\\wwwroot\\predis' )\
- Require Predis package before use it: Add  require("predis/autoload.php"); in PHP code

3\. The Drupal 7 example set the cache backend in `settings.php`. On a supported release, follow the Redis module instructions for that release. Use the host and port for your cache tier with a TLS-capable client; do not enable a plaintext port to work around client compatibility.

4\. Test:

\- If the configuration works and connect to Azure Redis Cache, you should see the hostname and port populated in Drupal.

\- Turn on Diagnostic in your Microsoft Azure Redis Cache, check the data from Monitoring tool, example data:

[![](/media/2019/03/2068.redis-monitor.PNG)](/media/2019/03/2068.redis-monitor.PNG)
