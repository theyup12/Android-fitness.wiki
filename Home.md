# FitDroid

Authors:
1. Kenny Tran (ktrancollege2000@csu.fullerton.edu)
2. David Bonnaud (dbonnaud@csu.fullerton.edu)
3. Andy Cao (dongyicao123@csu.fullerton.edu)
4. Triet Le (tle877@csu.fullerton.edu)

## Overview
### Summary
FitDroid aims to be an all in one platform for fitness and reaching personal weight goals. Rather than having different applications to track all this correlated information, this app allows users to have one centralized place to do it. Functionality includes calorie tracking, recommended workouts, and weight tracking.

### Platforms
Android 4.0+

## Background and motivation
Many people are experiencing rising stress/anxiety levels in their daily lives that lead to a lot of serious health problems. Thus, we wanted to create an application that allows people to monitor their health in a clear and efficient manner. It would really help alleviate the stress involved with personal health if all the things the person would need to reach their fitness or personal weight goals were available in one place.

## Features
1. Calorie Tracker (Kenny Tran) - This feature will allow users to track their calories per day by logging their data every time they eat or drink. The tracker will add up the total of calories and provide a list representing all things they’ve ingested 

2. Recommended Weekly Workout Schedule (Triet Le)> - This feature will allow users to input their height + weight and their body type desired. The app will use that information to decide the suitable exercises for each day. It may include the type of exercise, duration, image to illustrate... 

3. Basic Information (Andy Cao) - This feature will ask the user for basic information at the beginning of the app. For example, weight goal, activity level, sex, birth, and body weight. 
Profile Page(Andy Cao) - Create a profile page for users to change the information. 

4. Weight Goals and Analytics (David Bonnaud) - Create a page that visualizes weight loss progress and track through weekly weight check-ins as well as provide information to help reach goals better.


## Progress
### Check-in 1
#### Kenny Tran:
Created a calorie tracker class for future use.

#### Todo list:
1. Create a calorie fragment.

#### Andy Cao:
Create a UserModel class for future list.

#### Todo list:
1. Create layout and ask for the user for any information that is needed.

#### Developer 3 name:
Describe the changes made to your code since the last check-in. List any issues you encountered while you were building your application and solutions if you already solved them. Document any design changes or modifications in the features of your project and provide the reasons behind the change. 

#### Todo list:
1. Describe what you plan to accomplish by the next code checkin. You can check the milestone list for reference.

#### David Bonnaud:
Initial setup and added base WeightGoal class to build upon. 

#### Todo list:
1. Create view for Weight goals.

### Check-in 2:
#### David Bonnaud:
Added base Navigation functionality and dependencies, homepage and goals fragments with buttons.

#### Todo list:
1. Add more data to the weight goals page.
2. Accept user input 

#### Andy Cao:
Create two layout file that ask user for information. 

#### Todo list:
1. need to implement the UserModel class 
2. connect the UserModel class with the layout file.
3. add the layout file into the fragments and navigation. 

#### Kenny Tran:
Added calories fragment

#### Todo list:
1. Allow the user to input their food which results in a list of food.
2. Connect food class to the layout file.

#### Triet Le
Add workoutschedule fragment
#### Todo list:
1. Allow the user to input their height and weight
2. Connect food class to the layout file.
3. Output the recommended workout schedule

### Check-in 3:
#### David Bonnaud:
Added input fields to local branch, working on accepting stored data.

#### Todo list:
1. Store data from user
2. Find graphing module for user-input weight data.

#### Andy Cao:
Implement the UserModel class and added user fragment into navigation. 

#### Todo list:
1.  Create data class to store data from the user
2.  Set "NEXT" button from user_info and user_scale xml file, so user can go to the next user page

#### Kenny Tran:
Currently Implementing a recycle view to input food into the calorie counter.

#### Todo list:
1. Finish adding recycle view
2. Allow the user to input the food into a list.

#### Triet Le
Finish navigating from main page to my fragment part. Add a home button to go back to the main page from my fragment part
Add place to input user's data
#### Todo list:
Create some sort of method to calculate BMI based on user input
Output a recommended schedule base on the calculated BMI

### Check-in 4:
####Triet Le
Currently implementing Livedata and Databinding
### To do list:
Implementing the database for recommended workout schedule 
Figure out a way to display the data on the screen in form of a table

#### Kenny Tran:
Currently debugging a recycle view to input food into the calorie counter and adding livedata.

#### Todo list:
1. Fix recycle view
2. Allow the user to input the food into a list.

#### Andy Cao:
connect the viewModel with fragment page and try to store data using livedata. 

#### Todo list:
1.  Create next page and at nextpage button
2.  research how to create database so I can store data from the user 

#### David Bonnaud:
Working on adding room to project.

#### Todo list:
1. Add weight data field to person entity.
2. Add input weight data to db.

### Check-in 5:
#### Andy Cao
added database
#### To do list:
1. connect the database with layout.

#### Triet Le
Working on the workout schedule based on BMI
#### To do list:
Connect with the database to get height and weight for calculating BMI

#### Kenny Tran:
Currently adding databases to the recycling view list & unit tests for food items

#### Todo list:
1. Have the user be able to insert food and the calorie count.
2. Calculate total calories in a day.

#### David Bonnaud:
Setting up db after adding dependencies and plugins.

#### Todo list:
1. Add weight data field to person entity.
2. Add input weight data to db.

### Final Implementation:
#### Andy Cao
1. created count down timer for user to count down 60 seconds.
2. created user and scale database. 
3. created user fragment to store user's name, email, age, and address into user database
4. created user scale fragment to store user's height, weight, and goal weight into scale database.
5. created user profile fragment to display all the informations that was stored in the user and scale database.
6. created viewModel for each fragment to access the database value.
7. connected all the user fragment page in navigation.
8. styled the user's xml files. 

#### David Bonnaud
1. Create base files and setup project with dependencies.
2. Create navigation for base fragments.
3. Create goals fragment.
4. Implement MPAndroidChart graph and relevant dependencies with test data.
5. Change test data to project related data.
6. Allow user to change goal expectation time and recalculate projected weight goal graph.
7. Styled and formatted the goals fragment.

