---
title: "Configure WordPress Database Connection on Azure App Services"
categories:
  - Azure App Service on Linux
  - MySQL
  - PHP
  - WordPress
  - Configuration
date: 2018-05-22 16:36:27
tags:
author_name: Yi Wang
header:
    teaser: /assets/images/WebAppWordPress.svg
---

For [WordPress installed through the App Service Marketplace offering](https://learn.microsoft.com/en-us/azure/app-service/quickstart-wordpress), use the App Service application settings that the provided `wp-config.php` already reads. The current offering runs on Linux and provisions Azure Database for MySQL Flexible Server.

## WordPress from the Azure Marketplace

1. In the destination App Service, go to **Settings > Environment variables > App settings**.
2. If you restored into a different database on the same server, update `DATABASE_NAME` and leave `DATABASE_HOST`, `DATABASE_USERNAME`, and `DATABASE_PASSWORD` unchanged. For a different MySQL server, follow the [database connection instructions in the WordPress migration guide](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress) and update the settings that differ.
3. Before moving traffic, verify both the site and the WordPress dashboard. If the connection fails, verify that the app can reach the database over the configured network and that the server, database, and account settings match the destination. Keep TLS enabled; see [TLS connections to Azure Database for MySQL](https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect).

## Custom WordPress installations

For a custom installation, check how its `wp-config.php` reads `DB_NAME`, `DB_USER`, `DB_PASSWORD`, and `DB_HOST`. Setting the Marketplace variables does not change a custom configuration unless it reads them. Use application settings or [Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references) for secrets rather than storing credentials in source control.

The Windows [MySQL In App configuration](/2016/12/09/mysql-in-app-configuration-for-php-content-management-systems/) is historical. Its local connection file and `MYSQLCONNSTR_localdb` setting do not apply to the Marketplace offering on Linux.
