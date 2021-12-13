In this tutorial, you learn how to create an open toolchain by using [IBM Cloud Satellite](https://www.ibm.com/cloud/satellite). You also learn how toolchains are implemented in the IBM Cloud Continuous Delivery service and how to develop and deploy a simple web application (app) by using toolchains.

IBM Cloud Satellite brings public cloud services to any environment.
Thus, customers with stringent regulatory requirements can harness the flexibility and agility of public cloud services to their secure on-premises data center. This is achieved using [Satellite config](https://cloud.ibm.com/docs/satellite?topic=satellite-cluster-config) as deployment mechanism.

This tutorial uses Rolling deployment strategy that has Kubernetes [cluster group](https://cloud.ibm.com/docs/satellite?topic=satellite-setup-clusters-satconfig#setup-clusters-satconfig-groups) as the deployment target. The toolchain that is used in this tutorial implements standard DevOps practices such as code scanning, acceptance tests, Git repos, and continuous integration and continuous delivery capabilities. After you create a Kubernetes cluster group and a toolchain, you change your app's code and push the change to the Git Repos and Issue Tracking repo. When you push changes to your repo, the Tekton-based delivery pipeline automatically builds and deploys the code.

[Tekton](https://www.ibm.com/cloud/blog/tekton-a-modern-approach-to-continuous-delivery) is an open source, vendor-neutral, Kubernetes-native framework that you can use to build, test, and deploy apps. Tekton provides a set of shared components for building [continuous integration](https://www.ibm.com/garage/method/practices/code/practice_continuous_integration/) and [continuous delivery](https://www.ibm.com/garage/method/practices/deliver/practice_continuous_delivery/) systems. As an open source project, Tekton is managed by the [Continuous Delivery Foundation](https://cd.foundation/). The goal is to modernize continuous delivery by providing industry specifications for pipelines, workflows, and other building blocks. With Tekton, you can build, test, and deploy across cloud providers or on-premises systems by abstracting the underlying implementation details. Tekton pipelines are built into [Continuous Delivery](https://www.ibm.com/cloud/blog/announcements/build-and-deliver-using-tekton-enabled-pipelines). For more information about the IBM Cloud Kubernetes Service, see [IBM Cloud Kubernetes Service](https://www.ibm.com/garage/method/practices/run/tool_ibm_container)

**Tip**: The template that is used in this tutorial works with  the Standard plan for Kubernetes.

**TODO**: 
1.check all urls working.
2. Need to get all images.

You can use a deployment strategy to update an application in a production environment, in a controlled manner. Using a deployment strategy can provide the following benefits:

* Avoid application downtime.
* Enable production testing of new functions without impacting customers.
* Limit the impact of production issues to a subset of users.
* Enable rapid rollback to the previous version if issues are found.

Many possible deployment strategies are available. In general, they depend on running multiple instances of the application and managing how the various instances are updated. You can pre-configure the following common deployment strategy in Continuous Delivery with IBM Cloud Satellite as the deployment mechanism:

Rolling update
:   Rolling update deployment strategy is simple, fast, and has low runtime resource requirements. However, because each running instance is taken down and updated individually, avoiding downtime, rollback requires you to deploy the previous release again. This time consuming approach might cause issues if the current version of the app in production is broken.


## Before you begin

Before you start this tutorial, make sure that you have the following resources in place:

* An [IBM Cloud account](https://cloud.ibm.com/registration). Depending on your IBM Cloud account type, access to certain resources might be limited. Depending on your account plan limits, certain capabilities that are required by some of the deployment strategies might not be available. For more information about IBM Cloud accounts, see [Setting up your IBM Cloud account](https://cloud.ibm.com/docs/account?topic=account-account-getting-started) and [Upgrading your account](https://cloud.ibm.com/docs/account?topic=account-upgrading-account).

* A [Kubernetes cluster](https://cloud.ibm.com/docs/containers?topic=containers-getting-started) and an API key. You can create these resources by using either the UI or the CLI. The cluster might take some time to provision. As the cluster is created, it progresses through the Deploying, Pending, and Ready stages. For more information about Kubernetes clusters, see [Kubernetes clusters](https://cloud.ibm.com/docs/containers?topic=containers-clusters).

* The toolchain needs a [Satellite cluster group](https://cloud.ibm.com/docs/satellite?topic=satellite-setup-clusters-satconfig) with required cluster created upfront.

* This toolchain supports a Satellite Cluster Group that contains only one type of cluster (either IBM Kubernetes Cluster or RedHat OpenShift).

* An instance of the [Continuous Delivery](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-getting-started) service.

* **Optional**. Secrets that are stored in a secrets management vault and managed centrally from a single location. For more information about choosing from the various secrets management and data protection offerings, see [Managing IBM Cloud secrets](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manage-secrets-ibm-cloud). If you don't already have an instance of the secrets management vault provider of your choice, create one.

* **Optional**. A namespace that is created by using the container registry command line. To create a namespace, type the following command from the command line:

   ```text
   ibmcloud cr namespace-add <my namespace>
   ```
   
   Alternatively, you can create a namespace on the [Container Registry](https://cloud.ibm.com/registry/namespaces) page. For more information about creating a namespace in this location, see [IBM Cloud Container Registry](https://cloud.ibm.com/docs/Registry?topic=Registry-getting-started#getting-started) service.
   

### Related content

* [Getting started with Continuous Delivery](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-getting-started)
* [Getting started with clusters](https://cloud.ibm.com/docs/containers?topic=containers-getting-started)
* [Getting started with toolchains](https://cloud.ibm.com/devops/getting-started)


## Create the toolchain

In this step, you create a **Develop and deploy an application using IBM Cloud Satellite** toolchain. The target Kubernetes cluster is configured during the toolchain setup by using your IBM Cloud API key and your Kubernetes cluster name. You can change these settings later by updating the Delivery Pipeline configuration. Any code that is merged into the target Git repo branch is automatically built, validated, and deployed into the Kubernetes clusters group.

To create a **Develop and deploy an application using IBM Cloud Satellite** toolchain, click

[![Create toolchain](https://raw.githubusercontent.com/open-toolchain/sdk/master/images/deployment_strategies/kub/setup/create_toolchain_button.png)](https://cloud.ibm.com/devops/setup/deploy?repository=https://github.ibm.com/open-toolchain/secure-app-toolchain&env_id=ibm:yp:us-south)

**Tip**: Alternatively, from the IBM Cloud console, click the menu icon ![hamburger icon](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/icon_hamburger.svg), and select **DevOps**. On the **Toolchains** page, click **Create a Toolchain**. On the **Create a Toolchain** page, click **Develop a Kubernetes app**.


### Configure the toolchain name and region

Review the default information for the toolchain settings. The toolchain's name identifies it in IBM Cloud. Make sure that the toolchain's name is unique within your toolchains for the same region and resource group in IBM CLoud.

**Tip**: The toolchain region can differ from the cluster and registry region.

![Kubernetes secure app toolchain name and region](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/welcome.png)

### Select the deployment strategy

The toolchain creates a Continuous Deployment Pipeline to deploy the application Docker image on the IBM Cloud Kubernetes Service. Select `Multiple clusters via Satellite Config` to deploy your app using Satellite config.

1. Click the deployment strategy that you want to use for your toolchain.

   ![Kubernetes secure app deployment strategies](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/select-dep-strategy.png)

 
1. Click **Continue**.


### Configure the application source code repo

In the Application step, that recommended options for the application source code repo are displayed by default. To view all of the available options for the underlying Git integration, click **Advanced Options**. By default, the toolchain uses the default sample that clones the sample app as an IBM-hosted  Git Repos and Issue Tracking repo.

![Kubernetes secure app repository](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/app.png)

You can change the name of the app repo. The region of the repo remains the same as the region of the toolchain.

The toolchain template provides a [sample NodeJS](https://us-south.git.cloud.ibm.com/open-toolchain/hello-compliance-app) app. If you want to link an existing Application repo for the toolchain, select **Bring your own app** and specify the URL for the repo. The toolchain supports linking only to existing  Git Repos and Issue Tracking  repos.

**Tip**: By default, the application repo template is cloned to your  Git Repos and Issue Tracking org. To change the org, enable **Advanced options** and specify the repo owner.


### Configure the inventory repo

The inventory repo records the details of the artifacts that are built by the continuous integration toolchains. You can either create a new inventory repo that is a clone of the [inventory repo template](https://us-south.git.cloud.ibm.com/open-toolchain/compliance-inventory) or use an existing inventory repo that you share between toolchains.

![Kubernetes secure app inventory repo](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/inventory.png)

**Tip**: By default, the inventory repo template is cloned to your Git Repos and Issue Tracking org. To change the org, select **Advanced options** and specify the repo owner.

### Securely store secrets

Several tools within this toolchain require secrets, such as an IBM Cloud API key. You must securely store all secrets in a secrets vault and reference them as required by the toolchain.

Using IBM Cloud, you can choose from various secrets management and data protection offerings that help you to protect your sensitive data and centralize your secret. In the Secrets step, you can specify which secret vault integrations to add or remove from your toolchain. For more information about adding and removing vault integrations, including prerequisites and by using hints, see [Managing IBM Cloud secrets](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-manage-secrets-ibm-cloud). 

**Tip**: By using hints within a template, a toolchain is automatically populated with pre-configured secrets; you don't need to manually select secrets from vault integrations that are attached to the toolchain.

This tutorial uses the [IBM Secrets Manager](https://cloud.ibm.com/docs/secrets-manager?topic=secrets-manager-getting-started) as the secrets vault.

![Kubernetes secure app secrets options](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/secrets.png)

IBM Secrets Manager securely stores and applies secrets such as API keys, Image Signature, or HashiCorp credentials that are part of your toolchain.

![Kubernetes secure app secrets manager](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/secrets-manager.png)

For more information about managing your secrets in IBM Key Protect or HashiCorp, see [IBM Key Protect](https://cloud.ibm.com/docs/devsecops?topic=devsecops-cd-devsecops-tekton-ci-compliance#cd-devsecops-key-protect-ci) or [HashiCorp](https://cloud.ibm.com/docs/devsecops?topic=devsecops-cd-devsecops-tekton-ci-compliance#cd-devsecops-vault-ci).

## Configure the deployment target

Configure the target Kubernetes cluster group to deploy the app to. After the app passes the build, test, and scan phase, the pipeline deploys the built app image to the target Kubernetes cluster. This deployment is now ready for acceptance testing or integration testing.

If the API key has the required access, the following fields automatically load by using the API key that is either created, retrieved from a vault, or manually specified. If the API key is valid, values for the Container registry region and namespace Cluster region, name, namespace, and Resource group are automatically populated. You can update any of these fields to match your configuration.

* **App name:** The name of the app. The default app name is `hello-containers`.

* **IBM Cloud API Key:** The API key that is used to interact with the `ibmcloud` CLI tool in several tasks. Use one of the following methods to specify the API key that you want to use:

   * Click the key icon to import an existing API key from a secret vault of your choice.
   * Copy and paste an existing API key.
   * Click **New** to create an API key.
   * Generate a new `api-key` if you don’t have an existing API key.

   **Tip**: You can immediately save the generated API key to an existing secrets vault of your choice.

* **Satellite Cluster group name:** Mention the cluster group name you would have created where you want to deploy the application.

* **Satellite cluster group namespace:** : In case the cluster namespace doesn't exist in the clusters within the cluster group, it is created by the toolchain.

![Kubernetes secure app deployment target details for Rolling](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/deployment-target.png)

## Add optional tool integrations

You can add the Eclipse Orion Web IDE and DevOps Insights tool integrations to your toolchain without any additional configuration. 

### Eclipse Orion Web IDE

The [Eclipse Orion Web IDE](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-web_ide) is a browser-based development environment where you can develop for the web in JavaScript, HTML, and CSS with the help of content assist, code completion, and error checking. No additional configuration is required to use this tool.

### DevOps Insights

[IBM Cloud® DevOps Insights](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-di_working) is included in the created toolchain. You do not need to provide any configuration steps for DevOps Insights. The continuous integration pipeline automatically uses the DevOps Insights instance that is included in the toolchain. DevOps Insights aggregates code, test, build, and deployment data to provide visibility into the velocity and quality of all of your teams and releases.

![Kubernetes secure app Optional tools](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/optional_tools.png)

## Complete the toolchain setup

On the Summary page, click **Create**. Several steps run automatically to set up your toolchain.

**Tip**: You can configure the individual toolchain integrations after the pipeline is created.

![Kubernetes secure app toolchain Summary](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/Summary.png)


## Explore your new toolchain

After you create your toolchain, it shows each of the tool integrations that are part of the toolchain in a diagram. The diagram in the following image is an example. The diagram that you view for your toolchains might show different tool integrations or different data for those integrations.

### Explore the pipelines

You can explore the pipelines to understand the toolchain flow and the different operations that run within each pipeline. The toolchain that you just created contains three pipelines:

* **Pull request pipeline:** Runs when a developer merges changes from their development branch to the master branch, or to any other branch in the repo. The pull request pipeline runs the Unit Test and Static Scans on the Application Source Code.
* **Continuous integration pipeline:** Runs when you merge a change into the master branch of the Application Source Code repo. The continuous integration pipeline runs the Unit Test, Code Coverage, and Static Scans on the Application Source Code, CIS check, and Bill Of Materials (BOM) check. The continuous delivery pipeline also generates the binary build artifacts and uploads them to the IBM Cloud® Kubernetes Service, as configured in the toolchain. And the continuous integration pipeline generates the metadata of the build artifacts and stores it in the Inventory repo. 
* **Continuous deployment pipeline:** Deploys build artifacts to the deployment environment. The pipeline verifies the successful deployment of the app by running the health check. You must manually trigger this pipeline after the continuous integration pipeline successfully completes. Depending on the deployment strategy that you selected, more triggers are added to the continuous delivery pipeline.


### Run the pull request and continuous integration pipelines

To start the pull request pipeline, create a merge request in your app repo:

1. On the toolchain page, click the app repo tile. By default, the app repo is named `compliance-app-<timestamp>`.
1. From the master repo, create a branch.
1. Update some code in the sample node app or readme file and save these changes.
1. Submit the merge request.
1. On the toolchain page, click the `pr-pipeline` tile to start the pull request pipeline. The corresponding merge request in your app repo remains in the pending state until all of the stages of the pull request pipeline successfully complete.
1. After the pull request pipeline run succeeds, you can select it to explore the completed steps.

![Pull request pipeline success](images/ds_kub_explore_pr_pipeline_success.png)

To start the continuous integration pipeline, merge the continuous integration merge request in your app repo:

1. Go to the merge request.
1. Merge the request so that your changes are copied to the master branch of your app repo. The continuous integration pipeline is automatically triggered.
1. On the continuous integration toolchain page, click the `ci-pipeline` tile to start the continuous integration pipeline.
1. After the continuous integration pipeline run succeeds, you can click the pipeline run to explore the completed steps.

![Continuous integration pipeline success](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/ci_pipeline_success.png)

#### Shift left practice

In the secure app development world, shift left is a practice that prevents and finds issues such as defects and security vulnerabilities and runs compliance checks early in the software delivery process. Shift left includes the following practices:

* Run checks that can be run on the code or the repo itself and do not need the built image, as early as possible. These checks prevent noncompliant code from being merged into the master branch of the repo. Because evidence is not collected from the pull request pipeline, its goal is to shift compliance checks as far left as possible.
* All checks are run in every pipeline run. If a previous check fails, the pipeline progresses to the next check. To evaluate if you have any failures in your run, check the final step of your pipeline that has a pipeline evaluator.

Results from unit tests and vulnerability scans are published to the DevOps Insights instance within the toolchain. To review these results, click the DevOps Insights tile within the toolchain and go to the Quality Dashboard page.

**Tip**: To evaluate if you have any failures in your pipeline run, check the final step of your pipeline, which has a pipeline evaluator.

### Explore the continuous delivery pipeline

The pull request and continuous integration pipelines are common across all of the deployment strategies. The continuous delivery pipeline design and implementation changes are based on the deployment strategy that you previously selected in this tutorial.

This tutorial demonstrates how the rolling deployment strategy works by using the sample app.

#### Explore the Rolling deployment

The rolling deployment strategy that is used in this tutorial demonstrates how you can use a deployment strategy with the Continuous Delivery Service to run your production workload on Kubernetes. The continuous delivery pipeline provides two triggers for the rolling deployment. You can start a continuous delivery pipeline in either of the following ways:

* Trigger the continuous delivery pipeline manually.
* Automatically trigger the continuous delivery pipeline after each `Merge` action in the Inventory repo. After the merge, you must manually trigger the continuous deliver pipeline run.

**Tip**: A Git repo and issues tracking trigger is set up to trigger an automatic continuous delivery pipeline, but it is disabled by default. You can enable this trigger after the first time that you promote a change.

![Continuous delivery pipeline triggers for rolling deployment](https://github.com/open-toolchain/sdk/blob/master/images/Satellite/cd_pipeline_triggers_rolling.png)

**Tip**: Because the rolling deployment strategy incrementally updates all of the production instances with the new software version, it doesn't incur any downtime. However, the rollback deployment strategy requires that you redeploy the previous release, which might take some time to complete.

After the continuous delivery pipeline run succeeds, you can locate the app URL within the `perform deployment` step of the continuous delivery pipeline.

![App URL for rolling deployment](images/ds_kub_explore_rolling_app_url.png)


## Next steps


If you want to remove the sample app that is running on Kubernetes, you must clean the Kubernetes cluster: 

1. Go to the [Kubernetes Cluster](https://cloud.ibm.com/kubernetes/clusters) home page.

1. Select the cluster where the sample app is running.

1. Click **Kubernetes dashboard**.

1. From the location where the sample app is running, select **namespace**.

   ![Kubernetes namespace](images/ds_kub_misc_namespace.png)

1. Delete the related deployments, services, and ingresses that are listed within the selected namespace.


## Looking for help?

Get help from the IBM Cloud® Continuous Delivery development teams by joining us on [Slack](https://ic-devops-slack-invite.us-south.devops.cloud.ibm.com/).

For more support options, see [Getting help and support for Continuous Delivery](https://cloud.ibm.com/docs/ContinuousDelivery?topic=ContinuousDelivery-gettinghelp).
