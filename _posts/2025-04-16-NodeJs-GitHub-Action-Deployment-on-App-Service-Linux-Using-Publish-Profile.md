---
title: "Deploy Node.js to App Service on Linux with GitHub Actions and OpenID Connect"
author_name: "Kaliprasad Sahoo"
tags:
    - Nodejs
    - Deployment
    - Azure DevOps Pipelines
    - GitHubAction
categories:
    - Azure App Service on Linux
    - Deployment
    - Azure DevOps
header:
    teaser: /assets/images/azure-devops-logo.png
toc: true
toc_sticky: true
date: 2025-04-16 12:00:00
---

# Overview

Deploy a Node.js app to App Service on Linux from GitHub Actions using OpenID Connect (OIDC). With OIDC, GitHub exchanges a short-lived token for access to Azure. The workflow does not need a publish profile or a client secret, and SCM basic authentication can stay disabled.

> **Migrating from a publish profile?** A publish profile is a deployment credential and requires SCM basic authentication. If App Service says basic authentication is disabled when you try to download the profile, use OIDC rather than enabling basic authentication for this deployment. After the OIDC deployment succeeds, remove the old publish-profile secret from GitHub. Before disabling SCM basic authentication on an existing app, check [which other deployment methods depend on it](https://learn.microsoft.com/en-us/azure/app-service/configure-basic-auth-disable#deploy-without-basic-authentication).
{: .notice--info}

# Prerequisites

- An App Service on Linux app with a supported Node.js runtime. This example uses Node.js 24; use the same supported major version in the build and on the app. See [Configure a Node.js app for Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-language-nodejs).
- A Node.js repository with `package.json`, a committed `package-lock.json`, and a `start` script. For a basic web app, listen on the port supplied by App Service through `process.env.PORT`.
- Permission to configure GitHub Actions and its deployment environment. Work with your Azure administrator if you need an identity, federated credential, or role assignment.

# Set up Azure access
{: #steps1}

Follow [the App Service GitHub Actions guide](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=openid) to create or reuse a user-assigned managed identity or Microsoft Entra application with a federated credential. For this workflow:

- Scope the **Website Contributor** role to the target web app. If you adapt the workflow to a deployment slot, follow the role and slot guidance in the linked guide.
- Configure the federated credential for the `Production` GitHub environment. Its subject is `repo:OWNER/REPO:environment:Production`. Use the exact repository and environment names.

# Configure the GitHub environment
{: #step-2}

In the GitHub repository, create an environment named `Production`. Add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` as environment secrets, using the values for the Azure identity and subscription. Restrict deployments to the intended branches and configure approvals where appropriate.

# Add the workflow
{: #step-3}

<span id="use-the-following-sample-workflowyml-file-for-the-setup"></span>
<span id="workflowyml-"></span>
<span id="file-githubworkflowsworkflowyml"></span>

Save this example as `.github/workflows/workflow.yml`. Replace `your-app-name` and adjust the package contents for your project. This example builds and packages at the repository root. Do not include local secrets or other files that should not be deployed.

{% raw %}
```yaml
name: Deploy Node.js to App Service

on:
  workflow_dispatch:

env:
  AZURE_WEBAPP_NAME: your-app-name
  NODE_VERSION: '24.x'

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: npm
      - name: Install, build, and test
        run: |
          npm ci
          npm run build --if-present
          npm test --if-present
          npm prune --omit=dev
      - name: Package the app
        run: zip -qr "$RUNNER_TEMP/release.zip" . -x '.git/*' '.github/*' '.env*' '*/.env*' '.npmrc' '*/.npmrc'
      - uses: actions/upload-artifact@v4
        with:
          name: node-app
          path: ${{ runner.temp }}/release.zip
          if-no-files-found: error

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: Production
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: node-app
      - name: Sign in to Azure with OIDC
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy to App Service
        id: deploy-to-webapp
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ env.AZURE_WEBAPP_NAME }}
          package: release.zip
```
{% endraw %}

# Run the workflow
{: #step-4}

From the repository's **Actions** tab, run **Deploy Node.js to App Service** on an allowed branch. Review the build, Azure sign-in, and deployment steps separately. If Azure sign-in fails, check the `Production` environment name, the federated credential subject, and the three identity values. If sign-in succeeds but deployment is denied, check the deployment identity's role and scope on the target app.

# Verify the deployment
{: #step-5}

Open the app URL from the deployment job and verify that the expected version responds. If deployment succeeded but the app doesn't start, review [App Service diagnostic logs](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs) and verify the configured Node.js stack and startup command.
