# Oldest Instance:

As the name suggests this policy will terminate the oldest instance that was created by the Autoscaling Group (ASG).

This is helpful for when you wish to change the instance size.

# Newest Instance:

Which is the opposite of Oldest (obvi) as to why you'd use this.  Maybe you are testing a new launch config and it's not working out and you want to get back to your older working config.  

# Oldest Launch Config:

Terminates the instance with the oldest launch configuration.  Uses are for when you want to change to a new launch config with your ASG.  

# Closest to next instance hour

Terminates the instance that is closest to the next billing hour which is helpful to help manage your costs.  


