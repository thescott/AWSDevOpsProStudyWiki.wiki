# EC2 Health Checks

Common health checks with AWS 

The default ELB health check, this is pretty standard you can set a health check to ping a port, and the ELB will check all instances attached to the load balancer.  Should an instance report as OutOfService no traffic will be routed to that instance.  If that instance then returns a result of InService traffic can be routed to it.
ELB's can also use a health check configuration that the end user configures.  

Classic load balancers can be used with an ASG to check instance health and scale in/out as configured.  
Uses EC2 status checks or ELB health checks.
The Default for an ASG is to use instance health checks.




