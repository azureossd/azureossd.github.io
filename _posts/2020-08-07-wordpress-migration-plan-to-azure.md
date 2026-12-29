---
title: "WordPress Migration Plan to Azure App Services"
author_name: "Christopher Maldonado"
tags:
    - azure
    - app services
    - wordpress
    - migration
categories:
    - Azure App Service on Linux # Azure App Service on Linux, Azure App Service on Windows, Function App, Azure VM, Azure SDK
    - How-To # How-To, Diagnostics, Configuration, Troubleshooting, Performance
header:
    teaser: "/assets/images/WebAppWordPress.svg" # There are multiple logos that can be used in "/assets/images" if you choose to add one.
toc: true
toc_sticky: true
date: 2020-08-07 12:00:00
---

Looking to move your WordPress site to Azure App Services? Follow these steps to get started with your migration.

> **Use App Service on Linux.** PHP is no longer supported as a built-in runtime on App Service on Windows. The current [WordPress Marketplace offering](https://learn.microsoft.com/en-us/azure/app-service/quickstart-wordpress) uses App Service on Linux and Azure Database for MySQL Flexible Server.
{: .notice--warning}

## Before we begin

You will need the following for this migration plan:

1. Azure Subscription
2. An SFTP or FTPS client if your source host requires file transfer
3. MySQL Client
4. Info from old hosting provider/cloud solution:
    - Secure file-transfer credentials
    - MySQL DB credentials

## Backup Steps

### Backup Your WordPress Content

If you occasionally take backups of your site, you could use your latest backup for the migration. However, if you haven't taken a backup recently or you don't take regular backups, take a look at the following steps to gather a backup of your WordPress content.

Connect to the source site using SFTP or FTPS, as supported by your source host. If you have multiple sites, locate the correct WordPress installation before taking a backup.

![WordPress Source FTP Content](/media/2020/08/wordpress-source-ftp.png)

The source host in this example stores the installation in `/httpdocs`. Back up `wp-content`, including plugins, themes, and uploads. Keep custom settings separately for reference, but do not copy the source site's `wp-config.php` over the destination configuration.

### Backup Your WordPress Database

If you occasionally take backups of your site, you could use your latest backup of your database. However, if you haven't taken a backup recently or you don't take regular backups, take a look at the following steps to gather a backup of your WordPress database.

The following information will be needed:

- MySQL DB Hostname (DBHOST)
- MySQL DB User (DBUSER)
- MySQL DB Password (DBPASS)
- MySQL DB Name (DBNAME)

#### Backup - Using MySQL Workbench

In these steps we will be using MySQL Workbench to create a backup of your WordPress database. If you do not have MySQL Workbench installed, you could download it from here: [https://dev.mysql.com/downloads/workbench/](https://dev.mysql.com/downloads/workbench/)

Open MySQL Workbench. To add a new connection, click on the plus sign **+** icon next to the section called MySQL Connections.

![MySQL Workbench](/media/2020/08/wp-mysql-workbench.png)

Enter your MySQL connection information into the following fields shown:

- Connection Name: DBHOST
- Hostname: DBHOST
- Username: DBUSER
- Password: DBPASS
- Default Schema: DBNAME

![MySQL Workbench Connection Info](/media/2020/08/wp-mysql-connection.png)

Click on the **Test Connection** and enter your MySQL password. You should receive a successful connection. If you do not, ensure your credentials for MySQL are correct.

Click **OK** and **OK** on the Setup New Connection window.

Double click on the newly created connection box to open this MySQL connection.

To export you database, navigate to **Server > Data Export**.

![MySQL Workbench Export](/media/2020/08/wp-mysql-export.png)

In the Data Export window that opens, ensure you have selected your database you want to export as well as exporting to a **Self-Contained File**.

![MySQL Workbench Export Steps](/media/2020/08/wp-mysql-export-steps.png)

Click **Start Export** to start the export/backup process.

***NOTE***: If you are note able to see the **Start Export** button, click over to the **Export Progress** screen at the top and you will have a **Start Export** button visible to click.

Depending on the version of MySQL Server and the version of MySQL Workbench you are using, you may get a **mysqldump version mismatch** warning. You can select **Continue Anyway** on the prompt as this should not impact the data being exported. For production environments, it is always a good idea to verify the data that was exported as well.

Once the export has completed, you should get an **Export Complete** status on the **Export Progress** screen.

#### Backup - Using MySQL Command Line

If you have the MySQL command line installed, you could use this option as it will provide for an easy way to dump your MySQL content.

Run the following command to gather a dump of your MySQL content:

```bash
mysqldump --user=DBUSER --password --host=DBHOST --port=3306 DBNAME > backupdb.sql
```

## Creating your Azure App Service

Create the destination using the [WordPress on App Service quickstart](https://learn.microsoft.com/en-us/azure/app-service/quickstart-wordpress). Follow the [WordPress migration guide](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress) to choose between plugin-based and manual migration.

The Marketplace database is created behind a private virtual network. Use a client with access to that network or the phpMyAdmin option from the migration guide. Keep TLS enabled and do not open the database to all IP addresses for the import.

## Restore Steps

### Restore Your WordPress Database

You will need the following information for your Azure DB for MySQL server:

- MySQL DB Hostname (DBHOST)
- MySQL DB User (DBUSER)
- MySQL DB Password (DBPASS)
- MySQL DB Name (DBNAME)

If you do not remember these setting from the previous step of creating the resource, you can find them by going to the Azure Portal and opening the Azure DB for MySQL resource. In the Overview blade, you will have the **Server name** and **Server admin login name**.

If you have forgotten your password, you can select **Reset password** at the top of the Overview blade.

#### Restore - Using MySQL Workbench

Open MySQL Workbench. To add a new connection, click on the plus sign **+** icon next to the section called MySQL Connections.

![MySQL Workbench](/media/2020/08/wp-mysql-workbench.png)

Enter your Azure DB for MySQL connection information into the following fields shown:

- Connection Name: DBHOST
- Hostname: DBHOST
- Username: DBUSER
- Password: DBPASS
- Default Schema: DBNAME

![MySQL Workbench Connection Info](/media/2020/08/wp-mysql-connection.png)

Click on the **Test Connection** and enter your Azure DB for MySQL password. You should receive a successful connection. If you do not, ensure your Azure DB for MySQL credentials are correct.

Click **OK** and **OK** on the Setup New Connection window.

Double click on the newly created connection box for your Azure DB for MySQL to open the MySQL connection.

To import your database, navigate to **Server > Data Import**.

![MySQL Workbench Import](/media/2020/08/wp-mysql-export.png)

In the Data Import window that opens, ensure you select **Import from Self-Contained File**. If the database has not been created on the Azure DB for MySQL, you could select **New** from the **Default Schema to be Imported To**. Otherwise, select the **Default Target Schema**.

![MySQL Workbench Import Steps](/media/2020/08/wp-mysql-import-steps.png)

Click **Start Import** to start the import process.

#### Restore - Using MySQL Command Line

Run the following command to import your MySQL dump into your MySQL database:

```bash
mysql --user=DBUSER --password --host=DBHOST --port=3306 --ssl-mode=REQUIRED DBNAME < backupdb.sql
```

### Restore Your WordPress Content

For a manual migration, upload the backed-up `wp-content` to the destination as described in the [migration guide](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress). Keep the destination `wp-config.php`, which reads the database settings from App Service. Review any custom settings before carrying them over.

## Final Steps

If you restored into a different database, update `DATABASE_NAME` in **Settings > Environment variables**. For a different MySQL server, follow the [database connection steps in the migration guide](https://learn.microsoft.com/en-us/azure/app-service/migrate-wordpress) instead of copying source credentials into the site's files.

Before moving traffic, verify that the destination serves pages and media, that permalinks work, and that you can sign in to the WordPress administration page.
