The "Create a toolchain page" (also called the toolchain creation page) is hosted at `https://console.bluemix.net/devops/setup/deploy`.

The page allows users to provide certain parameters that drive toolchain creation. The parameters are documented here. 

### Use of GET or POST
Parameters can be provided to the toolchain creation page in the query (`?repository=…`) or in the POST body as `application/x-www-form-urlencoded` data.

#### Rendering the Toolchain Setup page using POST
This following curl command returns the same Toolchain Setup page you will see if you navigate directly to [/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain](https://console.bluemix.net/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain).

    curl -X POST -H "Authorization: Bearer <IAM_TOKEN>" \
      -d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Fsimple-toolchain \
      https://console.bluemix.net/devops/setup/deploy

The steps explaining how to find out the IAM token are explained [below](https://github.com/open-toolchain/sdk/wiki/Toolchain-Creation-page-parameters#below-are-the-detailed-steps-for-using-the-above-command)

#### Headless Toolchain Creation/Update using POST
A toolchain can also be created directly through a POST request without going to toolchain creation page with the parameters autocreate, repository, orgGuid, spaceGuid and env_Id. In addition, an existing toolchain can be updated by passing the parameter toolchainId along with these parameters. By update, means adding services to an existing toolchain.

The following curl command uses IAM token to create a toolchain in US South (Dallas) the organization "abc" and redirects to the created toolchain page (as if the user clicked **Create** on the toolchain creation page). `apiKey` param will be used by pipeline to deploy an app, if the toolchain template contains pipeline integration. It can also redirect to the URI mentioned in the redirect_uri query parameter.

    curl -X POST -H "Authorization: Bearer <IAM_TOKEN>" \
      -d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Ftest-headless-
      toolchain&autocreate=true&orgGuid=abc&spaceGuid=abc&apiKey=5ggffg&env_Id=abc \
      https://console.bluemix.net/devops/setup/deploy?env_id=ibm:yp:us-south

The following curl command uses IAM token to add the services listed in the template repository to an existing toolchain with guid "123". 

    curl -X POST -H "Authorization: Bearer <IAM_TOKEN>" \
      -d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Fheadless-
      toolchain&autocreate=true&orgGuid=abc&spaceGuid=abc&env_Id=abc&toolchainId=123 \
      https://console.bluemix.net/devops/setup/deploy?env_id=ibm:yp:us-south

#### Below are the detailed steps for using the above command:

1) Install the [IBM Cloud CLI](https://console.bluemix.net/docs/cli/reference/bluemix_cli/get_started.html). IBM Cloud CLI provides the command line interface to manage applications, containers, infrastructures, services, and other resources in IBM Cloud.

2) On the terminal, Use this command to login to the IBM Cloud
     
     ibmcloud login [-a API_ENDPOINT]
     
     Example: ibmcloud login -a api.stage1.ng.bluemix.net

3) Login in to IBM Cloud with a user name of user_name. You need to provide your IBM Cloud password when it prompts. Select an account, in which you want to login 

4) Target the cf api to get the org and space info

      ibmcloud target --cf-api https://api.stage1.ng.bluemix.net
      
      ibmcloud target -o <ORG_NAME> -s <SPACE_NAME>

 Following curl command will create the toolchain using bearer token. `ibmcloud iam oauth-tokens` command gives us the 
 IAM_TOKEN
      
      curl -v -X POST -H "Authorization: Bearer <IAM_TOKEN>" -d "repository=<TEMPLATE_REPO>&env_id=
      <REGION_ID>&autocreate=true&orgGuid=<ORG_GUID>&spaceGuid=<SPACE_GUID>&apiKey=<API_KEY>" -k 
      <IBM_Cloud_URL>/devops/setup/deploy?env_id=<REGION_ID>

Example of creating toolchain inside an **org** from a template which has pipeline integration containing the cf deploy job:

      curl -v -X POST -H "Authorization: Bearer <IAM_TOKEN>" -d "repository=https://github.com/open- 
      toolchain/test-headless-toolchain&env_id=ibm:yp:us-south&autocreate=true&orgGuid=$(ibmcloud cf org $(ibmcloud target 
      |grep org | sed 's/Org\:[ ]*//g') --guid)&spaceGuid=$(ibmcloud cf space $(ibmcloud target |grep Space | sed 's/Space\: 
      [ ]*//g') --guid)&apiKey=<API_KEY>" -k https://console.bluemix.net/devops/setup/deploy?env_id=ibm:yp:us-south

Example of creating toolchain inside the **resource group** from a template which has pipeline integration containing the cf deploy job:

curl -v -X POST -H "Authorization: Bearer <IAM_TOKEN>" -d "repository=https://github.com/open-toolchain/test-headless-toolchain&env_id=ibm:yp:us-south&autocreate=true&orgGuid=$(ibmcloud cf org $(ibmcloud target |grep org | sed 's/Org\:[ ]*//g') --guid)&spaceGuid=$(ibmcloud cf space $(ibmcloud target |grep Space | sed 's/Space\:[ ]*//g') --guid)&apiKey=<API_KEY>&resourceGroupId=ABCD" -k https://console.bluemix.net/devops/setup/deploy?env_id=ibm:yp:us-south

#### Get toolchain json using GET

curl -v -X GET -H "Authorization: Bearer IAM_TOKEN" -H "Accept: application/json" -k https://console.bluemix.net/devops/toolchains/{toolchain_guid}?env_id={env_id}

Example:

curl -v -X GET -H "Authorization: Bearer <IAM_TOKEN>" -H "Accept: application/json" -k https://console.bluemix.net/devops/toolchains/91319b9c-2efa-4500-b40e-321678f1b06b?env_id=ibm:yp:us-south

#### Note
For the headless API to work, the organization, space, region and apikey should be {{mustache}} expressions for a [pipeline section](https://github.com/open-toolchain/test-headless-toolchain/blob/master/.bluemix/toolchain.yml#L46) within a toolchain template. These expressions will be resolved during the toolchain creation. More details related to template file format can be found [here](https://github.com/open-toolchain/sdk/wiki/Template-File-Format).

Here is an example of [template repo](https://github.com/open-toolchain/test-headless-toolchain), which supports the headless creation. There is no need to define the form (UI) in [deploy.json](https://github.com/open-toolchain/test-headless-toolchain/blob/master/.bluemix/deploy.json) as for the headless case, there is no UI, we just need to validate the pipeline params against the schema defined in `deploy.json`


## Parameters
Template, application, Headless Creation and page display details are set using a variety of parameters.  You can also create custom parameters.

### Setting the template
A few parameters provide the [Toolchain Template](Toolchain-Templates) that the page uses to render itself. If none of these parameters are provided, the page will not load (you will be redirected to a "welcome" page instead).
* `repository`: URL of the Git repository containing the template. (For example: https://github.com/open-toolchain/simple-toolchain)
* `repository_token`: If you are using a private GitHub or GitLab repository to host your template repo you will need to provide a personal access token ([GitHub](https://github.com/settings/tokens)) ([GitLab](https://docs.gitlab.com/ce/user/profile/personal_access_tokens.html)) as the **repository_token** parameter to the URL (For example: https://console.bluemix.net/devops/setup/deploy/?env_id=ibm:yp:us-south&repository=https://github.mycompany.com/templates/toolchain-repo&repository_token=2DorBITGI-sofofs) 
* `branch`: The Git branch name that the template will be read from. Optional. Defaults to `master`.
* `zip_url`: URL of a compressed file containing the template. The `zip_url` parameter is mutually exclusive with the `repository` parameter.
* `redirect_uri`: URL where the page should be redirected upon successful creation of a toolchain. A `toolchain_url` query parameter will be added to the `redirect_uri` parameter to allow further introspection of the toolchain.

### Setting the application information
The following parameters allow the toolchain to be associated with a Cloud Foundry app immediately upon creation. They are mainly used to implement the workflow of the IBM Cloud app dashboard overview page "Enable Continuous Delivery" button.

At present, setting these parameters will cause the `repository` and `zip_url` parameterss to be ignored; instead, the template will be fetched from [add-toolchain]. (Note that this is kind of surprising, so it might change in the future.)

* `application_guid`: The GUID of the Cloud Foundry application that the created toolchain will be associated with.
* `region_id`: The IBM Cloud region ID that the CF app is running in. Examples: `ibm:yp:us-south`, `ibm:yp:eu-gb`.
* `zip_location`:  The URL of a compressed (.zip) file containing the boilerplate code for the app. Some templates use this URL to configure tools. For example, [add-toolchain] uses the boilerplate URL to configure the GitHub service such that created repos are initialized with the contents of the boilerplate compressed (.zip) file.

### Headless Toolchain Creation and Update
The following params provide the API `https://console.bluemix.net/devops/setup/deploy`, information to create or update a toolchain, without going to Toolchain Creation page.
The request should be POST and the param `autocreate` should be `true` for this flow otherwise it will just load the Toolchain Creation page. `toolchainId` is required to update the existing toolchain. You must specify OrgGuid, apiKey and envId for the headless creation and update.

* `repository`: The URL of the Git repository containing the template. In the update case, it contains the services which will be added to an existing toolchain.
    Example: https://github.com/open-toolchain/simple-toolchain
* `branch`: The Git branch name that the template will be read from. Optional. Defaults to `master`.
* `zip_url`: The URL of a compressed file containing the template. The `zip_url` parameter is mutually exclusive with the `repository` parameter.
* `apiKey`: IAM API Key is required if pipeline integration in toolchain template has deploy job. API Key is required to login to cf and kube environments.
* `resourceGroupId`: The GUID of resource group where toolchain will be created. Pass this parameter, if you want to create the toolchain inside the resource group instead of an org.
* `organization`: The GUID of an org where toolchain will be created. This org guid is also used as an org in pipeline integration to deploy an app.
* `space`: The GUID of a space where pipeline associated to toolchain deploys an app.
* `autocreate`: true. If this param is not provided, then the creation will be ignored and it will just load the toolchain creation page.
* `toolchainId`: In update case, the GUID of an existing toolchain
* `redirect_uri`: The URL where the page should be redirected upon successful creation of a toolchain. A `toolchain_url` query parameter will be added to the `redirect_uri` parameter to allow further introspection of the toolchain. If not provided, it will redirect to created toolchain page.

### Page display options
You can control page display options by using the following query settings:
* `auth`: Loading the page with `auth=false` in the query allows it to render for users who have not logged in. (Note that this is currently an implementation detail, not part of the API, and it is subject to change.)
* `nocreate`: Loading the page with `nocreate` in the query will disable the **Create** button. Instead of creating the toolchain, the page will log the POST body to the browser's JavaScript console. this parameter is useful for debugging.

### Other parameters
Any parameters not documented earlier in this document can be provided via URL query parameters and referenced as the target of a `{{mustache}}` expression within a toolchain template.

For example, loading the page using the URL `/devops/setup/deploy?repository=/devops/setup/deploy?repository=https://github.com/me/myrepo&fizz=buzz` (query parameter `fizz`) will allow the toolchain template hosted at https://github.com/me/myrepo to contain mustache templates `{{fizz}}`, which evaluate to the value `"buzz"` at creation time.

Query parameters are parsed into typed values, for example a URL parameter `&foo=true` will be injected into the template as a Boolean value `true`, not the string `"true"`.

Similarly,
URL parameter `&foo=false` evaluates to the Boolean value `false`, not the string `"false"`

URL parameter `&foo=null` evaluates to `null`, not the string `"null"`

[add-toolchain]: https://github.com/open-toolchain/add-toolchain