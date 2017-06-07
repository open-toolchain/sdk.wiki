The **toolchain creation page** (also called setup page) is hosted at `https://console.bluemix.net/devops/setup/deploy`.

The page allows callers to provide certain parameters that drive toolchain creation. The parameters are documented here. Please note that **none of these are settled API**.

### GET vs POST
Parameters can be provided to the page in the query (`?repository=…`) or in the POST body as `application/x-www-form-urlencoded` data.

#### POST example
This curl command will return the same page you'll see if you navigate directly to [/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain&branch=dedicated](https://console.bluemix.net/devops/setup/deploy?repository=https://github.com/open-toolchain/simple-toolchain&branch=dedicated).

    curl -X POST -H "Cookie: ___" \
      -d repository=https%3A%2F%2Fgithub.com%2Fopen-toolchain%2Fsimple-toolchain&branch=dedicated \
      https://console.bluemix.net/devops/setup/deploy

## Parameters

### Setting the template
These parameters provide the [Toolchain Template](Toolchain-Templates) that the page uses to render itself. If none of these are provided, the page will not load (you will be redirected to a "welcome" page instead).
* `repository`: URL of the Git repository containing the template.
    Example: https://github.com/open-toolchain/simple-toolchain
  * `branch`: The Git branch name that the template will be read from. Optional. Defaults to `master`.
* `zip_url`: URL of a zip file containing the template. The `zip_url` is mutually exclusive with `repository`.
* `redirect_uri`: URL where the page should be redirected upon successful creation of a toolchain. A `toolchain_url` query parameter will be added to the `redirect_uri` to allow further introspection of the toolchain.

### Setting the application info
The following params allow the toolchain to be associated with a CloudFoundry app immediately upon creation. They are mainly used to implement the workflow of Bluemix Console's "Enable Continuous Delivery" button.

At present, setting these params will cause the `repository` and `zip_url` params to be ignored: instead the template will be fetched from [add-toolchain]. (This is kind of surprising, so it may change in the future.)

* `application_guid`: GUID of the CloudFoundry application that the created toolchain will be associated with.
* `region_id`: The region id that the CF app is running in. (for example `ibm:yp:us-south`, `ibm:yp:eu-gb`, etc.)
* `zip_location`: Provides the URL of a zip containing the boilerplate code for the app. Some templates use this URL to configure tools. For example [add-toolchain] uses the boilerplate URL to configure the github service such that created repos are initialized with the contents of the boilerplate zip.

### Miscellaneous
* `auth`: Loading the page with `auth=false` in the query allows it to render for users who have not logged in. (This is currently an implementation detail, not API, and subject to change.)
* `nocreate`: Loading the page with `nocreate` in the query will disable the **Create** button. Instead of creating the toolchain, the page will log the POST body to the browser's JavaScript console. Useful for debugging.

### Other parameters
Any parameters not documented above may be provided and referenced as the target of a `{{mustache}}` expression within a toolchain template.

For example loading the page using the URL `/devops/setup/deploy?repository=/devops/setup/deploy?repository=https://github.com/me/myrepo&fizz=buzz` will allow the toolchain template hosted at https://github.com/me/myrepo to contain mustache templates `{{fizz}}` which evaluate to `"buzz"` at creation time.

Query parameters are parsed into typed values using a JSON-like algorithm: 
```js
function parse(value) {
	switch (true) {
		case "null" === value:
		case "true" === value:
		case "false" === value:
		case /^-?(0|[1-9]\d*)(\.\d+)?([Ee][+-]?\d+)?$/.test(value):
		case /^("(((?=\\)\\(["\\\/bfnrt]|u[0-9a-fA-F]{4}))|[^"\\\0-\x1F\x7F]+)*")$/.test(value):
			return JSON.parse(value);
	}
	return value;
}
```
Thus a URL parameter `&foo=true` will be injected into the template as a boolean value `true`, not the string `"true"`.

[add-toolchain]: https://github.com/open-toolchain/add-toolchain