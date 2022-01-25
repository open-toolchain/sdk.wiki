The "Create a toolchain page" (also called the toolchain creation page) is hosted at 
`https://cloud.ibm.com/devops/setup/deploy`.

The page allows users to provide certain parameters that drive toolchain creation. The parameters are documented here. 

**Notice:** Toolchains are created in resource groups. The option to create toolchains in Cloud Foundry Orgs and Spaces has been removed. The `orgGuid` and `spaceGuid` parameters are no longer accepted. For more information, see the announcement dated 13 Dec 2021 on https://cloud.ibm.com/status/announcement?query=continuous+delivery, entitled "End of support for Cloud Foundry Org-based Continuous Delivery Toolchains".

### Use of GET or POST

Parameters can be provided to the toolchain creation page in the query (`?repository=…`) or in the POST body as `application/x-www-form-urlencoded` data.

#### Rendering the Toolchain Setup page using POST

This following curl command returns the same Toolchain Setup page you will see if you navigate directly to [/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain](https://cloud.ibm.com/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain).

```
curl -X POST -H "Authorization: Bearer $IAM_TOKEN" \
-d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Fsimple-toolchain \
https://cloud.ibm.com/devops/setup/deploy
```

The steps explaining how to determine the IAM token are explained [below](https://github.com/open-toolchain/sdk/wiki/Toolchain-Creation-page-parameters#below-are-the-detailed-steps-for-using-the-above-command)

#### Headless Toolchain Creation/Update using POST

A toolchain can also be created directly through a POST request without going to the toolchain creation page with the parameters autocreate, repository, resourceGroupId, and env_id. In addition, an existing toolchain can be updated by passing the parameter toolchainId along with these parameters. By update, means adding services to an existing toolchain.

**Tip:** To list your available resource groups and their ids from the command line, login to IBM Cloud using `ibmcloud login`, then run `ibmcloud resource groups`. To list your resource groups and ids from the browser, login to https://cloud.ibm.com, click **Manage** in the menu bar, then click **Account**, then click **Resource groups** in the sidebar.

The following curl command uses an IAM token to create a toolchain in US South (Dallas) and in the resource group with id "0123456789abcdef0123456789abcdef", and redirects to the created toolchain page (as if the user clicked **Create** on the toolchain creation page). The `apiKey` param will be used by the delivery pipeline to deploy an app, if the toolchain template contains a pipeline integration. It can also redirect to the URI mentioned in the redirect_uri query parameter.

```
curl -X POST -H "Authorization: Bearer $IAM_TOKEN" \
-H "Accept: application/json" \
-d 'repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Ftest-headless-toolchain' \
-d '&autocreate=true' \
-d '&resourceGroupId=0123456789abcdef0123456789abcdef' \
-d '&apiKey=0123456789aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQ' \
-d '&env_id=ibm:yp:us-south' \
https://cloud.ibm.com/devops/setup/deploy?env_id=ibm:yp:us-south
```

The following curl command uses an IAM token to add the services listed in the template repository to an existing toolchain with guid "123". 

```
curl -X POST -H "Authorization: Bearer $IAM_TOKEN" \
-d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Fheadless-toolchain\
&autocreate=true\
&resourceGroupId=0123456789abcdef0123456789abcdef\
&apiKey=0123456789aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQ\
&env_id=ibm:yp:us-south\
&toolchainId=01234567-89ab-cdef-0123-456789abcdef \
https://cloud.ibm.com/devops/setup/deploy?env_id=ibm:yp:us-south
```

#### Below are the detailed steps for using the above command:

1) Install the [IBM Cloud CLI](https://cloud.ibm.com/docs/cli?topic=cloud-cli-getting-started). The IBM Cloud CLI provides the command line interface to manage applications, containers, infrastructure, services, and other resources in IBM Cloud.

2) From a terminal or command shell, use `ibmcloud login` to login to the IBM Cloud
     
     Example: `ibmcloud login -a cloud.ibm.com --sso`

3) Retrieve your IAM bearer token

     Example: `export IAM_TOKEN=$(ibmcloud iam oauth-tokens | awk '$0 ~ "^IAM token" {print $4}')`

The following curl command will create the toolchain using an IAM bearer token:
      
```
curl -v -X POST -H "Authorization: Bearer $IAM_TOKEN" \
-H "Accept: application/json" \
-d "repository=$TEMPLATE_REPO" \
-d "&autocreate=true" \
-d "&env_id=$ENV_ID" \
-d "&apiKey=$API_KEY" \
-d "&resourceGroupId=$RG_ID" \
-k https://cloud.ibm.com/devops/setup/deploy?env_id=$ENV_ID
```

Example of creating toolchain inside a resource group from a template which has pipeline integration containing the cf deploy job:

```
curl -v -X POST -H "Authorization: Bearer $IAM_TOKEN" \
-H "Accept: application/json" \
-d "repository=https://github.com/open-toolchain/test-headless-toolchain" \
-d "&autocreate=true" \
-d "&env_id=ibm:yp:us-south" \
-d "&apiKey=0123456789aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQ" \
-d "&resourceGroupId=0123456789abcdef0123456789abcdef" \
-k https://cloud.ibm.com/devops/setup/deploy?env_id=ibm:yp:us-south
```

#### Get toolchain json using GET

```
curl -v -X GET -H "Authorization: Bearer $IAM_TOKEN" -H "Accept: application/json" \
-k https://cloud.ibm.com/devops/toolchains/$TOOLCHAIN_GUID?env_id=$ENV_ID
```

Example:

```
curl -v -X GET -H "Authorization: Bearer $IAM_TOKEN" -H "Accept: application/json" \
-k https://cloud.ibm.com/devops/toolchains/01234567-89ab-cdef-0123-456789abcdef?env_id=ibm:yp:us-south
```

#### Note

For the headless API to work, the organization, space, region and apikey should be {{mustache}} expressions for a [pipeline section](https://github.com/open-toolchain/test-headless-toolchain/blob/master/.bluemix/toolchain.yml#L46) within a toolchain template. These expressions will be resolved during the toolchain creation. More details related to template file format can be found [here](https://github.com/open-toolchain/sdk/wiki/Template-File-Format).

Here is an example of [template repo](https://github.com/open-toolchain/test-headless-toolchain), which supports the headless creation. There is no need to define the form (UI) in [deploy.json](https://github.com/open-toolchain/test-headless-toolchain/blob/master/.bluemix/deploy.json) as for the headless case, there is no UI, we just need to validate the pipeline params against the schema defined in `deploy.json`

## Parameters

Template, application, Headless Creation and page display details are set using a variety of parameters.  You can also create custom parameters.

### Setting the template

A few parameters provide the [Toolchain Template](Toolchain-Templates) that the page uses to render itself. If none of these parameters are provided, the page will not load (you will be redirected to a "welcome" page instead).
* `repository`: URL of the Git repository containing the template. (For example: https://github.com/open-toolchain/simple-toolchain)
* `repository_token`: If you are using a private GitHub or GitLab repository to host your template repo you will need to provide a personal access token ([GitHub](https://github.com/settings/tokens)) ([GitLab](https://docs.gitlab.com/ce/user/profile/personal_access_tokens.html)) as the **repository_token** parameter to the URL (For example: https://cloud.ibm.com/devops/setup/deploy/?env_id=ibm:yp:us-south&repository=https://github.mycompany.com/templates/toolchain-repo&repository_token=2DorBITGI-sofofs) 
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

The following parameters provide the API `https://cloud.ibm.com/devops/setup/deploy` information to create or update a toolchain from the command line, without going to the Toolchain Creation page in a browser.
The request must be a `POST`, and the parameter `autocreate` must be `true` for headless creation or update to work, otherwise it will just load the Toolchain Creation page. You must specify `resourceGroupId`, `apiKey` and `env_id` for the headless toolchain creation or update. The parameter `toolchainId` is required in order to update an existing toolchain; otherwise, a new toolchain will be created.

* `repository`: The URL of the Git repository containing the template of the toolchain. When updating an existing toolchain, the template specifies the services which will be added to the toolchain. The `repository` parameter is mutually exclusive with the `zip_url` parameter.
    Example: `https://github.com/open-toolchain/simple-toolchain`
* `branch`: The Git branch name that the template will be read from. Optional. Defaults to `master`.
* `zip_url`: The URL of a compressed file containing the template. The `zip_url` parameter is mutually exclusive with the `repository` parameter.
* `env_id`: The region in which the toolchain will be created or updated. The value is expressed as `ibm:yp:<region>` where `<region>` is the id of any multi-zone region that supports toolchains, e.g.: `us-south`, `us-east`, `ca-tor`, `br-sao`, `eu-gb`, `eu-de`, `au-syd`, `jp-tok`, `jp-osa`.
* `apiKey`: An IAM API Key is required if the template includes pipeline integrations with deploy tasks, and enables the tasks to login to Cloud Foundry and Kubernetes environments.
* `resourceGroupId`: The GUID of resource group where toolchain will be created.
* `autocreate`: `true`. If this param is not provided, then the request to update or create a toolchain will be ignored.
* `toolchainId`: The GUID of an existing toolchain to update based upon the template. If omitted, a new toolchain will be created.
* `redirect_uri`: The URL where the page should be redirected upon successful creation of a toolchain. A `toolchain_url` query parameter will be added to the `redirect_uri` parameter to allow further introspection of the toolchain. If not provided, it will redirect to the toolchain page.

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
