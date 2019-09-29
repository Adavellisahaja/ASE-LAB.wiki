### Customer App!
### Authors
### Name: Rohita Goparaju
### Class id: 8
### Lab id: 6_1
### Contribution: Wiki
### Name: Sahaja Adavelli
### Class id: 1
### Lab id: 6_1
### Contribution: Coding
### Agenda of the assignment:
The agenda of the assignment is to create a Customer Application, where the customer's details like the id, name and email address can be added, updated, listed, read and deleted.

# Steps followed in order to achieve the agenda:
Understanding the NodeJS and its functionalities
Understanding the features of ExpressJS and how they can be implemented in NodeJS
The prerequisites required to achieve the application requirements:
1. Need to have softwares like Webstorm and the installed NodeJS in them
2. Create a Github account in order to push the code into it.
3. Have the necessary extensions such as Zenhub for the issue creation and resolving part

# The implementation steps:
•	The given source code is to be extracted and implemented using Webstorm
•	After understanding the modules and how the yargs are used to create the app using CRUD operations, start modifying the source code based on the requirements given
•	The details of the customer such as customer id, name and email are taken
•	The customer is added based on the details of the customer
•	The customer is updated based on the id of the customer
•	The customer is deleted based on the id of the customer
•	The customer is removed based on the id of the customer
•	The customer is listed 
•	Also a particular customer's details can be read based on the id of the customer

# Input and Output Pages:

### Adding a customer:
Input:
The customer detail is added by giving the id, name and email id of the customer using the command:
node app.js add --id "<id>" command --name "<name>" command --email "<email>"
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/1.png) 
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/2.png) 

Output:
The details of the customer are added accordingly: 
If the customer id already exists, then the customer cannot be added newly into the list
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/4.png)

### Updating the customer
Input:
The customer details can be updated based on the id of the customer:
node app.js update --id "<id>". command --name "<name>" command --email "<email>"
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/5.png)
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/6.png)

Output:
The updated details of the customer are displayed:
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/7.png)

### Deleting the customer
Input:
A particular customer with a given id can be deleted:
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/8.png)
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/9.png)

Output:
The customer is deleted based on the id
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/10.png)

If the customer's id is not present in the list, then the customer cannot be recognized and hence the record cannot be deleted
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/11.png)

### Reading a customer's detail:
Input:
The customer detail can be read by using the id of the customer using the command:
node app.js read --id "<id>"
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/12.png)
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/13.png)

Output:
The customer detail of the specified id is shown
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/14.png)
If the id with which the search is done is not present in the list, then the customer cannot get the necessary detailing
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/15.png)

### Listing the customer details:
Input:
The customer details can be listed using the command:
node app.js list
![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/16.png)
 ![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/17.png)
Output:
All the customers that are present in the list are displayed
 ![](https://github.com/Adavellisahaja/ASE-LAB/blob/master/LAB6/Documentation/18.png)

# Topics learnt from the assignment:
•	We have understood the basic node functionalities and how express js is useful as a framework for NodeJS
•	Understood how to do the basic CRUD(Create, Read, Update and Delete) operations
•	How the Yargs npm module helps us in building interactive command line tools, by parsing arguments

