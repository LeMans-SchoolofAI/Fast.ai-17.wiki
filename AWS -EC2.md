### Setting up your EC2 AWS environment
1. sign up at aws.amazon.com
1. select your aws region (ireland is ok, region=eu-west-1)
1. jump on services / IAM
   1. create a user and a group
   1. give "administrator access" to  your user
   1. save the access key ID + the private SSH key
1. jump on services / EC2
1. on left menubar keypairs, generate your own key pairs
   1. save on your localhost the generate PEM file
1. on left menubar security groups, create a new security group
   1. name it as you want
   1. add inbound rule type = SSH, source = anywhere
   1. add inbound rule type = personnalized TCP, source = anywhere, port = 8888+
   1. create it
1. jump on INSTANCE item
   1. click on "launch new instance"
   1. select community AMI on left menubar
   1. look for the AMI ami-dca37ea5 [Deep Learning AMI Ubuntu Linux - 2.4_Oct2017], select it
   1. select the instance type [free t2.micro or p2.xlarge with GPU], then click on "verify and launch"
   1. select "modify security group", choose existing group, then the one you made
   1. leave volume part as default (even you can modify parameters)
1. launch your instance

### Running your instance
1. if your instance is still running, skip, else select your instance, then action/state of the instance/start
1. 