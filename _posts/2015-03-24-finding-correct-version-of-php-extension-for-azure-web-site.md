---
title: "Finding Correct Version of PHP Extension for Azure Web Site"
tags:
  - PHP
  - php extension Azure Webapps
  - PHP troubleshooting
categories:
  - PHP
date: 2015-03-24 09:21:00
author_name:
---

> **Historical guidance:** PHP is no longer supported as a built-in runtime on App Service on Windows. Move PHP workloads to [App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php). The Windows DLL examples below apply only to the historical runtime.
{: .notice--warning}

To identify the PHP runtime and build, run `php -i` from a private console. Do not publish a `phpinfo()` page; it can expose configuration details.

[![PHP version, compiler, and architecture](/media/2019/03/6663.Capture.PNG)](/media/2019/03/6663.Capture.PNG)

PHP version is 5.5.18 in this example. Since extension .dll files could be compiled by different C++ compiler, the compiler version should be matching, in this example, it is **MS VC11**. The last one is Architecture information, in this example it is **x86**.

Further more, you can find PHP (and Zend) extension build is NTS (Non-Thread Safe).

[![PHP extension build marked non-thread-safe](/media/2019/03/5822.phpinfo-nts.PNG)](/media/2019/03/5822.phpinfo-nts.PNG)

From [http://windows.php.net/downloads/releases/archives/](http://windows.php.net/downloads/releases/archives/), find the matching PHP version in **nts** (Non-Thread Safe ), download and decompress the  .zip file, core extensions are listed in /ext, get the one you need from there.

[![Windows PHP release archive](/media/2019/03/0728.Capture-2.PNG)](/media/2019/03/0728.Capture-2.PNG)

In the case the functionality you need is not available in core extensions, you will find and download the extension from PECL (PHP Extension Community Library), versions should be matched in the same way.

For a supported deployment, see [configuring PHP extensions on App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php).