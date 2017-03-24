### How to set up AWS
In order to set up the Amazon Web Server, we first had to acquire an account. We were able to get one through the github student development pack which gives you access to an Educate Account. After doing this, we set up the EC2 instance which we will use to deploy our application. To set up the EC2 instance, we had to first create a VPC, which is a virtual private cloud where our EC2 instance will be. 

In order to create the EC2 instance itself, we used the Ubuntu server option and followed the steps in order to launch it. This involved adding a rule for HTTP and getting a key that must be saved locally in order to access the instance through SSH. Checking that the settings were correct, we were able to launch the instance and see its status was green, meaning that it was indeed running. 

To get access to the instance, we went to the directory that contained the key and used ssh.