A VPC with at least two subnets are required. Here is a simple tutorial of how to setup a VPC with subnets.

1. From AWS got to VPC -> Create VPC, tag it jupyterhub  with CIDR 192.168.0.0/16
2. Create and attach IGW  to the VPC.
3. Create two subnets:

    a. subnet for the clusters managers, tag it "jupyterhub_manager" with CIDR 192.168.0.0/24. This will hold the clusters managers instances.

    b. subnet for the clusters workers, tag it "jupyterhub_worker" with CIDR 192.168.128.0/17. This subnet will hold the users ipython notebook ec2 instances.  

4. Create a routing table per a subnet: 

   a. jupyterhub_manager subnet should be publicly accessible through the IGW.

   b. jupyterhub_worker subnet locally accessible from the manager subnet. If users instances need to access the internet then a route to the IGW or a NAT instance should be added. 

5. Create a role with permission to create,start,stop and terminate instances. This role will used by the managers to manage the users notebook instances. 