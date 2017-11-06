ADVANCED SOFTWARE ENGINEERING - LAB ASSIGNMENT 10

Name: PRANOOP MUTHA

CLASS ID: 26

UMKC Student ID: 16245066


***

## `The summary of Lab Assignment 10 is:`

1. Create a REST application and deploy it on smart watch emulator

2. Create a NodeJS mash up application and deploy on any of the available public cloud platforms like Heroku, AWS, Google Cloud Platform Microsoft Azure also share the link in the wiki page.

## **Smart Watch Emulator**

I have used the Google Knowledge Services Rest Application in this assignment.

**Google Knowledge Services API:** 
<p>I have used Google's Knowledge Graph Search API in this assignment. This API is used to display list of all the entities as matched and specified in the search key by the user. </p>

[Click here for knowing more about and creating API Key in Google Developers](https://developers.google.com/knowledge-graph)

***

Android Wear Application:
<p> This page is generally a knowledge graph search page for the user to enter the text we wants to search and the results,once he clicks on the 'GKS SEARCH' button. This uses Google's Knowledge Graph Search API to display list of all entities matched with the parameter specified in the search parameter by the user. </p>

<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/search%20text%201.png">

## `Example 1:`
For the first example, I have entered Mahesh Babu, one of the celebrities in movie industry in India. It displays the results as his wife name and as actor. So it gives the results in the below way:

<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/results%201.png">

## `Example 2:`
For the second example, I have entered Mr. Donald Trump, the current president of U.S.A . It displays the results as his 45th president and one of the latest campaigns. So it gives the results in the below way:

<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/results%202.png">

***
***

**Heroku Deployment:**
***

<p> Heroku is a cloud platform as a service (PaaS) supporting several programming languages that is used as a web application deployment model. Heroku, one of the first cloud platforms, has been in development since June 2007, when it supported only the Ruby programming language, but now supports Java, Node.js, Scala, Clojure, Python, PHP, and Go. For this reason, Heroku is said to be a polyglot platform as it lets the developer build, run and scale applications in a similar manner across all the languages.</p>

**Application Description **:

<p>The Application is about creating Private REST Service using Mashup of two public services. i.e., Four Square API, Open Weather Map API. In server.js, server is created and listen for requests. Request is came from browser and response is sent back to same browser. In Client.js file is given and the callback response is given and the callback response is handled.</p>

Four Square Client Id and Client Secret:
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/Four%20Square%20API.png">

## `Code Snippet:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/Four%20Square%20API%202.png">

Open Weather Map API:
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/Weather%20Map%20API.png">

## `Code Snippet:`
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/Weather%20Map%20API%202.png">

## `Deployment to Heroku:`

***

We follow some steps for deploying the NodeJS Application to Heroku. The steps are:

1. We need to make sure that we have the package.json file
1. We also need to make sure that we specify the server to start the application in the Procfile
1. Now we go the following steps:
* git init
* git add .
* heroku login
* heroku commit -m "Initting"
* heroku create
* git push <personal app link of heroku> master

Below are the screen shots for the same!!!
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/deployment%201.png">

<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/deployment%202.png">

**Deployed Successfully**
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/deployment%203.png">

Once, we have successful deployment to heroku, we open heroku.com and sign in and then we find our personalized link. From the above command prompt screen shot, you can see that ,my link is **salty-dawn-24706.git**

<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/Heroku%20App.png">

**Output after deployment:**
<img src="https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/blob/master/Documentation/heroku%20app%20deployed.png">

Heroku Link: (https://salty-dawn-24706.herokuapp.com/)

Android Wear Source Code Link:(https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/tree/master/Source/Lab10AndroidWear)

Heroku Deployment Source Code Link: (https://github.com/PranoopMutha/CS5551_PranoopMutha_LabAssignment10/tree/master/Source/Heroku_Deployment)


















