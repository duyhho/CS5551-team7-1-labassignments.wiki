### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4
### NOTE: IN ORDER FOR THIS PROJECT TO WORK WELL, YOU NEED TO DEPLOY IT TO A LOCAL SERVER SUCH AS LOCALHOST:8080. DO NOT RUN IT BY OPENING HTML FILE. THE BROWSER WILL NOT GRANT YOU THE PERMISSION TO THE MICROPHONE TO TEST THE WEB SPEECH API! 
I used Servez to deploy my project to a local server
----------------------------------------------------------------------------------------
# Objective:
The purpose of this application is to create a mashup web page application for search engine using both typed text and speech-to-text searches. Its content is powered by Google Database. 

Users have 2 options to search: type or speak. The search will be automatically queried and displayed by the Google Knowledge Graph.
# Approach:
In this lab assignment, our main concern is to implement 2 APIs, Google Authentication with HTML5 Local Storage.

For authentication, we use Google authentication because it does not have a lot of hassles and it is more standardized and universal for many other useful products as well. User will be prompted to log in. Afterwards, his email and name will be preserved (stored) in the localStorage which will be retrieved later on for display in the main page 

The 2 APIs that we will be using today is Speech-To-Text API, and also the Google Knowledge Graph API, one of the provided services in the recommended API list.

A list of results (approximately 10 items) will be displayed for user to choose. After he/she clicks on a particular item, more detailed information regarding that item will be displayed in the box below the search bar.
# Demo Video:
https://drive.google.com/file/d/1kl_XRt_nlNaZZqqwX7l4IYQT_EG0FuvO/view?usp=sharing
# Screenshots:
Default style for search engine
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture.PNG)
Home Page description code
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture1.PNG)
localStorage information accessing
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture2.PNG)
How to handle function in KGSearchWidget
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture3.PNG)
Search Bar
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture4.PNG)
Function to change content in result box
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture5.PNG)
WebSpeech API function
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture6.PNG)
Home Page Demo
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture7.PNG)
Main Page Demo
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture8.PNG)
Search result Demo
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture9.PNG)
Search result Demo 2
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture10.PNG)
Sign-in option Demo 1
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture11.PNG)
Sign-in option Demo 2
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Capture12.PNG)
]
# Code Documentation: Code is documented within each and every file, including home.js, newhome.html, and speechReg.js
### NOTE: IN ORDER FOR THIS PROJECT TO WORK WELL, YOU NEED TO DEPLOY IT TO A LOCAL SERVER SUCH AS LOCALHOST:8080. DO NOT RUN IT BY OPENING HTML FILE. THE BROWSER WILL NOT GRANT YOU THE PERMISSION TO THE MICROPHONE TO TEST THE WEB SPEECH API!
# UML DIAGRAM
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%201/Documentation/Library%20Management%20System%20Class%201.png)
# References:

Google Knowledge API Tutorial and Resources

W3School on Styling, Layout, and Displaying

Mozilla Developer Resource for Web Speech API demo
