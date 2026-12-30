---
title: "Setup SMTP in Drupal 8 on Azure Webapp"
categories:
  - Azure App Service on Windows
  - Drupal
  - SMTP
  - How-To
date: 2017-10-09 14:33:51
tags:
author_name: Yi Wang
---

> **Historical Drupal 8 and Windows guidance:** [Drupal 8 has reached end of life](https://www.drupal.org/psa-2021-11-30), and built-in PHP on App Service on Windows is no longer supported. Follow [Drupal's upgrade guide](https://www.drupal.org/docs/upgrading-drupal/upgrading-drupal) and move to [App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php). If your supported Drupal mail module needs an SMTP relay, check its authentication requirements and the provider's current instructions; [Azure Communication Services Email SMTP](https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-smtp-overview) is one option.
{: .notice--warning}

The steps and screenshots below record the old Drupal 8 SMTP setup. They are not current instructions for Drupal or Microsoft 365.

1.Download smtp module 8.x-1.x-dev from [https://www.drupal.org/project/smtp/releases/8.x-1.x-dev](https://www.drupal.org/project/smtp/releases/8.x-1.x-dev) 

2.Extract "smtp-8.x-1.x-dev" and copy "smtp" folder to 

"D:\\home\\site\\wwwroot\\modules" 

3.Login as Drupal admin, find Extend -> MAIL->SMTP Authentication Support, check it and click install 

[![](/media/2017/10/drupal8smtp_1-1024x181.png)](/media/2017/10/drupal8smtp_1.png) 

4.Configure SMTP module, find Configuration -> SYSTEM -> SMTP Authentication Support 

[![](/media/2017/10/drupal8smtp_31.png)](/media/2017/10/drupal8smtp_31.png) 

[![](/media/2017/10/drupal8smtp_4.png)](/media/2017/10/drupal8smtp_4.png) 

5.Save the settings, you should see the message and notification that test email has sent 

[![](/media/2017/10/drupalsmtp_2-1024x270.png)](/media/2017/10/drupalsmtp_2.png) 

6.Verify from your email, 

[![](/media/2017/10/drupal8smtp_5.png)](/media/2017/10/drupal8smtp_5.png)