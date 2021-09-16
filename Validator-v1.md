This validator provides template authors with the ability to structure templates that allow users to select numerous IBM services and artefacts for their toolchains. Validator-v1 is used extensively in IBMs curated templates and these provide good reference material for authors. Validator-v1 employs a hierarchical structure of property types (`v-type`) which is being extended regularly as more complex templates emerge.

## Phases

There are two validator phases that are triggered by separate api calls originating from template form schema:

1.	**_Populate_**: This phase fetches any drop-down list information that can aid the user in the completion of the form. It can utilise any already entered information to do this, such as api-keys, regions etc.

2.	**_Validate_**: This phase validates the user entered information and returns any errors for display on the form.


## Adding the validator to your schema
To use validator-v1 the following must be added to the `form` section in your schema file. An example schema file using validator-v1 can be found [here](https://github.com/open-toolchain/secure-kube-toolchain/blob/master/.bluemix/deploy.json).
```
    "form": [{
            "type": "validator",
            "url": "/devops/validator/validator-v1.html"
        }
```

A `validator` object should be added to each property (in the properties object) that requires validator support.
```
        "dev-cluster-name": {
            "description": {
                "$ref": "#/messages/deploy.cluster"
            },
            "type": "string",
            "pattern": "\\S",
            "validator": {
                "v-type": "k8s-cluster-name",
                "params": [
                    "dev-resource-group",
                    "dev-region"
                ]
            }
        }
```

## The validator object
| Property | Description |
| :------- | :---------- |
| v-type | The type of the property to be populated/validated. |
| params | List of other properties that must be fulfilled before this property can be evaluated. In the example above `dev-cluster-name` cannot be evaluated until `dev-resource-group` and `dev-region` have been fulfilled. Also the fulfilled `params` are used as inputs to the `dev-cluster-name` population/validation process which results in a filtered `dev-cluster-name` list being presented to end users. |
| validate | Should the validate process be executed for this property. It should be set to `false` if the user is allowed to enter a new value that does not appear in the populated list. If omitted this property defaults to `true`. |

## v-type
The section lists the various v-types and the `params` that each one requires in order to function correctly.

| v-type | Description | Params |
| :- | :- | :- |
| api-key | IBM cloud API key or an API key bound to an IAM Service ID. Used for accessing IBM cloud services. Some `v-types` can optionally accept `api-key` as a `param`. For these types if `api-key` is not specified then the artefacts related to the logged-in users account are retrieved. | None |
| service-id-api-key | Specifically an API key bound to an IAM Service ID. Used for accessing IBM cloud services. | None |
| resource-group | User resource groups. | api-key(optional) |
| k8s-region | Kubernetes region. | api-key(optional) |
| cf-region | Cloud Foundry region. | api-key(optional) |
| cr-region | Container Registry region. | api-key(optional) |
| kp-region | Key Protect region. | api-key(optional) |
| sm-region | Secrets Manager region. | api-key(optional) |
| appconfig-region | AppConfig region. | api-key(optional) |
| vsi-region | Virtual Server Instance region. | api-key(optional) |
| tc-region | Toolchain region. | api-key(optional) |
