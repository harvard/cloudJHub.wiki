# cloudJHub

An implementation of JupyterHub within the Amazon cloud (AWS), with automatic scaling up and down.

# Overview

This system launches online Jupyter notebook coding environments for users. Users can log in without any setup and start using Jupyter Notebook. Users each get an EC2 instance that is created when the user first logs in. The instance is stopped when the user is deemed inactive (to save on hosting costs) and started again when the user logs back in.

# Deploying The System

### Requirements

1. a VPC with two subnets, at least one of them have Internet access.
2. a role with permission to manage EC2 instances and roles.
3. a public/private key.

Below is a full example to setup AWS environment. Resources are tagged using the following convention : 
- tag Key : Name 
- tag Value : jupyter\_{RESOURCENAME} 

You don't need to follow our resource tag convention since it used for illustration.

### Generate an Elastic IP

From the AWS Console -> VPC -> VPC Dashboard -> Elastic IPs -> Allocate new address -> Allocate

Make a note of the "Allocation ID" (e.g. "eipalloc-71722333").

### Create and configure the VPC, Subnets, Internet Gateway and routing tables

From AWS Console -> VPC -> VPC Dashboard -> Start VPC Wizard -> VPC with Public and Private Subnets -> Select 

- IP CIDR block: 10.10.0.0/16
- VPC name:jupyter\_vpc
- Public subnet: 10.10.0.0/24
- Availability Zone: us-east-1c
- Public subnet name: jupyter\_manager\_sub
- Private subnet: 10.10.128.0/17
- Availability Zone: us-east-1d
- Private subnet name: jupyter\_worker\_sub
- Elastic IP Allocation ID: eipalloc-71722333
- Enable DNS hostnames: yes
- Hardware tenancy: Default
- Create the required roles

You can also use the cloudFormation template,vpc-with-one-managers-and-one-workers-subnets-template.json, we provided to create the VPC and the required subnets.

Write down the VPC ID, Managers SUBNET ID and the Workers SUBNET ID.For Example :

- VPC ID : vpc-92929292
- Managers SUBNET ID : subnet-54502979
- Workers SUBNET ID : subnet-fd9bb4b4
 
Roles are required by the : 
1. The machine that will launch the script to create the jupytehub mangers (If AWS Access/Secret keys is not used). 
This machine need to have permission to manage EC2 instances and roles.
2. The cluster managers to manage users ipython notebook instances. 
One role with EC2 management permission and role assignment permission will be sufficient, will call it "jupyter\_role".

From IAM -> Policies -> Create Policy -> Create Your Own Policy -> Policy Name : jupyter\_role -> Policy Document: 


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


From IAM -> Roles -> Create New Role -> Select role type -> AWS Service Role: Amazon EC2 (Select) -> Attach Policy : jupyter\_role ->
Role Name: jupyter\_role -> Create Role

Write Down the ARN profile, e.g. "arn:aws:iam::063463463463:instance-profile/jupyter\_role", as it will be needed later to launch the cluster.


### Create SSH Keys

The ssh key will be used by the the machine that will launch the script to access and configure jupytehub manger(s).
And it will be used by the cluster managers to access the users ipython notebook instances. 

To create the key:
AWS Console -> EC2 Dashbord -> Key Pairs -> Create Key Pair -> Key pair name: jupyter\_key 

Save the private key "jupyter\_key.pem". You will later send it to the machine that will run the launch script to create jupyterhub manager(s).

### Create the EC2 Gateway machine

The gateway machine is used as an interface to the AWS API, allowing us to create the JupyterHub cluster by running a script on this machine.

Create an EC2 instance with the following configuration: 

- AMI: Any Linux machine. We are using the basic Amazon Linux AMI
- Instance type: t2.micro. The gateway is only running the launch script, so it doesn't need to be powerfull
- Network: jupyter\_vpc
- Subnet: jupyter\_manager\_sub
- Auto-assign Public IP: Enable
- IAM role: jupyter\_role

### Create the Cluster

The following instructions utilize the Gateway machine's public IP address (in our case, 54.224.174.155) and hostname (ec2-52-91-19-60.compute-1.amazonaws.com). This should be replaced with the hostname of your machine. You can see this by highlighting your instance in the AWS EC2 console and clicking "Connect".

Move the private key that you created earlier to the Gateway machine
```bash
scp jupyter_key.pem ec2-user@ec2-52-91-19-60.compute-1.amazonaws.com:/home/ec2-user/.ssh
```

login to the Gateway machine 
```bash
ssh ec2-user@ec2-52-91-19-60.compute-1.amazonaws.com
chmod 600 .ssh/jupyter_key.pem 
```

update the machine
```bash
sudo yum update -y
```

Install required packages
```bash
sudo yum install git python2-pip gcc python-devel openssl-devel -y 
```

Install git and clone the repository
```bash
git clone https://github.com/harvard/cloudJHub.git
```

cd to the repo folder and install the requirements packages
```bash
cd cloudJHub/
sudo pip2 install -r launch_cluster/requirements.txt
```

Prepare the secure.py file. You will require: 
 - VPC ID of the VPC created above 
 - private key path and file name
 - the ARN profile of "jupyter_role" role 
```bash
    cat > launch_cluster/secure.py << EOF
    AWS_ACCESS_KEY_ID = ""
    AWS_SECRET_KEY = ""
    KEY_NAME = "jupyter_key"
    KEY_PATH = "/home/ec2-user/.ssh/%s.pem" % KEY_NAME
    MANAGER_IAM_ROLE = "arn:aws:iam::063463463463:instance-profile/jupyter_role"
    VPC_ID = "vpc-92929292"
    EOF
```

### Launch the cluster
The Github repo that we cloned includes a script that creates the JupyterHub manager machine and all the relevant security groups. This script has a number of required parameters that need to be included on the command line. You can see all the required parameters by typing:
```bash
~/cloudJHub/launch_cluster/launch.py --help
```
The following command will create a JupyterHub manager on a t2.medium EC2 instance, and any subsequent JupyterHub instances will use t2.small instances:
```bash
    ./launch_cluster/launch.py --worker_instance_type t2.small --custom_worker_ami ami-f3fa8de5 --manager_instance_type t2.medium --ignore_permissions true jupyter_hub_cluster ami-5dbe974a subnet-fd9bb4b4 subnet-54502979
```

It might take between 10 to 20 minutes for the code to finish and the cluster to be ready.

### Login to the new cluster manager 
In AWS EC2 dashboard, get the public IP of the manager you just created. The manager EC2 instance will have tag key "Name": and tag Value :"JUPYTER\_HUB\_[AZ]\jupyter\_hub\_cluster\_MANAGER".
Browse to (or http://{MANAGER IP}
Login as user "adminuser" with an empty password (unless you change the authentication before you launched the script).