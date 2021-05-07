## Basic
The name of the yaml file is tekton.yml and it must be located in a folder called .bluemix: .bluemix tekton.yml

## YAML Format 

The yaml format is a single yaml document containing a tekton pipeline specification. Here is the tekton.yaml to build and deploy nodejs application to IBM Cloud

```
---
private_worker: ${PRIVATE_WORKER}
inputs:
- type: git
  branch: master
  service: ${SAMPLE_REPO}
triggers:
- type: git
  name: Trigger
  service: ${SAMPLE_REPO}
  branch: master
  events: {"push":true,"pull_request":true,"pull_request_closed":false}
  eventListener: listener
- type: manual
  name: Manual Trigger
  eventListener: listener
  concurrency:
    maxConcurrentRuns: 3
- type: timer
  name: Timmer Trigger
  eventListener: listener
  cron: "0 0 * * *"
  timezone: "UTC"
  is_public_worker: true
  concurrency:
    maxConcurrentRuns: 2
- type: generic
  name: Generic Trigger
  eventListener: listener
  private_worker: ${PRIVATE_WORKER}
  secret: 
    value: secret value
    type: tokenMatches
    source: payload
    keyName: taken
properties:
- name: DOCKER_ROOT
  value: .
  type: text
- name: DOCKER_FILE
  value: Dockerfile
  type: text 
- name: SOME_BOOL_PROP
  value: 123456
  type: SECURE
- name: webide
  value: webide
  type: INTEGRATION
- name: repo
  value: ${GIT_REPO}
  type: INTEGRATION
settings: 
  localRunEnabled: true
  slackEnabled: true
  partialCloneEnabled: false
```

The above yaml contains the references to environment variables (enclosed with ${}) which are defined as a part of configuration in the Pipeline service definition of toolchain yml . For the above pipeline yml, the env. variables PRIVATE_WORKER, BRANCH, REPO, CF_APP, CF_SPACE, CF_ORGANIZATION, CF_REGION_ID are defined in the `env` property of pipeline service as shown below:  

```
  sample-build:
    service_id: pipeline
    parameters:
      services:
        - sample-repo
        - sample-private-worker
      name: '{{services.sample-repo.parameters.repo_name}}'
      type: tekton
      ui-pipeline: true
      configuration:
        content:
          $text: tekton.yml
        env:
          SAMPLE_REPO: sample-repo
          CF_APP_NAME: '{{form.pipeline.parameters.prod-app-name}}'
          PROD_SPACE_NAME: '{{form.pipeline.parameters.prod-space}}'
          PROD_ORG_NAME: '{{form.pipeline.parameters.prod-organization}}'
          PROD_REGION_ID: '{{form.pipeline.parameters.prod-region}}'
          API_KEY: '{{form.pipeline.parameters.api-key}}'
          PRIVATE_WORKER: '{{services.sample-private-worker.parameters.name}}'
        execute: manual trigger name
```

Before creating the pipeline, the env. variables are resolved and substituted values will be used in the configuration. Further, these variables are available during job execution and can be referenced in scripts.

In the above snippet, the "SAMPLE_REPO" environment variable references the repository service, which defines where we want to host the repos either Github or GRIT. The tekton pipeline service definition also contains the other parameters required to add tekton pipeline to the toolchain.

To auto execute a manual trigger after pipeline initialization, provide a manual trigger name in the `execute` field

Here is an example template:
https://github.com/open-toolchain/simple-tekton-toolchain

For more information: https://console.bluemix.net/docs/services/ContinuousDelivery/pipeline_deploy_var.html#deliverypipeline_environment

## Syntax

### Private Worker

```
private_worker: <private worker service name> ; define the private worker for this pipeline, optional

```

### Pipeline
```
[inputs:   <sequence of inputs>] 
[triggers:   <sequence of triggers>]
 [properties:   <sequence of properties>]
```
### Input
```
type: 'git' 
[branch: <branch name> | tag: <tag id>]   ; only for git inputs 
[service: <repo>] ; GIT/GRIT repo service. referenced through environment variable.It also can be a url link
```
### Trigger

```
type: 'git' | 'manual' | 'timer' | 'generic' ; 
[private_worker: <private worker service name>] ; define if use private worker for this trigger, optional
[is_public_worker: <true>] ; define if use public worker, only accept true
[name: <trigger name>] ; define the name of the trigger
[eventListener: <event listener>];
[properties: <property>]; same format as below 
**only for 'git' type** 
[branch: <branch name> | tag: <tag id>]   ; **only for 'git' type** 
[service: <repo>] ; **only for 'git' type** , GIT/GRIT repo service. referenced through environment variable. It also can be a url link
[events: 'push' | 'pull_request' | 'pull_request_closed']  ; **only for the 'git' type**, the event further determines whether to trigger on a commit push, a pull request change, or a pull request closed. They can be combined as a space separated list. For example 'push pull_request' will trigger for either a 'push' or 'pull_request'.

**only for 'generic' type** 
[secret] ; defines value, type, source, algorithm, keyName

```

### Property
```
name: <property name> 
value: <property value>
 [type: 'text'/'TEXT' | 'secure'/'SECURE' | 'textarea'/'TEXTAREA']  ; text is assumed if not specified
```

### Settings
```
 [localRunEnabled: true/false ] ; false by default if not provided
[slackEnabled: true/false ] ; false by default if not provided
[partialCloneEnabled: true/false ] ; false by default if not provided
```
