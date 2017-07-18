
***

# Requirements
1. a VPC with two subnets, at least one of them must have Internet access.
2. a role with permission to manage EC2 instances and roles.
3. a public/private key pair.

Below is a full example of how to setup the AWS environment. In this example, all resources created to prepare the AWS environment before launching the script that will create a JupyterHub cluster are tagged with the following convention:

tag Key : Name<br />
tag Value : jupyter_{RESOURCENAME}

You don't need to follow our resources tag convention since it is for illustration only.

# Create and configure the VPC, Subnets, Internet Gateway and routing tables

You can use the command line, the console or cloudFormation template. We will illustrate the last two.

## CloudFormation:

Use this basic [CloudFormation template](https://github.com/harvard/cloudJHub/blob/master/Documentation/public_private_subnets.json) to create public and private subnets. <br />
Note that this is a basic template. It does not tag the resources and does not create a NAT to the private subnet so users' instances will not have internet access. 


## Console:

1. From AWS Console -> VPC -> VPC Dashboard -> Elastic IPs -> Allocate new address <br />
2. From AWS Console -> VPC -> VPC Dashboard -> Start VPC Wizard -> Select a VPC Configuration -> VPC with Public and Private Subnets - > Then fill up the fields as follows : 

* IP CIDR block:* 192.168.0.0/16
* VPC name:jupyter_vpc
* Public subnet:* 192.168.0.0/24
* Availability Zone:* us-east-1c
* Public subnet name: jupyter_manager_sub
* Private subnet:* 192.168.128.0/17
* Availability Zone:* us-east-1d
* Private subnet name: jupyter_worker_sub
* Elastic IP Allocation ID:* {Elastic IP created in step one above}
* Enable DNS hostnames:* : yes
* Hardware tenancy:* : Default

Write down the vpc id, public subnet id and the private subnet id. So let us assume: <br />

1. vpc id = vpc-12345678 
2. private subnet id = subnet-12345678 
3. public subnet id = subnet-01010101 


### Create the required roles
Roles are required by:  <br />
1. The machine that will launch the script to create the JupyterHub managers (If AWS Access/Secret keys are not used). This machine needs to have permission to manage EC2 instances and roles.<br />
2. The cluster managers to manage users' ipython notebook instances. <br />
    One role with both EC2 management permission and role assignment permission will be sufficient. Lets call it "jupyter_role" <br />

To create the role: <br />

1. create the policy <br />
From IAM -> Policies -> Create Policy -> Create Your Own Policy -> Policy Name : jupyter_role_policy -> Policy Document: <br />
<br />


	{
	    "Version": "2012-10-17",
	    "Statement": [
	        {
	            "Action": "ec2:*",
	            "Effect": "Allow",
	            "Resource": "*"
	        },
	        {
	            "Effect": "Allow",
	            "Action": "cloudwatch:*",
	            "Resource": "*"
	        },
	        {
	            "Effect": "Allow",
	            "Action": [
	                "iam:AddRoleToInstanceProfile",
	                "iam:CreateInstanceProfile",
	                "iam:ListInstanceProfiles",
	                "iam:ListInstanceProfilesForRole",
	                "iam:ListRoles",
	                "iam:RemoveRoleFromInstanceProfile",
	                "iam:GetInstanceProfile",
	                "iam:PassRole"
	            ],
	            "Resource": "*"
	        }
	    ]
	}


2. Create the role and attach the above policy:
    1. From IAM -> Roles -> Create New Role -> Role Name: jupyter_role ->  Amazon EC2 -> Attach Policy : jupyter_role_policy
    2. Write Down the ARN profile, for example if your account number 123123123123 then the profile arn would be "arn:aws:iam::123123123123:instance-profile/jupyter_role", as it will be needed later to launch the cluster.


### Create SSH Keys
The ssh keys will be used by the machine that will launch the script to access and configure JupyterHub manager(s), and also by the cluster managers to access the users' ipython notebook instances. To create the keys:<br />
AWS Console -> EC2 Dashbord -> Key Pairs -> Create Key Pair -> Key pair name: jupyter_key <br />
Save the private key as "jupyter_key.pem" and transfer it to the machine that will run the launch script to create the JupyterHub manager(s).<br />

## Create the EC2 Gateway machine with role
This instance will be used to create the JupyterHub cluster. It should have a role to grant the required permissions to create resources - the role is not needed if access/secret keys are used (it is highly recommended by AWS to use roles over access/secret keys). Create this instance in the a public subnet with "jupyter_role" role. <br />

## Create the Cluster

**Assumptions**

1. EC2 Gateway instance with jupyter_role and a public IP 54.111.111.111 will be used to create JupyterHub cluster. <br />
2. vpc id = vpc-12345678 
3. private subnet id = subnet-12345678 
4. public subnet id = subnet-01010101 
5. AMI id = ami-12345678
6. jupyter_key path = ~/Downloads/jupyter_key.pem
7. account number = 123123123123
8. Role profile ARN = arn:aws:iam::123123123123:instance-profile/jupyter_role

**Copy the key to the Gateway machine (IP: 54.111.111.111)**
	
    scp ~/Downloads/jupyter_key.pem root@54.111.111.111:/root/.ssh/

**login to the Gateway**

    ssh root@54.111.111.111

**update the machine**
	
    yum update -y 

**Install the required packages**
	
    yum install git python-pip gcc python-devel openssl-devel -y 
	pip install --upgrade pip

**clone the repository and cd to it**
	
    git clone https://github.com/harvard/cloudJHub.git
	cd cloudJHub/

**install the requirements packages**
	
    pip install -r launch_cluster/requirements.txt
 
**Prepare the secure.py file. Note the ssh key path and the role profile of "jupyter_role" role we created above**
	
    cat > launch_cluster/secure.py << EOF
	AWS_ACCESS_KEY_ID = ""
	AWS_SECRET_KEY = ""
	KEY_NAME = "jupyter_key"
	KEY_PATH = "/root/.ssh/%s.pem" % KEY_NAME
	MANAGER_IAM_ROLE = "arn:aws:iam::123123123123:instance-profile/jupyter_role"
	VPC_ID = "vpc-12345678"
	EOF

**Launch the cluster, for help using the launch script, use:**

	./launch_cluster/launch.py --help 

the most basic instruction would be:

	./launch_cluster/launch.py --ignore_permissions true CLUSTER-NAME BASE-AMI PRIVATE-SUBNET-ID PUBLIC-SUBNET-ID

so for our example implementation:

	./launch_cluster/launch.py --ignore_permissions true cloudjhub-test ami-12345678 subnet-12345678 subnet-01010101 
 

It might take between 10 to 20 minutes for the code to finish and the cluster to be ready. Most of the launch time spend on creating AMI to be used by by the manager to launch users notebook instances. <br />
If you have a ready AMI to be used for the users notebooks instance and you want to reduce the launch time substantially, then use the option "--custom_worker_ami YOUR-READY-AMI".

 
**Login to cloudjhub-test manager:** <br />
In your AWS environment - where you deployed the JupyterHub cluster - and search for the just created cluster manager. The manager instance will have a tag value of the form "JUPYTER_HUB_{manager zone}_{CLUSTER NAME}_MANAGER". In our case, it should be "JUPYTER_HUB_1c_cloudjhub-test_MANAGER". Get the public IP , say 54.222.222.222, and use any of your browser to open the url the URL http://54.222.222.222. <br />
The default authentication  is anonymous, login with adminuser and empty password.

