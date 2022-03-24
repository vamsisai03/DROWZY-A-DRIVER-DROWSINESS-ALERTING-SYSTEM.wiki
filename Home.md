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
<img src="/images/image.png" alt="Alt text" title="Optional title">
* Mouth Aspect Ratio measures the ratio of the length of the mouth to the width of the mouth.
* We will be using Haar Cascade classifier for detecting the face.
* For each individual there will be different EAR and MAR values.
* So in order to calculate that for each individual we will use a normalizing technique for this purpose.
* We will calculate the values for each feature in the first three frames of the video.
* The mean and standard deviation of each feature for these three frames were calculated and used to normalize each feature individually for each participant.
* Normalized feature value = (Feature value – Mean of feature values of first three frames)/Standard deviation of feature values of first three frames


![image style="display: inline-block; margin: 0 auto; max-width: 300px"](https://user-images.githubusercontent.com/61691355/159857913-33c9d555-00e8-4918-b9a4-dacd561c800c.png)














