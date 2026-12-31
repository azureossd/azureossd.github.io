---
title: "Deploying a Python FastAPI app to App Service Linux"
author_name: "Anthony Salemo"
tags:
    - Python
    - FastAPI
    - Deploy
    - Azure DevOps
    - GitHub Actions
categories:
    - Azure App Service on Linux
    - Python
    - Deployment 
    - Troubleshooting
header:
    teaser: /assets/images/fastapi-logo.png
toc: true
toc_sticky: true
date: 2024-04-23 12:00:00
---

This post will go cover deploying a quickstart FastAPI application to a Python App Service Linux "Blessed Image".

# Overview
[FastAPI](https://fastapi.tiangolo.com/) is an aSGI-based Python framework used for building APIs. FastAPI is quick to develop with, fast, and performant. 

This post will cover how to deploy a quickstart FastAPI app to a Python "Blessed Image" on Azure App Service Linux.

# Local Development 

## Set up your virtual environment.

1. For these examples we'll be creating a basic FastAPI application to get started. Start by creating a folder for your application and `cd` into it to create and activate your virtual environment. You can review the official documentation for this [here](https://docs.python.org/3/library/venv.html). For example:

    `mkdir fastapi`

    `cd fastapi`

2. With our folder now created (or if you're using an existing one), we'll create our virtual environment below:
    
    `python -m venv .venv` 
    > **NOTE**: .venv in the name of our virtual environment, this can be changed to any arbitrary name

3. We can now activate our virtual environment using the below:
    
    `source .venv/bin/activate` (Bash on Linux or macOS)
    
    `.\.venv\Scripts\Activate.ps1` (PowerShell on Windows)

    You should now see your virtual environment name activated in your terminal.

    ![Flask App](/media/2022/02/flask-deployment-linux-01.png)

4. Run `python -m pip install fastapi "uvicorn[standard]"`, then `python -m pip freeze > requirements.txt` to record the packages for deployment.

5. Create an empty `app.py` in your project root. We'll use the below as a very basic FastAPI example:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}
```

6. Run `uvicorn app:app --reload` locally. The first `app` refers to `app.py`; the second is the FastAPI object in that module. Use `--reload` only for local development.

```sh
$ uvicorn app:app --reload
INFO:     Will watch for changes in these directories: ['C:\\Code\\fastapi']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [50036] using WatchFiles
INFO:     Started server process [48776]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

# Deployment Options
There are multiple deployment options in Python on App Service Linux such as Continuous Deployment (GitHub Actions, DevOps pipelines), External Git, Local Git, [ZipDeploy with Oryx Builder](https://docs.microsoft.com/en-us/azure/app-service/deploy-zip?tabs=cli#enable-build-automation-for-zip-deploy), etc. We'll be covering 3 of these methods below.

> **Source deployments:** Put `requirements.txt` and `app.py` at the root of your deployment package. For a source ZIP from GitHub Actions or Azure Pipelines, set `SCM_DO_BUILD_DURING_DEPLOYMENT=true` on the target app or slot before deploying. A successful CI build or ZIP upload by itself does not install dependencies in App Service. Do not include a local virtual environment in the source ZIP or set `WEBSITE_RUN_FROM_PACKAGE`; [Run from Package is not supported for Python on App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-run-package).

> **Startup:** The [current FastAPI quickstart](https://learn.microsoft.com/en-us/azure/app-service/quickstart-python) demonstrates automatic detection for its sample layout on Python 3.14 and later. This article uses `app.py` and an explicit ASGI startup command, which also works on supported older stacks when Uvicorn is installed. Use the same Python major and minor version when testing and deploying.

## Local Git
1. Navigate to your Web App and select `Deployment Center` and then click on `Local Git` and then click on `Save`.

    ![Flask App](/media/2022/02/flask-deployment-linux-03.png)
2. Copy the remote git repository from the Azure Portal.

    ![Flask App](/media/2024/04/streamlit-deployment-2.png)
3. In your local terminal run the following commands in order:
    ```bash
    git add .
    git commit -m "initial commit"
    git remote add azure https://<sitename>.scm.azurewebsites.net:443/<sitename>.git
    git push azure master
    ```
4. Then Oryx will build the application:
> **NOTE**: It would be advisable to have a .gitignore with your virtual environment name included to avoid commiting this. You can create a `.gitignore` yourself and add the name of the environment, like in our case, '.venv', and/or use this official Github Python .gitignore [here](https://github.com/github/gitignore/blob/main/Python.gitignore)

```
3:35:57 PM app-fastapi: Running oryx build...
3:35:57 PM app-fastapi: Command: oryx build /tmp/zipdeploy/extracted -o /home/site/wwwroot --platform python --platform-version 3.12 -p virtualenv_name=antenv --log-file /tmp/build-debug.log  -i /tmp/8dc63036e6ed60f --compress-destination-dir | tee /tmp/oryx-build.log
3:35:57 PM app-fastapi: Operation performed by Microsoft Oryx, https://github.com/Microsoft/Oryx
3:35:57 PM app-fastapi: You can report issues at https://github.com/Microsoft/Oryx/issues
3:35:57 PM app-fastapi: Oryx Version: 0.2.20230508.1, Commit: 7fe2bf39b357dd68572b438a85ca50b5ecfb4592, ReleaseTagName: 20230508.1
3:35:57 PM app-fastapi: Build Operation ID: fa8c3429db3b3cf2
3:35:57 PM app-fastapi: Repository Commit : d082fc8c-4fd2-4b7c-9197-c162aa72ead6
3:35:57 PM app-fastapi: OS Type           : bullseye
3:35:57 PM app-fastapi: Image Type        : githubactions
3:35:57 PM app-fastapi: Detecting platforms...
3:35:58 PM app-fastapi: Detected following platforms:
3:35:58 PM app-fastapi:   python: 3.12.2
3:35:58 PM app-fastapi: Version '3.12.2' of platform 'python' is not installed. Generating script to install it...
3:35:58 PM app-fastapi: Using intermediate directory '/tmp/8dc63036e6ed60f'.
3:35:58 PM app-fastapi: Copying files to the intermediate directory...
3:35:58 PM app-fastapi: Done in 0 sec(s).
3:35:58 PM app-fastapi: Source directory     : /tmp/8dc63036e6ed60f
3:35:58 PM app-fastapi: Destination directory: /home/site/wwwroot
3:35:58 PM app-fastapi: Downloading and extracting 'python' version '3.12.2' to '/tmp/oryx/platforms/python/3.12.2'...
3:35:58 PM app-fastapi: Detected image debian flavor: bullseye.
3:36:04 PM app-fastapi: Downloaded in 6 sec(s).
3:36:04 PM app-fastapi: Verifying checksum...
3:36:04 PM app-fastapi: Extracting contents...
3:36:07 PM app-fastapi: performing sha512 checksum for: python...
3:36:09 PM app-fastapi: Done in 11 sec(s).
3:36:09 PM app-fastapi: image detector file exists, platform is python..
3:36:09 PM app-fastapi: OS detector file exists, OS is bullseye..
3:36:10 PM app-fastapi: Python Version: /tmp/oryx/platforms/python/3.12.2/bin/python3.12
3:36:10 PM app-fastapi: Creating directory for command manifest file if it does not exist
3:36:11 PM app-fastapi: Removing existing manifest file
3:36:11 PM app-fastapi: Python Virtual Environment: antenv
3:36:11 PM app-fastapi: Creating virtual environment...
3:36:14 PM app-fastapi: Activating virtual environment...
3:36:14 PM app-fastapi: Running pip install...
3:36:20 PM app-fastapi: [19:36:15+0000] Collecting annotated-types==0.6.0 (from -r requirements.txt (line 1))
3:36:20 PM app-fastapi: [19:36:15+0000]   Downloading annotated_types-0.6.0-py3-none-any.whl.metadata (12 kB)
[... truncating output ...]
3:36:20 PM app-fastapi: [19:36:18+0000] Downloading websockets-12.0-cp312-cp312-manylinux_2_5_x86_64.manylinux1_x86_64.manylinux_2_17_x86_64.manylinux2014_x86_64.whl (131 kB)
3:36:20 PM app-fastapi: [19:36:18+0000]    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 131.2/131.2 kB 8.8 MB/s eta 0:00:00
3:36:20 PM app-fastapi: [19:36:18+0000] Installing collected packages: websockets, typing_extensions, sniffio, PyYAML, python-dotenv, idna, httptools, h11, colorama, click, annotated-types, uvicorn, pydantic_core, anyio, watchfiles, starlette, pydantic, fastapi
3:36:20 PM app-fastapi: [19:36:19+0000] Successfully installed PyYAML-6.0.1 annotated-types-0.6.0 anyio-4.3.0 click-8.1.7 colorama-0.4.6 fastapi-0.110.2 h11-0.14.0 httptools-0.6.1 idna-3.7 pydantic-2.7.0 pydantic_core-2.18.1 python-dotenv-1.0.1 sniffio-1.3.1 starlette-0.37.2 typing_extensions-4.11.0 uvicorn-0.29.0 watchfiles-0.21.0 websockets-12.0
3:36:20 PM app-fastapi: Not a vso image, so not writing build commands
3:36:20 PM app-fastapi: Preparing output...
3:36:20 PM app-fastapi: Copying files to destination directory '/tmp/_preCompressedDestinationDir'...
3:36:20 PM app-fastapi: Done in 0 sec(s).
3:36:20 PM app-fastapi: Compressing content of directory '/tmp/_preCompressedDestinationDir'...
3:36:22 PM app-fastapi: Copied the compressed output to '/home/site/wwwroot'
3:36:22 PM app-fastapi: Removing existing manifest file
3:36:22 PM app-fastapi: Creating a manifest file...
3:36:22 PM app-fastapi: Manifest file created.
3:36:22 PM app-fastapi: Copying .ostype to manifest output directory.
3:36:22 PM app-fastapi: Done in 24 sec(s).
3:36:22 PM app-fastapi: Running post deployment command(s)...
3:36:22 PM app-fastapi: Generating summary of Oryx build
3:36:22 PM app-fastapi: Parsing the build logs
3:36:22 PM app-fastapi: Found 0 issue(s)
3:36:23 PM app-fastapi: Build Summary :
3:36:23 PM app-fastapi: ===============
3:36:23 PM app-fastapi: Errors (0)
3:36:23 PM app-fastapi: Warnings (0)
3:36:23 PM app-fastapi: Triggering recycle (preview mode disabled).
3:36:23 PM app-fastapi: Deployment successful. deployer = deploymentPath = 
3:36:32 PM: Deployment to "app-fastapi" completed.
```

5. Set **Startup Command** to run the FastAPI app with Uvicorn, an ASGI server. A WSGI worker cannot serve a FastAPI app. If the app is run with a WSGI worker, a request can fail with an internal server error:

    ![FastAPI internal server error](/media/2024/04/fastapi-deployment-1.png)


    If you look at App Service Logs (assuming these are enabled), you'd see this is really failing with the following:

    ```
    TypeError: FastAPI.__call__() missing 1 required positional argument: 'send'
    ```

    Run Uvicorn on `0.0.0.0` and the port App Service routes to. This example uses the [built-in Python image's default port, 8000](https://azureossd.github.io/2023/03/24/Default-exposed-ports-of-Azure-App-Service-Linux-Blessed-Images/index.html):

    ```bash
    uvicorn app:app --host 0.0.0.0 --port 8000
    ```

    You should now be able to view the application:

    ![FastAPI root path](/media/2024/04/fastapi-deployment-2.png)
    
    > If you use Gunicorn instead, install and declare both `gunicorn` and `uvicorn-worker` and use `uvicorn_worker.UvicornWorker`. The upstream [`uvicorn.workers` module is deprecated](https://uvicorn.run/upgrading/).

## GitHub Actions

You can quickly get started with GitHub Actions by using the App Service Deployment Center. This will automatically generate a workflow file based on your application stack and commit it to your GitHub repository under `.github`. You can deploy a workflow manually using a publish profile or service principal, as well. 

![Flask App](/media/2022/02/vue-deployment-linux-05.png)

> **NOTE**: If you have numerous repositories that appear in the dropdown, you can search by typing within the text field/dropdown.

You can find more details about these steps documented here:
 - [Use the Deployment Center](https://docs.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=applevel#use-the-deployment-center)
 - [Set up a workflow manually](https://docs.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=applevel#set-up-a-workflow-manually)


The following example uses a federated identity (OpenID Connect), a source ZIP, and Oryx build automation on the target. Set the startup command on the app before running the workflow. Configure `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` as described in the [GitHub Actions deployment guide](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=openid), and match the federated credential to the `Production` GitHub environment.

{% raw %}
```yaml
name: Build and deploy Python app to Azure Web App - my-fastapi-app

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python version
        uses: actions/setup-python@v5
        with:
          python-version: '3.14'
      
      - name: Install dependencies
        run: python -m pip install -r requirements.txt
        
      # Optional: Add step to run tests here (PyTest, Django test suites, etc.)

      - name: Zip artifact for deployment
        run: zip release.zip app.py requirements.txt

      - name: Upload artifact for deployment jobs
        uses: actions/upload-artifact@v4
        with:
          name: python-app
          path: release.zip

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: 'Production'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    permissions:
      id-token: write #This is required for requesting the JWT

    steps:
      - name: Download artifact from build job
        uses: actions/download-artifact@v4
        with:
          name: python-app

      - name: Login to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: 'Deploy to Azure Web App'
        uses: azure/webapps-deploy@v3
        id: deploy-to-webapp
        with:
          app-name: 'my-fastapi-app'
          package: release.zip
```
{% endraw %}

Replace `my-fastapi-app` with your app name. If your app includes additional modules or assets, include them in the ZIP without wrapping the project in an extra directory. For a non-production slot, set `slot-name` in the deploy action and configure build automation and startup on that slot. The GitHub `Production` environment does not select an App Service slot.

If your existing workflow uses a [publish profile](https://learn.microsoft.com/en-us/azure/app-service/deploy-github-actions?tabs=applevel), configure startup on the target app or slot. The deploy action does not support `startup-command` with a publish profile.

Below is the output we'd see in the 'Actions' tab on Github after setting up Actions and pushing a new commit to trigger a deployment.

![Flask App](/media/2022/02/flask-deployment-linux-05.png)

## Azure DevOps
You can use Azure Pipelines to build your FastAPI application. For FastAPI apps, you can still use your typical `pip` and `python` based commands. You can review more details here: [YAML Pipeline explained](https://docs.microsoft.com/en-us/azure/devops/pipelines/ecosystems/python-webapp?view=azure-devops#yaml-pipeline-explained).

Here is an example on how to implement Azure Pipelines with App Service Linux.

1. Create a new DevOps project then go to `Pipelines` and select `Create Pipeline`.
2. Select your code repository.
3. Select `Python to Linux Web App on Azure` template.
4. Select the web app where you will deploy.
5. A default pipeline `.yaml` definition will be generated:
    - Set `pythonVersion` to match the App Service Python version. This example uses Python 3.14.

        ```yaml
            pythonVersion: '3.14'
        ```

        It's then included in the UsePythonVersion@0 task

        ```yaml
          - task: UsePythonVersion@0
            inputs:
              versionSpec: '$(pythonVersion)'
            displayName: 'Use Python $(pythonVersion)'
        ```

    - If desired you can change the startup command via the `AzureWebApp@1` Deployment task

        ```yaml
          - task: AzureWebApp@1
            displayName: 'Deploy Azure Web App : yourwebappname'
            inputs:
              azureSubscription: $(azureServiceConnectionId)
              appName: $(webAppName)
              appType: webAppLinux
              package: $(Pipeline.Workspace)/drop/$(Build.BuildId).zip
              startUpCommand: 'uvicorn app:app --host 0.0.0.0 --port 8000'
        ```

  > **NOTE**: To avoid any definition errors in the yaml, add the property `appType` set to `webAppLinux` as seen in the above task.

7. Save and `run` the pipeline.

This example tests dependency installation on the build agent, then publishes a source ZIP. Enable Oryx on the target app so it installs the dependencies again in the App Service environment.

```yaml
trigger:
- main

variables:
  # Azure Resource Manager connection created during pipeline creation
  azureServiceConnectionId: '0000000-0000-0000-0000-00000000'

  # Web app name
  webAppName: 'yourwebappname'

  # Agent VM image name
  vmImageName: 'ubuntu-latest'

  # Environment name
  environmentName: 'yourwebappname'

  # The directory containing app.py and requirements.txt.
  projectRoot: $(System.DefaultWorkingDirectory)

  pythonVersion: '3.14'

stages:
- stage: Build
  displayName: Build stage
  jobs:
  - job: BuildJob
    pool:
      vmImage: $(vmImageName)
    steps:
    - task: UsePythonVersion@0
      inputs:
        versionSpec: '$(pythonVersion)'
      displayName: 'Use Python $(pythonVersion)'

    - script: |
        python -m pip install -r requirements.txt
      workingDirectory: $(projectRoot)
      displayName: 'Check dependency installation'

    - script: zip "$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip" app.py requirements.txt
      workingDirectory: $(projectRoot)
      displayName: 'Package the application source'

    - upload: $(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip
      displayName: 'Upload package'
      artifact: drop

- stage: Deploy
  displayName: 'Deploy Web App'
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeploymentJob
    pool:
      vmImage: $(vmImageName)
    environment: $(environmentName)
    strategy:
      runOnce:
        deploy:
          steps:

          - task: AzureWebApp@1
            displayName: 'Deploy Azure Web App : yourwebappname'
            inputs:
              azureSubscription: $(azureServiceConnectionId)
              appName: $(webAppName)
              appType: webAppLinux
              package: $(Pipeline.Workspace)/drop/$(Build.BuildId).zip
              startUpCommand: 'uvicorn app:app --host 0.0.0.0 --port 8000'
```
> **NOTE**: Depending on how you set up your pipeline, you may have to authorize permission for deployment. This is a one-time task, below is a screenshot of what you may see:

![Flask App](/media/2022/02/vue-deployment-linux-07.png)

![Flask App](/media/2022/02/flask-deployment-linux-06.png)

# Troubleshooting
## `requirements.txt` or .py files not found during deployment

  **Scenario**: When deploying from you may see a `Could not find setup.py or requirements.txt; Not running pip install`:

  - **Resolution**: Make sure you `cd` into the correct project folder. For example, there is a chance that the deployment was done from a parent directory that contains your project folder. Make sure you are in the project folder containing your `.py` files, `requirements.txt`, etc.:
      
    ```
      parentfolder/
        myproject/
          app.py
          requirements.txt
          .gitignore
    ```

    > **NOTE**: This may also manifest as by showing the default Azure App Service 'splash'/welcome page and the following message in logging: `No framework detected; using default app from /opt/defaultsite`


## Failed to find attribute 'app' in 'app'

**Scenario**: You may see `Failed to find attribute 'app' in 'app'` if your aSGI callable in your main `.py` file is not named `app`. For example: 

```python
app = FastAPI()
```


  - **Resolution**: Make the startup command match the module and ASGI object. For `app.py` with an object named `fastapi`, use:

    `uvicorn app:fastapi --host 0.0.0.0 --port 8000`

## Error: Couldn't detect a version for the platform 'python' in the repo.
This would happen during the deployment phase on either Github Actions or Azure Devops. Ensure the following:
- The project structure matches is defined [here](https://github.com/microsoft/Oryx/blob/main/doc/runtimes/python.md#detect)
- If using a .zip (such as in GitHub Actions), ensure the zip if unzipped first (if not using the `package` property) - or - if using the `package` property, pass the correct zip name with the appropriate project structure


## TypeError: FastAPI.__call__() missing 1 required positional argument: 'send'

 ```
TypeError: FastAPI.__call__() missing 1 required positional argument: 'send'
```

This error can occur when a WSGI worker tries to serve a FastAPI ASGI app. Use `uvicorn app:app --host 0.0.0.0 --port 8000` or configure Gunicorn with an installed ASGI worker such as `uvicorn_worker.UvicornWorker`.

##  ModuleNotFoundError: No module named 'uvicorn'

Ensure `uvicorn` is declared in `requirements.txt` and verify that the deployment log shows the dependencies were installed. If running Gunicorn with `uvicorn_worker.UvicornWorker`, also declare `gunicorn` and `uvicorn-worker`.

## Container start failures and other troubleshooting
Some of what's described in this troubleshooting - and much else which is under the [Python - Availability and Post Deployment issues](https://azureossd.github.io/python/#availability-and-post-deployment-issues) section can cause various runtime errors or the container  (application) failing to start.

This will manifest as `Application Error : (` when browsing or making a request to the site (which will return as a HTTP 503). Or, may show is `Container exited` / `Container didnt respond to HTTP pings on port [port]`

Use the above link to view through other various troubleshooting that is not called out in this post directly.