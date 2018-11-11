# Autoscaling Launch Configs

The Launch Config details what an Autoscaling Group will launch.  Configuring this manually is a 6 Step Process:

1. We must define an AMI to be used in this process 

2. After the AMI an Instance Type is specified 

3. Create Launch Config: 
     *  Create a Config Name 
     *  If required chose Spot 
          * Set the price you are willing to pay 
     *  Choose an IAM Role 
     *  Enabled Enhanced Monitoring if required.
     *  Advanced Details (Optional) 
          * Set Kernel for AMI 
          * RAM disk ID (I've never used this before) 
          * User Data this is where you add configs that run when the instance is launched.
          * IP address Type allows us to use public IPs if allowable for any new instances. 
4.  Add storage create EBS Volumes to be used with the instance 

5.  Configure Security Groups as always you need an SG to access the instance somehow 

6.  Review add your instance key and the Launch Config is ready to be associated with an Autoscaling Group