# Lab 2 StuChat Report

# Introduction

For this lab, we created a multi-functional and responsive messaging android application that is similar to the popular WhatsApp. We were able to use Firebase as our main database to store login information (First name, last name, email, password, profile image, and phone number), used fragments to main different functions of the app (Contacts, messages, public accounts), and also used all resources available on Android studio (xml's, drawables, different libraries, etc) to create a functional messaging app. 

# Objectives

We were to create a messaging application similar to WhatsApp that included login authentication, multiple account information, contacts list from the address book, public accounts, camera, and microphone for messaging. 



# Approaches

For the student logins/passwords/phone numbers we used FireBase database. For the rest of the application, we implemented fragments which allow for us to make and combine several "fragments" in one activity to build a multi-panel UI. Not only are we able to build a multi-panel UI, but we are also able to use each fragment more than once in multiple activities. We also used adapters for the messaging and contacts portion so we are able to connect UI components with the source of the data. 


# Workflow


# Login and Registration
Implemented by using Firebase database to stored and retrieve user's first name, last name, email, password, phone number, and also checked for authentication.

# Chats
Shows ongoing chats and you are able to chat back to other users

# Contacts
Shows a list of contacts pulled directly from the phones address book

# Public
Shows a list of people that are registered to the app and you are able to message them

# User Profile
Shows the user profile

# Microphone
Able to use the built in microphone to do speech-to-text to create messages.

# Camera
Able to use the built in camera to save a profile picture


# Implementing

Note: Screenshots do not represent the entire code. 

This is a function that we write for the signup. We have if condition to prevent errors from occurring. Then We are using create a user with email and password from Firebase to create the database and the collection. Then store the data into the collection.


# Evaluation and Discussion

Using a messaging app is fantastic in the sense that you save time. Unlike emails, you do not have to wait for responses from other people where you have to wait for messages to download from a server. Using a messaging application cuts down that time, by allowing users to communicate each other in real time.

# Conclusion

This lab was aimed to make us apply everything we learned in Module 2 for Mobile development into one project. The StuChat app used everything we learned so far from Firebase to java, xml, and manifest files.







