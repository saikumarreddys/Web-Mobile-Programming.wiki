## Lab 2

# **Lab 2 Report**

## **Team Members:**
Neha Navgale -25

Sai Kumar - 33

Thoshita Movva - 23

### **INTRODUCTION:**
There are applications developed to be used on a particular platform or operating system such as Android, iOS etc. They are also built using the specific Integrated Development Environment (IDE) for the given operating systems, such as Android Studio for Android Apps and XCode for iOS Apps. For this Lab assignment we have developed a mobile application using Android Studio.

### **OBJECTIVE:**
The main objective of this Lab is to develop a messaging app similar to WhatsAPP having features to setup profile, chat, make audio/video call, conversation in group, broadcast attachments or messages and track the history of all the features.

### **APPROACH:**
To develop this application we have created new android project and added different activities for different screens. We used explicit and implicit intent to navigate between activities and to use hardware features like camera, file attachments, photos selection from Gallery, microphone. For storage we are using Firebase real time database. 

### **WORKFLOW:**

In Messaging application, the user will have to register using sign up page. A second screen presents a platform to exchange messages and it provides space to redirect to calls, user profiles, contacts with different screens. The next screen controls user interaction with the sub features like individual calls, group calls, group chats, avatars, user authentication, contacts which will be imported from address book and users profiles.

This application has different activities:

**Register:**

This is the page using which user will be able to register by entering their E-mail ID and Password. If the user already has an account he can click that which redirects to his already existing account where he can Login.

![Register](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Signup.PNG?raw=true)

**Login:**

This is the Login page. If user already has an account, he can give his E-mail ID and password and click the Login button.

![Login](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Login.PNG?raw=true)


**Login using Phone number:**

For the mobile login, the user enters their mobile number and app sends a verification code to the user's phone once they click the Send verification code button.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Mobile%20Login.PNG?raw=true)

**Login Verification :**

Now the user types the verification code which app sends to his mobile and clicks the verify button.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Mobile%20Login%20Verificationcode.PNG?raw=true)

**Profile picture settings:**

User has the option to upload any image of their choice which is their profile image and will be visible to other contacts using this app.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/ProfilePicture%20Settings.PNG?raw=true)


**Settings :**

On settings page user can update his name, profile picture and mobile number and click the update button to modify his information.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Settings%20Screen.PNG?raw=true)

**Contacts Screen :**

User will be import contacts from phone and see their contacts present in their app. It displays contact details along with the profile picture of their contacts.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Contacts%20screen.PNG?raw=true)

**Home Screen :**

This is the home page of app which displays list of users with whom user has communicated. It will display the name, profile picture, time of last message and count of unread messages.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/chat_screen2.png)

**Personal Chat :**

It shows the individual contact chats with whom the user is texting.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Personal%20Chat.PNG?raw=true)

**Camera Personal Chat :**

It opens the camera button of the individual chat using which the user can click and share the image to the person they are chatting with.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/camera%20Personal%20Chat.PNG?raw=true)

**Calls Screen :**

This tab will display the calls history which user has made. It displays history of both audio and video call.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Calls%20Screen.PNG?raw=true)

**Create Group :**

This feature will allow user to create new group and add contacts in group.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/CreateGroup.PNG?raw=true)

**Group Chat :**

Contacts added in group can interact with each other. The messages in send in this can be visible by all the members present in that group.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/GroupChat.PNG?raw=true)

**Groups Screen :**

It displays all the groups which the user has in his app.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/Groups%20Screen.PNG?raw=true)

**Firebase Database :**

We have created different collections as shown in figure to store information related to application.

![](https://github.com/ThoshitaMovva/Web-Mobile-Programming/blob/master/Web%20Lab2%20Screenshots%20(3)/Web%20Lab2%20Screenshots/firebase.png)

**Evaluation and Discussion:**

We have used Android Studio to develop the mobile application. We have added all the features which was required as a part of Lab assignment. We made application more dynamic by interacting it with Firebase and developed a user friendly communication mobile application.

**Conclusion:**

By developing this application we get a hands on experience on making responsive and dynamic mobile application using Android Studio.

**Video Link:**


**Github Link:** https://github.com/saikumarreddys/Web-Mobile-Programming/tree/master/WebLab2

