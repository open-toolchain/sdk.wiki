This validator provides template authors with the ability to structure templates that allow users to select numerous IBM services and artefacts for their toolchains. Validator-v1 is used extensively in IBMs curated templates and these provide good reference material to authors looking for guidance. Validator-v1 employs a hierarchical structure of property types (`v-type`) which is being extended regularly as more complex templates emerge.

## Using the validator
To use validator-v1 the following must be added to the `form` section in your schema file. An example schema file can be found [here](https://github.com/open-toolchain/secure-kube-toolchain/blob/master/.bluemix/deploy.json).
```
    "form": [{
            "type": "validator",
            "url": "/devops/validator/validator-v1.html"
        }
```