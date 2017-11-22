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

### Setting up your SSH private key file
1. change permission of your private key file `sudo chmod 400 path/your-pem-file.pem`

### Running your instance
1. if your instance is still running, skip, else select your instance, then action/state of the instance/start
1. catch the DNS public (IPV4) address
1. access your instance through SSH connection `ssh -i path/your-pem-file.pem ubuntu@DNS-public-(IPV4)-address`

### Final instance setting up
1. generate the jupyter config file, execute `jupyter notebook --generate-config`
1. edit `jupyter_notebook_config.py`, the default location is in `~/.jupyter`
1. set `c.NotebookApp.ip = '*'`, then save it
1. generate jupyter notebook password, execute `jupyter notebook password`
1. start it `jupyter notebook password` ou `jupyter notebook password --no-browser`

### Playing with your jupyter notebooks
1. browse `http://DNS-public-(IPV4)-address:8888
1. write your password
1. ENJOY!

### At the end
1. do not forget to stop your instance in AWS EC2 Console
1. double check there is no Elastic IP Address still allocated ;)

### NEXT TIME
1. start your instance
1. start your jupyter notebook server
1. ENJOY!