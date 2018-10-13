### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4


***
# PART 1 REPORT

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
Important Variables to set up Cloud Vision, including API_KEY, image_name, max number of results, permission request, ...

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture.PNG)

Home Page main flow: open camera or photo gallery

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture1.PNG)

startGalleryChooser() and startCamera() are two most important functions for retrieving original sources of media

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture2.PNG)

When a photo is selected or taken, this callback function will take place and determine which sources fired up the media.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture3.PNG)

Permission Request Callback Function. If permission is granted, proceed

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture4.PNG)

uploadImage calls CloudVision on the image

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture5.PNG)

Longest Function in the Application which prepares a proper object to push to Cloud vision API, such as API request, detection parameters, and API key.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture6.PNG)

Parameters to be passed to the setFeatures of the Image Request. Totally customizable to a specific method.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture7.PNG)

Label Detection Task: this function carries the calling and retrieving results from Cloud Vision

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture8.PNG)

This function is a wrapper function that calls LabelDetectionTask in the background (asynchronously) and catches any 
potential errors.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture9.PNG)

This method is contained within LabelDetectionTask that reads the results returned by Cloud Vision API and converts to readable format.

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture10.PNG)

Sign-in Mechanism using FireBase

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture11.PNG)

Sign-in Initialization

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture12.PNG)

Sign-in Mechanism with sign-up monitoring and registration

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture13.PNG)

Required Imports from Gradle, including Play Service, Firebase, and Google Cloud Vision API

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture14.PNG)

Application Demo

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture15.PNG)

Authentication Dashboard with registered user list

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture16.PNG)

Firebase Real-time Database Storage which stores user id and registered email

![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/Capture17.PNG)

# Code Documentation: 

Code is documented within each and every file, including HomeActivity.java, MainActivity.java, and other auxiliary utility functions as well. There have been modifications to the xml files to make UI a little more accessible and attractive.

The main flow of the project is MainActivity -> HomeActivity. In MainActivity, there will be a Firebase Authentication Instance will be checking and monitoring the users state continuously to see whether user has yet signed in or not. If not, it will stay in the activity until the user signs in (by looking at the state). Authentication will happen as soon as the user enters Sign In with the input from 2 textboxes "Username" and "Password" which will call the SignInwithEmailandPassword() and then verify against the FireBase Authentication instance to check whether the user email and password matches the current list of users or not. If yes, the user will be immediately to the HomeActivity.java right away for image analysis. 

On the other hand, if the user does not have an account, the user will need to click the Registration Button which calls the createUserWithEmailandPassword() and consequently fires up the FirebaseAuthentication to check whether that user email already exists in the database. If not, the Firebase Authentication Instance will save the user email and password to the authentication storage, while the Firebase Real-time Database will be instructed to store the user id (through the .getCurrentUser().getUid()) along with their corresponding email. The relative stored path will be DB Root/Users/UserID/email. This creates flexibility for long term improvement if there is a need to expand the number of columns to be stored within one user, such as name, age, storage of images.

For the Google Image Analysis, The main component to activate the API is the API_KEY and the required imports of modules from Gradle. The code was originally created by Google Inc as a demonstration of Cloud Vision API on Android. The complexity of this API is higher than a regular REST API because it involves hardware components such as Camera, Photo Albums, and Image Compression and Analysis, therefore increasing the overall complexity and the dependencies of the project.

# References:

Google Cloud Vision API Tutorial and Resources
https://cloud.google.com/vision/

Android Studio Layout Modification
https://developer.android.com/guide/topics/ui/declaring-layout

Firebase Tutorial and Resources 
https://firebase.google.com/docs/android/setup


***
# PART 2 REPORT:

# OBJECTIVE : 
The purpose of this ionic application is to capture an image and display the details about the image. We used watson visual recognition API for capturing the image and later used the NUTRITIONIX API to retrieve the details about the image.

# Approach : 
In this part of the Lab 2 Assignment, we created a mashup application using 2 different API's and also used one Cordova plugin which camera. 

For capturing the image we used cordova-plugin-camera. Takes a photo using the camera, or retrieves a photo from the device's image gallery. The image is passed to the success callback as a Base64-encoded String, or as the URI for the image file.

For Image Analysis, we use watson visual recognition. This analyze images for scenes, objects, faces, and other content. To extract the data about the image NUTRIONIST API is being integrated with the application.



# Screenshots : 



![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%209.38.08%20PM%20(1).jpeg?raw=true)



![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%209.38.08%20PM.jpeg?raw=true)



![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%209.38.08%20PM%20(2).jpeg?raw=true)



# Testcases : 




![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%205.35.18%20PM.jpeg?raw=true)




![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%205.35.38%20PM%20(1).jpeg?raw=true)




![](https://github.com/benamreview/CS5551-team7-1-labassignments/blob/master/Lab%202/Documentation/WhatsApp%20Image%202018-10-12%20at%207.58.54%20PM.jpeg?raw=true)

# Youtube link

https://youtu.be/e4Tbo9odepA


# References 

1. Github
2. IBM Watson
3. Google
