Use this tutorial to understand how to create an open toolchain that supports different deployment strategies, how they are implemented in IBM Cloud Continuous Delivery service, and how to develop and deploy a simple web app to IBM Cloud Code Engine using them. The toolchain implements standard DevOps practices like code scanning, acceptance tests, git repo, CI, and CD capabilities. After you create the toolchain, changing your app's code and pushing the change to the Git Repos and Issue Tracking repository (repo) causes the Tekton-based delivery pipeline to automatically build and deploy the code.

## Overview

[Tekton](https://www.ibm.com/cloud/blog/tekton-a-modern-approach-to-continuous-delivery) is an open-source, vendor-neutral, Kubernetes-native framework that you can use to build, test, and deploy apps. Tekton provides a set of shared components for building [continuous integration](https://www.ibm.com/garage/method/practices/code/practice_continuous_integration/) and [continuous delivery](https://www.ibm.com/garage/method/practices/deliver/practice_continuous_delivery/) (CICD) systems. As an open-source project, Tekton is managed by the [Continuous Delivery Foundation](https://cd.foundation/) (CDF), which has the goal of modernizing continuous delivery by providing industry specifications for pipelines, workflows, and other building blocks. With Tekton, you can build, test, and deploy across cloud providers or on-premise systems by abstracting the underlying implementation details.

## Understanding the deployment strategies

Please refer to [Understanding the deployment strategies](https://github.com/open-toolchain/sdk/wiki/Understanding-the-deployment-strategies) to know more about the deployment strategies currently implemented with IBM Cloud.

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

