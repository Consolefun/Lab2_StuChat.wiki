# Introduction

For this lab, we created a multi-functional and responsive messaging android application that is similar to the popular WhatsApp. We were able to use Firebase as our main database to store login information (First name, last name, email, password, profile image, and phone number), used fragments to main different functions of the app (Contacts, Chats, Call, public accounts, and Users' profile), and also used all resources available on Android studio (xml's, drawables, different libraries, etc) to create a functional messaging app. 

# Objectives

We were to create a messaging application similar to WhatsApp that included login authentication, multiple account information, contacts list from the address book, public accounts, camera, and microphone for messaging. 



# Approaches

For the student logins/passwords/phone numbers we used the FireBase database. For the rest of the application, we implemented fragments which allow us to make and combine several "fragments" in one activity to build a multi-panel UI. Not only are we able to build a multi-panel UI, but we are also able to use each fragment more than once in multiple activities. We also used adapters for the messaging and contacts portion so we are able to connect UI components with the source of the data. Finally, we created models for chats, contacts, users so that we can use them anywhere in the project.


# Workflow


# Login and Registration
Implemented by using Firebase database to stored and retrieve the user's first name, last name, email, password, phone number, and also checked for authentication. We implemented the error handling to avoid any crashing.

# Chats
Shows ongoing chats and you are able to chat back to other users. we have some features on it like using the Mic to do speech to text.

# Contacts
Shows a list of contacts pulled directly from the phones address book, and shows if this contact has an account by showing registered statues.

# Public
Shows a list of people that are registered to the app and you are able to message them.

# User Profile
Shows the user profile and updating the data

# Microphone
Able to use the built-in microphone to do speech-to-text to create messages.

# Camera
Able to use the built-in camera to save a profile picture

# Online/Offline

Able to see if the user is either online or offline.
# Implementing

(Screenshots of code)
Note: Screenshots do not represent the entire code. 



# Evaluation and Discussion

Using a messaging app is fantastic in the sense that you save time. Unlike emails, you do not have to wait for responses from other people where you have to wait for messages to download from a server. Using a messaging application cuts down that time, by allowing users to communicate with each other in real-time.

# Conclusion

This lab was aimed to make us apply everything we learned in Module 2 for Mobile development into one project. The StuChat app used everything we learned so far from Firebase to java, xml, and manifest files.







