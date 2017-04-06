We decided to set up our database with Amazon Relational Database Service (Amazon RDS). Amazon RDS is a web service that takes care of the more tedious and difficult aspects of creating a relational database. We decided to use Amazon RDS because we were already hosting our website on Amazon EC2 so they were compatible. Amazon RDS also allowed us to use the database products we were planning on using, most notable PostgreSQL. 

## Set Up
1. While on the AWS Console, you can go to services and click on RDS

2. While on this page, you will see a Resources section and a Create Instance section. Under the create instance section, there will be a button that says "Launch a DB Instance". Click this

3. The next page will have you select an engine. For our project, we decided on PostgreSQL, since it was very easy customization and fit our needs. 

![Select Engine](http://i.imgur.com/ZhfQ22m.jpg)

4. The next page will ask you if you plan to use this database for production purposes and ask you about Multi-AZ deployment. Select the option that does not include Multi_AZ deployment since you are a broke college student who doesn't want to pay. Go to the next step.

![Production Purposes](http://i.imgur.com/d0PPlsK.jpg)

5. Then, you will see a specify database detail page. You want to select the DB Instance Class as db.t2.micro, again decline Multi-AZ deployment, and set up the instance name, user name, and password. Be sure to note all of these down because you will later need them. 

![DB Details](http://i.imgur.com/5wNfl7e.jpg)

6. For the advanced settings, you can leave security group as default and set the DB name. 

![Advanced Settings](http://i.imgur.com/Qv0wad2.jpg)

7. You can then launch your DB instance. 

8. You will then need to go modify the permissions on your DB. You can do this by going to the dashboard >EC2 > Security Groups. 

![Advanced Settings](http://imgur.com/6Q1tAea.jpg)

9. Click Createa a security group. You can open inbound traffic to everyone, so you can have everyone access it by changing the source like so: 

![Advanced Settings](http://imgur.com/XO2xtNo.jpg)

10. Going back to your database, you can click instance actions and then modify. In the Network and Security section, change the security group to the name of the security group you just created. Click apply immediately and go to the next click. Click Modify DB instance. 

You are now done setting up the DB instance. 

## Adding Tables

Now that you have created the database, you can create tables. 

1. Go to your DB instances in the RDS dashboard. Here you will see an endpoint under the instance you just created. In a config.py file, you will create a URI that you will use to connect to the database and modify it. The URI will look like 

    SQLALCHEMY_DATABASE_URI = 'postgres+psychopg2://<db_user>:<db_password>@<endpoint>/<db_url>'

2. In a file called db_create.py, you can write 

    `from app import db`

    `from app.models import Data`

    `db.create_all()`

    `print("DB created.")`


Ta-da! You have created the database.