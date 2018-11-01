### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4


***
# LAB 3 REPORT

## NOTE: IN ORDER TO TEST THE FULLY FUNCTIONAL WEB APPLICATION, PLEASE VISIT:
https://cs5551smartcab.herokuapp.com/ . OTHERWISE, IF YOU ARE TESTING IT IN LOCAL MODE, PLEASE RUN MONGO.JS FIRST AND ENTER THIS ADDRESS: http://localhost:8080/ 

----------------------------------------------------------------------------------------
# Objective:
The purpose of this SmartCab application is to deliver a taxi service that allows users to know the estimate of the trip in terms of distance, time, and cost based on his input of the original (pick-up) and destination addresses. Afterwards, the user will be able to pay the exact amount from the previous activity to order a taxi to the pre-entered pick-up location.
Additionally, users are prompted to enter their contact and payment information for storing purposes. For more convenience, the SmartCab web application also provides a history of all trip records for users to retrieve and view all of their previous taxi trips, based on their entered names. 
# Approach:
There are two main components to this web application: server and client. 
For client-side programming, we use:
AngularJS for a structured single-page application and more dynamic data binding
HTML for design content and layout organization
CSS for customizing content layout, fonts, …
JQuery for more intuitive functions for buttons and better separation of concerns.
For server-side programming, we use:
MongoDB for storing user information and sessions into the database
NodeJS for hosting a server
ExpressJS for dynamic routing
For external rest APIs, we use:
Google Distance Matrix API for real-time estimate of distance and travelling time between two different places.
PayPal Gateway for a fast, secure, and convenient payment method.

Explanation of features in depth:
The two APIs above are placed and called from the server itself. The server will then take care of the returned results, potentially extract the important pieces of the results, and finally pass the packaged data to the client for organization and presentation. Google Distance Matrix API returns its result using the JSON format, whose relevant information such as origin, destination, distance (in miles), and time (in minutes) will be further processed, filtered, and re-packaged into a JSON format by our server. For the PayPal payment method, we are implementing the so-called paypal-sdk for NodeJS so that a standard, secure, and convenient payment gateway can be initiated and familiar to worldwide users.

The payment methods currently support Visa, Mastercard, Amex, and Discover funding sources. Additionally, the user can pay using PayPal Credit as well if he or she is in the eligible country/area. To carry out the test payment and mock transactions, PayPal developer site provides us with both a mock seller (referred to as facilitator) and a buyer account. The seller account will be in charge of receiving all the transferred funds from any outcoming sources directed by the PayPal sdk. The buyer mock account will be funded with $9999. In our case, the seller account is named hoangduyho-facilitator@yahoo.com and buyer account is named hoangduyho-buyer@yahoo.com. All history of transactions will be saved in their respective accounts.
For the trip history, the insertion and retrieval are executed via the server and all the information are thus stored and delivered via the MongoDB cloud database. As soon as the user completes the transaction successfully, the PayPal button will redirect the client to call the insertData() method which will then redirect to the /register route and subsequently invoke the insertDocument() from the server.
The information that we acquire from users include: name of trip, name of customer, origin (preset), destination (preset), cost (preset). The last three are stored using local storage and displayed for confirmation and transparency purposes.

# Part 1 - Video Demo:
[![Source Code Demo](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture5.PNG)](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Lab%203%20Source%20Code.mp4)

[![Deployment Demo](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture26.PNG)](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Lab%203%20Deployment%20Demo.mp4)
# Screenshots:
Source Code Annotation:

Necessary packages and modules for server-side application

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture.PNG)

MongoDB URI to our database
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture1.PNG)

Set resource path for ExpressJS. “public” means that all the js, css, html, and other resources files such as png and others are located within the public directory. The other two routes are set for rendering two main pages: index.html and home.html

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture2.PNG)

/getDistance route is responsible for calling the Google Distance Matrix API and retrieve their JSON-formatted result to parse, process, filter, based on the user input of origin and destination.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture3.PNG)

Parsing results and putting only relevant variables to the array

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture4.PNG)

/register is responsible for invoking a Database instance of MongoDB and passing it to another function for direct insertion and storing.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture5.PNG)

This function is responsible for making a connection to the TaxiCustomers collection. If there is an error during the insertion, this function will display errors, otherwise display success message.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture6.PNG)

This method demonstrates the Retrieve attribute of the database where we display the trip history of a particular customer. 

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture7.PNG)

Using the variable custName from the form submitted by the front end as a parameter to be inserted in the query.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture8.PNG)

Two most important variables of the PayPal sdk: client key and client secret key. These are available upon registration of a PayPal developer account. Afterwards, these can be used to activate the payment process/gateway.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture9.PNG)

Default code for PayPal code that returns payer_id and payment_id (which are retrieved after successful authentication of account and transaction. Upon clicking “pay”, the server will execute the payment with the amount (same as finalcharge calculated from the previous activity). Transaction is successful when popup closes without errors. Currency is set to USD by default.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture10.PNG)

Adjusting default port to 8080 or Heroku’s environment port

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture11.PNG)

HTML Design of button, search bars, and text fields

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture12.PNG)

JQuery function for the calculate button click. This function redirects to the /getDistance route of ExpressJS via the post method. After the result is processed and returned, this function will further extract the JSON-formatted string and display it to the screen

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture13.PNG)

Local Storage of three important variables that will be transferred to the next activity

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture14.PNG)

Restart button that allows users to restart their entry if the origin and destination are not appropriate

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture15.PNG)
HTML Design of the contact form that takes multiple inputs from users for trip’s name, user’s name, email. The rest will be pre-filled with content from local storage.
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture16.PNG)

Source script of PayPal payment gateway

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture17.PNG)

HTML Design of the Trip History feature. Results are bound by the AngularJS dynamic binding feature using double brackets. If tripList not empty, which implies that the Database was able to retrieve a record or multiple records regarding a user’s name, all of its attributes will be displayed to the screen

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture18.PNG)

Variables such as origin, destination, and cost are stored locally after retrieving from local storage.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture19.PNG)

This function exists on the client side and it is responsible for packaging all the necessary information into one object and passing it to the server using /register route.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture20.PNG)

This function also exists on the client side and it is responsible for passing the form content to the server which will then extract the variable custName to query the MongoDB database collection.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture21.PNG)

This function exists on the client side that is responsible for styling and adjusting appearance and constraint of the PayPal button and consequently calling the server based on the progress of the transaction/authentication.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture22.PNG)

After the user has successfully authorized his account with PayPal, this function will execute and redirect to the /my-api/execute-payment which will pass the paymentID and payerID to the server along with inserting the input such as names, email, origin, destination, and cost to the MongoDB database.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture23.PNG)

Package declaration in the packages.json file

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture24.PNG)

Server file declaration in the procfile

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture25.PNG)


Application Deployment and Demonstration:

Landing page of the application where users can input their desired origin and destination of the trip

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture26.PNG)

Trips are estimated based on their distance and traveling time. Users can proceed to payment or restart session for another trip estimation

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture27.PNG)

If the user proceeds, this page will be loaded to prompt him/her to enter trip’s name, customer’s name, email, and his preferred payment method (PayPal or PayPal credit)

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture28.PNG)

Trip History of a customer named “Martin Garrix” and its results.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture29.PNG)

Heroku Dashboard Page

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture30.PNG)

MongoDB’s storage collection with sample data

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture31.PNG)

PayPal test account (buyer)

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture32.PNG)

PayPal’s test account’s remaining funds (buyer)

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture33.PNG)

PayPal’s test account’s current funds (seller)

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture34.PNG)

Authentication Dashboard with registered user list
# Code Documentation: 

Code is documented within each and every file, including home.html, index.html, index.js, mongo.js. home.html, index.js, and index.html belong to the client side source file while mongo.js belongs to the server side that is in charge of connecting to external source of information and delivering the most relevant information to the client for presentation.

The main flow of the project is index.html -> home.html. In index.html, the user will be prompted to enter his desired trip with origin and destination. The entered input will then be passed to mongo.js which later calls the Google Distance Matrix API to retrieve the physical distance in miles and its relative traveling time in minutes. The mongo.js will then save the minutes and calculate the trip cost  with the rate of $5.55/min. All these variables will then be packaged to an JSON-formatted object and passed to the client to output the estimates. If user is happy with such an estimate, the page will redirect to index.html where he/she can directly pay with PayPal. For testing payment, we registered for test seller/buyer accounts so that funds can be transferred on-the-fly virtually. PayPal Developer site supports sandbox accounts like this which is limited to a single app with a provided set of Client ID and its secret key. 

The source script that determines behavior and layout of the PayPal button and payment method is provided from the PayPal developer website with instructions on customization as well. We tweaked it in a way that it does not appear gold as original anymore. Moreover, we also tweaked it to display all the acceptable funding sources such as VISA, MASTERCARD, … using funding: {allowed: [paypal.FUNDING.CREDIT] }. The API is directed at “ 'https://api.sandbox.paypal.com”

Heroku Cloud Deployment is essentially straightforward as long as we are able to identify all the necessary packages for this project. The most important ones is ExpressJS and MongoDB and the next one is body-parser which is responsible for extracting the URLs into vital components for dynamic routing. Also, Heroku Deployment is managed using Git version control system. Therefore, it is relatively easy to manage versions and releases should there be any minor or major changes to the system. We would just need to keep in mind any potential addition/removal of the necessary packages to avoid build errors and at the same time reduce build and load time.

# ZenHub:

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%203/Documentation/Capture36.PNG)



# References:

Google Distance Matrix API:

https://developers.google.com/maps/documentation/distance-matrix/start

ExpressJS advice and techniques:

https://stackoverflow.com

PayPal gateway implementation and tutorial:

https://developer.paypal.com/docs/checkout/how-to/server-integration/

HTML, CSS, AngularJS, and JQuery tutorials and examples:

https://www.W3Schools.com

https://www.tutorialpoints.com

