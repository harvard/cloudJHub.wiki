A VPC with at least two subnets in required by the code to succeed. This is a simple tutorial of how to setup the required VPC na d the subnets.

1. From AWS got to VPC -> Create VPC , tag it jupyterhub  with CIDR 192.168.0.0/16
2. Create and attach IGW  to the VPC.
3. Create two subnets:

    a. subnet for the clusters managers, call it "jupyterhub_manager" with CIDR 192.168.0.0/24, this subnet should be publicly accessible.

    b. subnet for the clusters workers, call it "jupyterhub_worker" with CIDR 192.168.128.0/17,, this subnet need to be accessible from the managers subnet. If the workers (users ipython instances) need to access the internet then this subnet can got through IGW or a NAT GW to the internet

