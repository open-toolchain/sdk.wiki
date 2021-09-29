<!-- Please refer to the [deployment strategies](/docs/ContinuousDelivery?topic=ContinuousDelivery-ds_definition) documentation to understand the definitions and more details about them. -->
<!-- original git url: https://github.ibm.com/cloud-docs/ContinuousDelivery/blob/source/deployment_strategies_definition.md -->

A deployment strategy is a way to change or update an application in a production environment in a controlled manner. This can be important for many reasons, including:

* Avoiding application downtime
* Enabling new functionality to be tested in production without impacting customers
* Limiting the impact of issues in production to a subset of users
* Enabling rapid rollback to the previous version, if issues are found

There are many possible deployment strategies. In general, they depend on running multiple instances of the application, and managing how the various instances are updated. These common ones can be pre-configured in IBM Cloud Continuous Delivery: 

### Basic

This very simple deployment strategy deploys the new release by stopping and updating all running instances at once, thus causing downtime. For rollback, the old version must be redeployed, which has additional downtime.

This strategy is simple to understand, fast and has low runtime resource requirements. At the same time, it is the riskiest and causes down time. Thus, it is not recommended for critical applications that need to be highly available.

### Rolling Update

This deployment strategy is quite similar the Basic one, except that each running instance is taken down and updated individually. This avoids downtime, but rollback still requires redeploying the previous release, which takes time that may be problematic if the new version of the application in production is broken.

This strategy is also simple to understand, fast and has low runtime resource requirements.

### Blue-Green

In this deployment strategy, two separate, permanent production environments (blue and green) are created, with only one receiving traffic at any time. The new release is always deployed to the "idle" environment, and then traffic is switched over to it afterwards, with no downtime. Rolling back is fast since all that is required is switching the traffic back to the other (unchanged) environment.

Because there are two full production environments, the resource requirements of this strategy are higher, but it enables powerful developers flows, like being able to test new application versions in the production environment before allowing customer traffic, in addition to making rollback very fast.

### Canary

The Canary deployment strategy deploys a new release in parallel with the original production environment (similar to Blue-Green), with no downtime. In this case, the amount of traffic that is sent to both the updated and original instances is managed, so that the new version can be experienced by a controlled subset of the users while deployment is proceeding. Over time, the traffic being sent to the new version is increased until all traffic is being sent there, at which point the old production environment can be stopped. For rapid rollback while deployment is in progress, all traffic can be routed back to the original production environment.

Because two production environments are required only while deployment is happening, the overall resource usage is lower than for Blue-Green. This method is also the slowest to transition from old to a new release of the software being deployed. Canary deployments allow organizations to test two different versions of the software side by side in production.

