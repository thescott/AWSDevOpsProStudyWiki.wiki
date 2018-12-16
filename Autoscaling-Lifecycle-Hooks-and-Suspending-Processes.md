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

###  AZRebalance  

Attempts to balance the number of instances across Availability Zones.  
This process depends on Launch and Terminate, should either of those actions be paused AZRebalance will be unable to trigger those events.  

### AlarmNotification

Accepts notifications from CloudWatch that are related to your ASG.
Suspending this process causes AS to be unable to execute any process that would be triggered by a CloudWatch event.  
This process also depends on Launch and Terminate.  

### ScheduledActions 

In the past I have used this to set my min and max instances to Zero for development environments during non-business hours.
Depends on Launch and Terminate processes.  

### AddToLoadBalancer 

Pretty self explanatory 
Suspending this process allows instances to be launched however those instances will not be attached to a load balancer or target group.  Resuming will attach instances properly.
However instances that were created while the process was paused will **not** be added retroactively.  If you wish those instances to be attached you must do so manually.  
 