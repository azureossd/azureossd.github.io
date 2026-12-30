---
title: " WordPress Migration: Easy as A-B-C, 1-2-3"
categories:
  - Azure App Service Web App
  - WordPress
  - How-To
date: 2017-04-28 16:04:42
tags:
  - WordPress
  - Migration
author_name: Mangesh Sangapu
toc: true
toc_sticky: true
---

![WordPress Migration Components](/media/2017/04/2017-04-28-15_27_24-Migration-Notes-OneNote.png) Fig 1. WordPress Migration Components

* * *

There are 3 steps to migrating a WordPress website to Azure App Service Web Apps.
For a new destination, follow the [WordPress on App Service quickstart](https://learn.microsoft.com/en-us/azure/app-service/quickstart-wordpress). It provisions App Service on Linux with Azure Database for MySQL Flexible Server. The [WordPress migration guide](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress) describes both plugin-based and manual migration. The steps below summarize the manual path.
1.  Copy WordPress files
2.  Migrate the MySQL Database
3.  Configure WordPress

 

## Step 1. Copy WordPress files

Back up the source database and download the source site's `wp-content` folder, including its uploads, themes, and plugins. Use SFTP or FTPS if the source host requires file transfer. [Upload `wp-content` using the current manual migration instructions](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress#manual-migration-process). Keep the destination's WordPress core files and `wp-config.php`; review any custom settings before carrying them over.

## Step 2. Migrate the MySQL Database

Export the source database and import it into the destination. The Marketplace Flexible Server is provisioned behind a private virtual network. Use the phpMyAdmin option in the migration guide or a MySQL client with access to that network. Keep TLS enabled; do not make the database publicly accessible just to run the import.

## Step 3. Configure WordPress

The Marketplace site reads database connection settings from App Service. If you imported into a database with a different name, update `DATABASE_NAME` in **Settings > Environment variables**. For additional settings, see [Configure the WordPress database connection](/2018/05/22/configure-wordpress-database-connection-on-azure-app-services/).

Before moving traffic, verify that pages and uploaded media load, permalinks work, and you can sign in to the WordPress dashboard. If the site address is changing, follow [WordPress migration guidance for moving to a new URL](https://developer.wordpress.org/advanced-administration/upgrade/migrating/).