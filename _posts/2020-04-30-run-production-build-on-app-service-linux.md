---
title: "Running Production Build Nodejs Apps on App Service Linux"
author_name: "Toan Nguyen"
tags:
    - ReactJS
    - Startup
categories:
    - Azure App Service on Linux # Azure App Service on Linux, Azure App Service on Windows, Function App, Azure VM, Azure SDK
    - Nodejs # Python, Java, PHP, Nodejs, Ruby, .NET Core
    - ReactJS
    - Angular
    - ExpressJS # Django, Spring Boot, CodeIgnitor, ExpressJS
    - How-To
    - Configuration # How-To, Diagnostics, Configuration, Troubleshooting, Performance
header:
    teaser: "/assets/images/nodelinux.png" 
toc: true
toc_sticky: true
date: 2020-04-30 12:00:00
---

This walkthrough serves an already-built static frontend from the built-in Node.js stack on App Service on Linux. Build the project before deploying the output, or use [App Service build automation](https://learn.microsoft.com/en-us/azure/app-service/configure-language-nodejs#customize-build-automation) to create it during deployment. Check your framework's actual output path. Apps that need server-side rendering or a Node.js API must start their application server instead.

## PM2 Serve

1. In the Azure Portal, go to *Configuration*.
1. Select *General* and locate the *Startup Command* box.
1. If your deployed files are under `/home/site/wwwroot/build`, use:
    ```bash
    pm2 serve /home/site/wwwroot/build 8080 --no-daemon
    ```
1. If the content is under `dist`, make sure to use the following.
    ```bash
    pm2 serve /home/site/wwwroot/dist 8080 --no-daemon
    ```

1. Press Save.

These examples assume App Service routes to port `8080`. If the configured port is different, use that port instead. For a single-page app with client-side routes, add `--spa` to serve `index.html` for those routes.

## Process File

1. Create `process.json` in `/home/site/wwwroot`.
1. This example serves files in `build`. Change the path to `/home/site/wwwroot/dist` if your framework outputs to `dist`.
	
    ```json
    {
      "apps": [
        {
          "name": "static-site",
          "script": "serve",
          "env": {
            "PM2_SERVE_PATH": "/home/site/wwwroot/build",
            "PM2_SERVE_PORT": 8080
          }
        }
      ]
    }
    ```
1. In the Azure Portal, go to *Configuration*.
1. Select *General* and enter `pm2 start /home/site/wwwroot/process.json --no-daemon` in the *Startup Command* box. Keep PM2 in the foreground so the container stays running.
1. Press Save.

Use the port App Service routes to for `PM2_SERVE_PORT`. For client-side routes, set `PM2_SERVE_SPA` to `"true"` in `env`.