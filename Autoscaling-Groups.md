In my opinion the AS Launch Config is the what that I am launching 

Which means the ASG is how I am using that Launch Config.

Creating an ASG manually using launch configuration:
1. Create new or select preexisting Launch Config 
2. Add name of ASG 
3. Add number of instances to start with (default is 1) for now please set to zero so nothing is built.
4. Select VPC to launch into 
5. Select Subnets or single Subnet 

Advanced: (optional) 
1. LoadBalancing 
     * Click box to allow traffic from loadbalancers 
          * Select either an existing Legacy ELB or New Loadbalancer Target Group
2. HealthCheck Grace Period: The length of time that Auto Scaling waits before checking an instance's health status. Put another way how long should we wait before assuming an instance is healthy.
3. Monitoring: This section details your monitoring frequency either 1 minute to 5 minutes.
4. Instance Protection:  Protects an instance from being terminated by Scale In events.  Per console "If protect from scale in is set, newly launched instances will be protected from scale in by default. Auto Scaling will not select protected instances for termination during scale in."
5. Service-Linked Role:  This is the attached IAM role to allow for Autoscaling.  
**Next page**

For now keep group at initial size 

**Next page**

Configure notifications if needed

**Next page**

Set up tags if required 

**Next page**

Finally review and create 