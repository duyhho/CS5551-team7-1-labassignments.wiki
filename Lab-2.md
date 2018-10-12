### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4

## PART 1 REPORT

## NOTE: IN ORDER FOR THIS PROJECT TO WORK WELL, YOU NEED TO DEPLOY IT TO A REAL ANDROID DEVICE! I HAVE TESTED IT ON AN EMULATOR AND LUCKILY IT WORKS WITH A VIRTUAL CAMERA (BY SHOWING A DUMMY BACKGROUND). HOWEVER, FOR A MORE REALISTIC ANALYSIS OF IMAGE, IT IS RECOMMENDED TO DEPLOY ON AN ANDROID DEVICE.
----------------------------------------------------------------------------------------
# Objective:
The purpose of this Android application is to analyze a source of media (image) and provide an interpretation of the content within that image using Machine Learning techniques and models such as comprehensive set of capabilities including object detection, Optical Character Recognition (OCR), explicit content, face, logo, and landmark detection. In the end, the application will need to produce its understanding of the image with a confidence score (that can be also interpreted as a probability). 

After signing up/signing in, users have 2 options to upload an image: by camera or from a photo album/gallery. After permission is successfully granted, users will be able to see what Google Cloud vision predicts about the object, content, and categories of that uploaded image using its trained datasets and functions.
# Approach:
In the first part of the Lab 2 Assignment, the focus is to use an authentication method, a Machine Learning API, and an Android Plugin.

For authentication, we use Google Firebase authentication because it is cloud-based and does not generate a lot of burden/hassles while implementing. Also, it is more generic, standardized, and universal for many other useful products as well. First, User will be prompted to sign in/sign up. If he/she does not already have an account in Firebase, he/she can continue to create an account using email and password there. Afterwards, his email and name will be preserved (stored) in the Firebase authentication board and also Firebase real-time cloud database which can be retrieved using the FirebaseAuth and FirebaseDatabase Object.

For Image Analysis, we use Google Cloud Vision API which provides pretrained models and functions to perform machine and deep learning into the content of the images. Using predefined database of thousands of image classification/categories (such as "sea", "blue", "interior", "billiards", "men", ...), Google Cloud API will be able to identify potential objects, face, text, and landscapes within an uploaded image to deliver the most powerful insight to the end user.

A list of results (approximately 10 categories) will be displayed for user to inspect. A score (confidence level from 0 to 1) will also be displayed next to its corresponding category.
# Part 1 - Video Demo:
[![Video Demo](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Preview.PNG)](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Lab2-Part1.mp4)
# Screenshots:
Default style for search engine
![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture.PNG)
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
