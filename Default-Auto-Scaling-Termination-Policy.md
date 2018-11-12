# There are currently five different types of Autoscaling Termination Policies 
## This page details the Default Policy 

Termination policies as defined by AWS: An ordered list of criteria used for selecting instances to be removed from the Auto Scaling group when reducing capacity when a scale in event occurs.  

### Default, Closest To Next Instance Hour, Newest Instance, Oldest Instance, and Oldest Configuration

**Default** as the name suggests is the default policy.  This policy follows the following methodology when a scale in event occurs.

1. If there are instances in multiple Availability Zones, select the Availability Zone with the most instances and at least one instance that is not protected from a scale in. If there is more than one Availability Zone with this number of instances, select the Availability Zone with the instances that use the oldest launch configuration.

2. Determine which unprotected instances in the selected Availability Zone use the oldest launch configuration. If there is one such instance, terminate it.

3. If there are multiple instances that use the oldest launch configuration, determine which unprotected instances are closest to the next billing hour. (This helps you maximize the use of your EC2 instances and manage your Amazon EC2 usage costs.) If there is one such instance, terminate it.

4. If there is more than one unprotected instance closest to the next billing hour, select one of these instances at random.


![Default Policy flowchart from AWS ](https://docs.aws.amazon.com/autoscaling/ec2/userguide/images/termination-policy-default-flowchart-diagram.png)

