# DROWZY - A DRIVER DROWSINESS ALERTING SYSTEM
## Introduction
* Road accidents became a matter of concern due to the huge increase in traffic.
* The primary cause of accidents is due to the drowsiness of drivers in the night time.
* Drowsiness is one of the reasons for accidents on highways.
* The only solution to this problem is detecting the drowsiness and alerting the driver.
## Problem Statement
* Sometimes the driver might be feeling sleepy while driving and other co-passengers might not notice that.
* The driver might feel sleepy even then he thinks he isn’t
* Many vehicles nowadays doesn’t have this primary safety feature which prevents from most of the accidents.
## Proposed Solution
* Drowzy solves this issue by detecting the drowsiness of the driver which a human or co-passenger couldn’t detect.
* There are many ways to detect the drowsiness of the driver, one is by vehicle behavior and another is by driver’s graphic information.
* Drowzy uses driver’s graphic information to detect the drowsiness of the driver. It uses driver’s live video feed to detect the drowsiness i.e. eye blinking of the driver.
## Uniqueness of this project
* Many safety features do exist which works on vehicle behavior to prevent accidents but our project focuses on driver behavior to prevent accidents.
* It intimates the driver even before the accident occurs so that necessary actions like drive can rest for sometime by stopping the vehicle etc. can be taken to prevent accidents.
* This kind of safety feature isn’t available in most of the vehicles and this exist only in high model vehicles and only in few countries.
## Implementation
* Materials Required:
* Raspberry pi 1
* Camera
* We can calculate the drowsiness of the driver by calculating the Eye Aspect ratio and Mouth Aspect Ratio.
* Eye Aspect Ratio is the ratio of the length of the eyes to the width of the eyes. 
* Mouth Aspect Ratio measures the ratio of the length of the mouth to the width of the mouth.
* We will be using Haar Cascade classifier for detecting the face.
* For each individual there will be different EAR and MAR values.
* So in order to calculate that for each individual we will use a normalizing technique for this purpose.
* We will calculate the values for each feature in the first three frames of the video.
* The mean and standard deviation of each feature for these three frames were calculated and used to normalize each feature individually for each participant.
* Normalized feature value = (Feature value – Mean of feature values of first three frames)/Standard deviation of feature values of first three frames
## Working of project
* We first start by assigning the threshold values for EAR and MAR.
* EAR threshold value assigned is 0.3.
* EAR threshold frames assigned is 30 frames. 
* If a person keeps his eye closed for more than 30 frames in the video, then we can conclude that he is drowsy.
* MAR threshold value is 20.
* Now we use detector that detects the face from the camera video.
* Then we use predictor that will help in recognizing eyes, mouth from the face detected.
* We will then start collecting frames from video and converting each frame to grayscale format.
* From the grayscale image we then detect the face with the help of detector variable.
* For the face detected we then detect the eye, mouth etc. using predictor variable and store them in a shape variable
* We then pass the shape variable to a function for detecting the eyes and calculating the EAR value for every frame obtained.
* Next we pass the shape variable to a function for detecting the mouth and calculating the MAR value for every frame obtained.
* After detecting the eyes and mouth we then draw contours or boundaries along the eyes and mouth and display them in the output video.
* If EAR value for 30 frames is less than the threshold value then a warning sound and a warning message is displayed.
* If MAR value is higher than the threshold value for any frame then a warning sound and a warning message is displayed.
* For a warning sound we use a tool called espeak which helps in converting the text into sound format.






















