# AS Lifecycle Hooks 

Lifecycle hooks can be used to run custom actions such as application configuration or downloading logs.
The hooks run during scaling out and scaling in

![How lifecycle transitions work.](https://docs.aws.amazon.com/autoscaling/ec2/userguide/images/lifecycle_hooks.png)


#  Suspending AS Processes 

You can suspend AS actions to allow yourself the ability to troubleshoot problems with an application.  Or as I used in the past the ability to power off an environment.

## Suspend process actions

### Launch 

When you suspend launch you can no longer spin up new instances in an ASG.  Put into AWS terminology your ASG cannot _**scale out**_

### Terminate 

Suspending terminate as the name suggests prevents _**scaling in**_

### HealthCheck 

When the health checks are running your instances/load balancers will check the health of your EC2s.  Should a health check fail the instance will be marked as unhealthy and reports this condition to Auto Scaling.  It is worthy to note that the AS Health Check overrides a health status of an instance that you set manually.  

### ReplaceUnhealthy

In conjunction with HealthCheck, ReplaceUnhealthy will as the name suggests terminate an unhealthy instance and replaces it/them with new instances.  This process depends on HealthCheck, Terminate, and Launch therefore if you suspend one of those processes you may see some strange side effects.