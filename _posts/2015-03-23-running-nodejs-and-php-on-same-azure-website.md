---
title: "Running Nodejs and php on Same Azure website"
tags:
  - PHP
  - php nodejs
categories:
  - PHP
  - Nodejs
date: 2015-03-23 15:31:00
author_name: Prashanth Madi
---

> **Historical guidance:** PHP is no longer supported as a built-in runtime on App Service on Windows. Move PHP workloads to [App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-php). The IIS and iisnode steps below are retained for existing deployments, not for new apps.
{: .notice--warning}

This post shows how PHP and Node.js were hosted together using iisnode.

1\. Create a new azure website:

[![](/media/2019/03/2352.new_azure_website.PNG)](/media/2019/03/2352.new_azure_website.PNG)

**2\. Integrate source control using azure portal**

\- Go to website default page and click on setup deployment from source control

[![](/media/2019/03/2480.git_setup.PNG)](/media/2019/03/2480.git_setup.PNG)

Above step would create a Git repository and you can access its url using Deployments tab.

[![](/media/2019/03/1374.git_url.PNG)](/media/2019/03/1374.git_url.PNG)

## 3. Download the chat example

The original example used the Socket.IO 1.3.5 release. These instructions describe that historical release, not current Socket.IO.

1.  Download the release archive and extract it.
    
2.  Extract the archive and copy the **examples\\chat** directory to a new location. For example, **\\node\\chat**.
    

**4. Add Socket.IO to `package.json`**

```json
{
  "name": "socket.io-chat",
  "version": "0.0.0",
  "description": "A simple chat client using socket.io",
  "main": "index.js",
  "author": "Grant Timmerman",
  "private": true,
  "license": "BSD",
  "dependencies": {
    "express": "3.4.8",
    "socket.io": "^1.3.4"
  }
}
```

**5. Update `index.js`**

Replace `var io = require('../..')(server);` with:

```javascript
var io = require('socket.io')(server);
```

**6. Add `web.config` to the project root**

```xml
<?xml version="1.0" encoding="utf-8"?>
    <configuration>
    <system.webServer>
    <webSocket enabled="false" />
    <handlers>
    <!-- Route index.js through iisnode. -->
    <add name="iisnode" path="index.js" verb="*" modules="iisnode"/>
    </handlers>
    <rewrite>
    <rules>
    <!-- check if its root url and navigate to default page -->
    <rule name="Index Request" enabled="true" stopProcessing="true">
    <match url="^$" />
    <action type="Redirect" url="/index.php" logRewrittenUrl="true" />
    </rule>
    <!-- Do not interfere with requests for node-inspector debugging -->
    <rule name="NodeInspector" patternSyntax="ECMAScript" stopProcessing="true">
    <match url="^index\.js/debug[/]?" />
    </rule>
    <!-- consider whether the incoming URL matches a physical file in the /public folder -->
    <rule name="StaticContent">
    <action type="Rewrite" url="public{REQUEST_URI}"/>
    </rule>
    <!-- All other URLs are mapped to the node.js site entry point -->
    <rule name="DynamicContent">
    <conditions>
    <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="True"/>
    </conditions>
    <action type="Rewrite" url="index.js"/>
    </rule>
    </rules>
    </rewrite>

    <!-- 'bin' directory has no special meaning in node.js and apps can be placed in it -->
    <security>
    <requestFiltering>
    <hiddenSegments>
    <remove segment="bin"/>
    </hiddenSegments>
    </requestFiltering>
    </security>
    
    <!-- Make sure error responses are left untouched -->
    <httpErrors existingResponse="PassThrough" />
    </system.webServer>
</configuration>
```

**7. Add `index.php` to the `public` folder**

```php
<?php
echo "Hello World from PHP";
```

8\. Commit your changes to Azure website using any git client using the git repository url  from deployment tab in Azure portal

The deployment installed the modules listed in `package.json` into `node_modules`.

 Troubleshooting :

If `/socket.io/socket.io.js` is not found, check whether Socket.IO is installed in `node_modules`.
