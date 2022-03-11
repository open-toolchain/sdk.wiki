Use this tutorial to understand how to create an open toolchain that supports different deployment strategies, how they are implemented in IBM Cloud Continuous Delivery service, and how to develop and deploy a simple web app to IBM Cloud Code Engine using them. The toolchain implements standard DevOps practices like code scanning, acceptance tests, git repo, CI, and CD capabilities. After you create the toolchain, changing your app's code and pushing the change to the Git Repos and Issue Tracking repository (repo) causes the Tekton-based delivery pipeline to automatically build and deploy the code.

## Overview

[Tekton](https://www.ibm.com/cloud/blog/tekton-a-modern-approach-to-continuous-delivery) is an open-source, vendor-neutral, Kubernetes-native framework that you can use to build, test, and deploy apps. Tekton provides a set of shared components for building [continuous integration](https://www.ibm.com/garage/method/practices/code/practice_continuous_integration/) and [continuous delivery](https://www.ibm.com/garage/method/practices/deliver/practice_continuous_delivery/) (CICD) systems. As an open-source project, Tekton is managed by the [Continuous Delivery Foundation](https://cd.foundation/) (CDF), which has the goal of modernizing continuous delivery by providing industry specifications for pipelines, workflows, and other building blocks. With Tekton, you can build, test, and deploy across cloud providers or on-premise systems by abstracting the underlying implementation details.

## Set up the toolchain name and region

Review the default information for the toolchain settings. The toolchain's name identifies it in IBM Cloud. Make sure that the toolchain's name is unique within your toolchains for the same region and resource group in IBM Cloud.

**Note**: The toolchain region can differ from the Code Engine project and container registry regions.

TODO: change this image
![Kubernetes secure app toolchain name and region](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/name_region.png)

## Before you begin

To set up the prerequisites for your toolchains, follow these steps:

1. Set up an [IBM Cloud account](https://cloud.ibm.com/registration). Code Engine requires Pay-As-You-Go account type at a minimum (Lite accounts are not supported). Depending on your IBM Cloud account type, access to certain resources might be limited. Depending on your account plan limits, certain capabilities that are required by some of the deployment strategies might not be available. For more information, see [Setting up your IBM Cloud account](https://cloud.ibm.com/docs/account?topic=account-account-getting-started) and [Upgrading your account](https://cloud.ibm.com/docs/account?topic=account-upgrading-account).
2. You need an API key. You can create them by using either the UI or the CLI.
3. You will need an instance of the [Continuous Delivery](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-getting-started) service.
4. **Optional**. Store your secrets in a secrets management vault and manage them centrally from a single location. [Managing IBM Cloud secrets](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manage-secrets-ibm-cloud) can help you to choose from various secrets management and data protection offerings. If you don't already have an instance of the secrets management vault provider of your choice, create one.
5. **Optional**. Create a namespace by using the container registry command line. In a command-line window, enter the command:
*ibmcloud cr namespace-add <my namespace>*
Alternatively, you can create a namespace on the [Container Registry](https://cloud.ibm.com/registry/namespaces) page. For more information, see [IBM Cloud Container Registry](https://cloud.ibm.com/docs/Registry?topic=Registry-getting-started#getting-started) service.

## Continuously deliver an app to a Code Engine project

The target project is configured during toolchain setup (by using an IBM Cloud API key and project name). You can later change these settings by altering the Delivery Pipeline configuration. Any code merged to the target Git repository branch is automatically built, validated, and deployed into the Code Engine project.

## Guided setup for the toolchain

Any of the methods in this tutorial take you to the guided setup experience. You are guided through the toolchain setup process in a logical order, and you are presented with the recommended configuration options that are needed to create your toolchain.

A progress indicator shows the steps to complete the configuration. You can use the progress indicator to navigate to a previous step with a mouse click. The configuration options for the current step are displayed in the main area of the page.

TODO: change this image 
![Guided setup to create the toolchain](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/welcome.png)

To advance to the next step, click **Continue**. You can advance to the next step only when the configuration for the current step is complete and valid. You can navigate to the previous step by clicking **Back**.

Some steps include an **Advanced Options** toggle. These steps, by default, present you with the minimum recommended configuration needed. However, advanced users that need finer-grained control can click the **Advanced Options** toggle to reveal all options for the underlying integration.

TODO: change this image
![Setup Advanced options toggle](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/advacned_options.png)

After all the steps are successfully completed, you create the toolchain by clicking **Create** on the Summary step.

**TIP**: You can always go back to the previous or explore the next steps in the guided installer. The toolchain installer retains all the configuration settings from the successive steps.

## Start the toolchain setup

You'll create a "Develop a Code Engine app" toolchain. For this task, you need your API key and Code Engine project name.

Start the toolchain configuration by clicking the **Create toolchain** button.

[![Create toolchain](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/create_toolchain_button.png "Create toolchain")](https://cloud.ibm.com/devops/setup/deploy?repository=https://github.com/open-toolchain/code-engine-toolchain&env_id=ibm:yp:us-south)

## Set up tool integrations

Multiple repositories must be configured during the guided setup, as described in the following sections.

### Application

The Application step configures the application source code repository, as shown in the following image. The recommended options are displayed by default, but you can click the **Advanced Options** toggle to see all of the configuration options available for the underlying Git integration. The default behavior of the toolchain is to `Use default sample`, which creates an IBM hosted GRIT Repository that contains a simple, sample application. You can change the name of the application repository.

The region of the repository remains the same as the region of the toolchain.

The toolchain template provides [a sample NodeJS](https://github.com/open-toolchain/hello-helm) app. If you want to link an existing Application Repository for the toolchain, select the `Bring your own app` option, and provide it as input to the `Repository URL` field. As noted earlier, the toolchain currently supports linking only to existing GRIT repositories.

By default, the application repository template will be cloned to your Git Repo and Issue Tracking organization. To change the organization, enable **Advanced options**, and edit the **Repository owner** field.

TODO: change this image

![Kubernetes secure app repository](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/app_repo.png)

## Secrets

Several tools in this toolchain require secrets to access privileged resources. An IBM Cloud API key is an example of such a secret. All secrets should be stored securely in a secrets vault and then referenced as required by the toolchain.

With IBM Cloud, you can choose from various secrets management and data protection offerings that help you to protect your sensitive data and centralize your secret. The Secrets step allows you to specify which secret vault integrations are added to your toolchain. Use the provided toggles to add or remove the vault integrations that you require as explained in [Managing IBM Cloud secrets](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manage-secrets-ibm-cloud). This documentation gives you information on prerequisites and how to use a list of prescribed secret names that are otherwise known as hints. By using hints in a template, a toolchain can be automatically populated with preconfigured secrets without any need to manually select them from various vault integrations that are attached to the toolchain.

This tutorial uses IBM Secrets Manager as the vault for secrets.

![Kubernetes secure app Secretes options](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/secrets.png)


Use [IBM Secrets Manager](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-getting-started) to securely store and apply secrets like API keys, Image Signature, or HashiCorp credentials that are part of your toolchain.

![Kubernetes secure app Secretes options](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/secret-manager.png)

Refer to the details for [IBM Key Protect](https://cloud.ibm.com/docs/devsecops?topic=devsecops-cd-devsecops-tekton-ci-compliance#cd-devsecops-key-protect-ci) or [HashiCorp](https://cloud.ibm.com/docs/devsecops?topic=devsecops-cd-devsecops-tekton-ci-compliance#cd-devsecops-vault-ci) vault for managing your secrets in case you plan to use either of them instead of Secrets Manager

## Optional tools

**Orion WebIDE**

The Eclipse [Orion Web IDE](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-web_ide) is a browser-based development environment where you can develop for the web in JavaScript, HTML, and CSS with the help of content assist, code completion, and error checking.
No additional configuration is needed to use this tool.

**DevOps Insights**

[IBM Cloud DevOps Insights](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-di_working) is included in the created toolchain. You do not need to provide any configuration steps for DevOps Insights, the CI pipeline will automatically use the insights instance included in the toolchain.  DevOps Insights aggregates code, test, build, and deployment data to provide visibility into the velocity and quality of all your teams and releases.

![Kubernetes secure app Optional tools](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/optional.png)

## Create the toolchain

On the Summary page, click **Create**, and wait for the toolchain to be created.

**TIP**: The individual toolchain integrations can be configured also after the pipeline is created.

TODO: change this image
![Kubernetes secure app toolchain Summary](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/setup/summary.png)

## Exploring the toolchain
The created toolchain will look like this:

TODO: change this image
![toolchain created](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/explore/toolchain_created.png)

### Understanding the pipelines

It contains two pipelines:

* **Pull Request (PR) Pipeline:** This pipeline is triggered when a merge or pull request is created in the application source code repository. Typically, this request is manually created by the application source code developer to merge changes from their development branch to the default branch or any other branch. The PR Pipeline runs the Unit Test and Static Scans on the Application Source Code.
* **Continuous Integration (CI) Pipeline:** This pipeline is triggered when a change is merged to the default branch of the application source code repository. The CI Pipeline runs the Unit Test, Code Coverage, Static Scans on the application source code, CIS check, and bill of materials (BOM) check. The CI Pipeline also generates the binary build artifact and uploads them to the IBM Container Registry as configured in the toolchain. And the CI Pipeline generates the metadata of the build artifacts and stores it in the inventory repository. After the container image is uploaded, the pipeline then deploys the application to the selected Code Engine project using the container image.

### Run the PR and CI Pipeline

To start the PR pipeline, you should create a merge request in your application repository. To achieve this, do the following:
1. On the toolchain page, click the application repository tile. By default, it gets created with a name code-engine-toolchain-<timestamp>
1. Create a branch from `master`
1. Update some code in the sample node app or readme file and Save changes.
1. Submit merge request.
1. Back on the toolchain page, click the `pr-pipeline` tile. Observe: the PR pipeline has been initiated.

The corresponding Merge Request in your application repository will be in the "Pending" state until all the stages of the PR Pipeline finish successfully.

After the PR Pipeline run is successful, you can click it to explore numerous steps completed.

![PR pipeline successful](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/explore/pr_pipeline_success.png)

1. Navigate back to the merge request.
1. Merge the request so that your changes are copied to the master branch of your application repository: the CI pipeline is automatically triggered.
1. On the CI toolchain page, click the `ci-pipeline` tile.
1. Observe: a pipeline run is running. Wait for the pipeline run to complete.

After the CI Pipeline run is successful, you can click it to explore the completed steps.

![CI pipeline successful](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/explore/ci_pipeline_success.png)

In the secure app development world, shift left is a practice referred to as preventing and finding issues like defects, security vulnerabilities and performing compliance checks early in the software delivery process.

* Checks that can be run on the code/repository itself and do not need the built image, should be run as early as possible to prevent non-compliant code from being merged to the master branch of the repository. Evidence is not collected from the PR pipeline, its goal is to shift compliance checks, as far left as possible.
* All checks are done every pipeline run, even if a previous check fails, the pipeline progresses to the next one. To evaluate if you have any failures in your run, you need to check the final step of your pipeline, which has a pipeline evaluator.

Results from unit tests run, vulnerability scans are published to the DevOps Insights instance inside the toolchain. You can navigate to it by clicking the DevOps Insights tool card in the toolchain. You can review the collected evidence on the Quality Dashboard page.

![Toolchain CI results](https://github.com/open-toolchain/sdk/blob/master/images/deployment_strategies/kub/explore/ci_test_results_DOI.png)