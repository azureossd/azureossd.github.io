---
title: "NodeJs GitHub Action Deployment on App Service Linux Using Publish Profile"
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

This walkthrough shows how to deploy a Node.js app to App Service on Linux from GitHub Actions using a publish profile.

> **For new workflows**, use [OpenID Connect (OIDC)](#deploy-with-openid-connect-recommended-for-new-workflows). A publish profile requires SCM basic authentication. If it is disabled or your organization does not allow it, use OIDC instead of enabling it just to follow this walkthrough.
{: .notice--info}

# Prerequisites

- An App Service on Linux app with a supported Node.js runtime. This example uses Node.js 24; use the same supported major version in the build and on the app. See [Configure a Node.js app for Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-language-nodejs).
- A Node.js repository with `package.json`, a committed `package-lock.json`, and a `start` script. For a basic web app, listen on the port supplied by App Service through `process.env.PORT`.
- Permission to configure GitHub Actions and create repository secrets. Both examples use a GitHub deployment environment named `Production`.

# Download the publish profile
{: #steps1}

In the Azure portal, open your App Service app and select **Download publish profile**. If deploying to a slot, download the profile for that slot. The publish-profile method requires **SCM Basic Auth Publishing Credentials** to be enabled on the target. This is separate from FTP basic authentication.

![Download the publish profile in the Azure portal](/media/2025/04/img1.png)

Treat the downloaded `.PublishSettings` file as a password. Do not commit it or share its contents.

# Store the publish profile in GitHub
{: #step-2}

Use your Node.js repository or fork the [sample Node.js app](https://github.com/kpsahooMS/sampleNodeJs). The sample does not include a `package-lock.json`. If your repository doesn't have one, run `npm install --package-lock-only` from the repository root using the same Node.js major version as the workflow. Commit and push `package-lock.json` to the branch that will run the workflow. Both npm caching and `npm ci` use this file.

In the repository settings, open **Secrets and variables > Actions**. Create a repository secret named `AZURE_WEBAPP_PUBLISH_PROFILE` and paste the entire publish-profile XML as its value.

![Add the publish profile as a GitHub Actions secret](/media/2025/04/img5.png)

# Add the publish-profile workflow
{: #step-3}

<span id="use-the-following-sample-workflowyml-file-for-the-setup"></span>
<span id="workflowyml-"></span>
<span id="file-githubworkflowsworkflowyml"></span>

Save this example as `.github/workflows/workflow.yml`. Replace `your-app-name` and adjust the package contents for your project. This example builds and packages at the repository root. Do not include local secrets or other files that should not be deployed.

The deploy action targets the production slot by default. To target another App Service slot, add `slot-name: your-slot-name` under `with:` in the `azure/webapps-deploy@v3` step in **either** example. For the publish-profile method, use that slot's profile. The GitHub environment named `Production` does not select an App Service slot.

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
    permissions: {}
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: node-app
      - name: Deploy to App Service
        id: deploy-to-webapp
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ env.AZURE_WEBAPP_NAME }}
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: release.zip
```
{% endraw %}

# Run the workflow
{: #step-4}

From the repository's **Actions** tab, run **Deploy Node.js to App Service** on an allowed branch. If the publish-profile deployment is rejected, confirm the secret contains the complete profile for the target app or slot and check its SCM basic authentication setting.

# Verify the deployment
{: #step-5}

Open the app URL from the deployment job and verify that the expected version responds. If deployment succeeded but the app doesn't start, review [App Service diagnostic logs](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs) and verify the configured Node.js stack and startup command.

# Deploy with OpenID Connect (recommended for new workflows)
{: #deploy-with-openid-connect-recommended-for-new-workflows}

With OIDC, GitHub exchanges a short-lived token for access to Azure. The workflow needs neither a publish profile nor a client secret, and SCM basic authentication can stay disabled.

1. Follow the [App Service GitHub Actions guide](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=openid) to configure a federated credential on a user-assigned managed identity or Microsoft Entra application. Scope **Website Contributor** to the target web app. For a deployment slot, follow the role and slot guidance in that guide.
2. Configure the federated credential for the `Production` GitHub environment. The subject for this workflow is `repo:OWNER/REPO:environment:Production`. Substitute the exact repository and environment names.
3. In GitHub, create the `Production` environment if it doesn't exist. Add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` as environment secrets. Restrict deployments to the intended branches and configure approvals where appropriate.

Keep the `build` job from the workflow above. **Replace** its `deploy` job with this one; do not add a second job targeting the same app.

{% raw %}
```yaml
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

If Azure sign-in fails, check the environment name, the federated credential subject, and the three identity values. If sign-in succeeds but deployment is denied, check the deployment identity's role and scope.

After the OIDC deployment succeeds, remove the old publish-profile secret if no other workflow uses it. Before disabling SCM basic authentication on an existing app, check [which other deployment methods depend on it](https://learn.microsoft.com/en-us/azure/app-service/configure-basic-auth-disable#deploy-without-basic-authentication).
