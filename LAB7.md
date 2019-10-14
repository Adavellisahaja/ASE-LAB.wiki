# Customer App using MongoDB
### Authors
### Name: Rohita Goparaju
### Class id: 8
### Lab id: 6_1
### Contribution: Documentation and Wiki
 
### Name: Sahaja Adavelli
### Class id: 1
### Lab id: 6_1
### Contribution: Code, CSS, Wiki and video
 
##  Agenda of the assignment:
The agenda of the assignment is to develop a Customer Application, where the customer's details like the id, name and email address can be added, updated, listed, read and deleted using MEAN stack.
 
## Design/Implementation:
We have followed these steps in order to achieve the agenda:
**Step-1:**
We make sure all the pre-requisites are ready before start of the project and below are the technologies/languages used:
 
* WebStorm IDE
* Node
* Npm
* Expressjs
* Angular
* MongoDB: Firstly, We will be creating a Mongo Account and then creating a cluster in it. For that follow below Process: 
1. Create Account at https://cloud.mongodb.com
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/1.PNG)
 
2. We need to be setting up the connection security using Create User Name and Password (remember those credentials as they will be useful in future).Then, the setting up is done
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/2.PNG)
 
3. Choose connection method “Connect your Application” in order to build an application with the usage of MongoDB in it. In this page you can see connection string which will be useful to code and connect to MongoDB. 
4. Click on “Collections” and Provide DB name and name of collection.
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/3.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/4.PNG)
 
**Step-2:**
We need to create a project using Angular using ng new <AppName> and create the required components under it. The required configurations are to be done in app.routing.module.ts file
 
**Step-3:**
The code shown below is written for customer listing, adding, updating and deleting.
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/5.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/6.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/7.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/8.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/9.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/10.PNG)


![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/11.PNG)


**Step-4:**
Inside the src => app folder we have created a file called customer.ts and add the following code to create a model at the front end
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/5.PNG)
 
**Step-5:**
In order to create the angular service file and import the service file into _app.module.ts_. In this service, the code takes care of the data sent using the HTTP post request to the Node.js server and save the data into MongoDB database.

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/12.PNG) 


**Step-6:**
The added Customer details are saved in database using post method

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/13.PNG)

**Step-7:**
Now, inside the bin folder, we saved the file which contains the code to connect with port number 3000
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/14.PNG)
 
**Step-8:**
Inside the server.js file the code is written in order to connect MongoDB to Node.js file

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/15.PNG)
 
## Sample Output:
 
1. Adding Customer:

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/16.PNG)

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/17.PNG)

 
2. View Customer:

![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/18.PNG)

3. Edit Customer:

 ![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/19.PNG)
 
4. Deleting Customer:
 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/20.PNG)
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB-7/Documentation/21.PNG)

## Conclusion:
* Firstly, from this lab exercise we were able to analyze the source code given. 
* Secondly, we did our study on M part of the MEAN stack. 
* Thidly, understood how to create MongoDB in MLab Cloud and implemented the same for the CRUD application for customers. 
* This helped us understand how the complete application from front end can be connected to the back end using a DataBase connectivity. 
* Finally, this exercise helped us in building applications using MEAN stack.
