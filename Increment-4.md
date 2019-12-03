                                               Project Increment 4
                                            AI Chat-based Survey System


### **Team ID:** 5

### **Team Name:** Unico 

### **Team Member 1:**

Name: Nagababu Chilukuri

Mail Id: ncg4q@mail.umkc.edu

Class Id: 4

### **Contribution :** 
Created a Sentiment analysis model and Implemented a Restful API and deployed in the Heroku Platform. 

### **Team Member 2:**

Name: Roshna Toke 

Mail Id: rmtcxk@mail.umkc.edu

Class Id: 26

### **Contribution:**

Implemented the dashboard application components and created services to store the details in the database.

### **Team member 3:**

Name: Sahithya Gadde 

Class ID: 6

Mail ID: sg227@mail.umkc.edu

### **Contribution :** 

Created Backend Services for dashboard application. Started implementing storing question sets to the database.

### **Team member 4:**

Name: Bharani Yellanki

Class ID: 27

Mail ID: byrq7@mail.umkc.edu

### **Contribution:**

Implementing Audio recording for chat-bot application, Started implementing storing of text and audio files in the database.


## **Objective:** 

The main objective of this project is to create an AI-driven feedback tool. Collecting responses from the users is the most important touchpoint for most of the companies. And recent survey results also predict that most of the users prefer conversational experience is far better than traditional survey experiences. By using this conversational interface an organization can interact with its customers more effectively and get to know about their opinions and what they want. Conducting this kind of surveys frequently helps the organization to grow.

## **Procedure:** 
In this project we are developing a chatbot that interacts with the users, ask’s them questions and gets back responses either in the form of audio or text messages. Now the responses which are received from the survey through the chatbot are analyzed using sentimental analysis. These responses are classified into three types: Positive, Negative and Neutral and the statistics corresponding to the responses received are displayed on the dashboard. 

In the web application which we are creating have three admins. They are:
1. Global Admin
2. Organization Admin 
3. Users 

**Global Admin:** The Global admin is the one who has access to everything. He can create new organizations, assign organization admins and assign roles to users.

**Organization Admin:** The organization admin can create/assign users to the organization, new question sets and assign them to the organization. 

**Users:** Users are the ones who will start the survey based on the question sets and these are the ones who forward the links to the students, workers, customers, etc., based on the type of organization. 

The results of the survey shown in the dashboard can be accessed by both users and organization admin so that they can take necessary measures to improve. The Credentials of the users, Question sets, responses from the survey (both text and audio), Details of the organization and users are stored in the Database.

Design of Features:

## **UML Class Diagram:**

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/casediagram.png)

## **UML Use-Case Diagram:**

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/Untitled%20Document.png)

## **Implementation:** 

1).In this project, we are using **MEAN Stack** for building the dynamic web application and a chatbot which asks questions dynamically based on the responses given by the end-user who is taking the survey. MEAN is a full-stack JavaScript framework that is used to develop applications. 
The technologies used in this framework are
 
 * MongoDB
 * Express JS
 * Angular JS 
 * Node JS

Mongo DB is the Database and Express JS and Node JS are Server-Side Scripting Languages whereas, angular JS is Client-Side Scripting Language. A chatbot asks questions dynamically based on the responses given by the end-user who is taking the survey. 

2). And the responses received from the end-user are analyzed by using different **machine learning algorithms** for Collecting the features, filtering the features with high priority and then determining the emotion of the end-user i.e, positive, negative or neutral. 


## **Web Application:**

### **1. Registration Page:**

This is the screenshot of the registration page. The user must sign up before one can log in to the application and all the fields on this registration page are mandatory. One cannot sign up without entering the details. We have also included some validations like both password and confirm password are same, check all the fields are filled up after the user clicks to sign up and it also checks if the email is already stored in the database. If the email ID is already stored in the database then it prompts that user already exists. 

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/1.png)

The details entered by the user in the registration page are now stored in MongoDB. This is the screenshot of the details of the user stored in MongoDB.

![](https://user-images.githubusercontent.com/39362921/67731859-8ebbef00-f9c7-11e9-82f9-f8233155aa2b.png)

### **2. Login Page:**

This is the screenshot of the login page. Here as the user enters his/her details it will check automatically if the credentials match with any of the users who have registered and if it matches it navigates to the home page. If the credentials do not match then it prompts that username or password is wrong.

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/3.png)
 
This is the screenshot of the console which indicates that the database is connected to the application, the details entered by the user are being saved in the database and the user is successfully logged in by entering valid credentials. Here, it also checks the user type i.e, if the user enters credentials belonging to an Organization Admin then it navigates to the home page of Organization Admin.

![](https://user-images.githubusercontent.com/39362921/67731846-895ea480-f9c7-11e9-9083-2a747ad92d86.png)

### **3. Forgot Password:**

If the user forgets his/her password, then by clicking the forgot password button he will be navigated to this page. Here as the user enters his email and clicks send email then an email with a new password will be sent to the users' accounts.

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/2.png)

### **4. DashBoard:**

This is the screenshot of the global admin page. Here the global admin can add, view, modify and delete organizations.
 
![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/4.png)

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/5.png)

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/6.png)

![](https://user-images.githubusercontent.com/39362921/69302856-99416100-0be0-11ea-82b3-b3e3658ba0ce.png)

![](https://user-images.githubusercontent.com/39362921/69303115-5df36200-0be1-11ea-9415-abb3d24b17a3.png)


>### **To Delete, User needs to select Organization Name**


![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/7.png) 


> 5.If the user is an organization admin

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/8.png)
 

**This is the home page of an organization admin. He/she can also view the results of the surveys created by the users.**
 

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/9.png)

 

> **Here he/she(admin) can add, view, delete and modify users.**


![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/10.png)
 


> **Here Organization Admin can delete professor data of particular Organization.**


![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/11.png)
 
**And this admin can add, view, modify and delete question sets. This is the screenshot of the web page where the admin can add question sets.**

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/12.png)

### Displaying the question Sets.

![](https://user-images.githubusercontent.com/39362921/69303188-9f840d00-0be1-11ea-855b-22a389e97adf.png)

![](https://user-images.githubusercontent.com/39362921/69303191-a3b02a80-0be1-11ea-9b02-c6d2bb9573e9.png)

### Retrieving and displaying the stored details frRetrievingom database.

![](https://user-images.githubusercontent.com/39362921/69303206-add22900-0be1-11ea-8edc-02657c25e447.png)

![](https://user-images.githubusercontent.com/39362921/69303221-c17d8f80-0be1-11ea-8d68-4bb191d0b1bf.png)
## **6. User:**
 
  This is the Home Page of the user where he/she can select one of the questions sets that are available and the user can also see the results of the survey in the user’s dashboard.
 
As the User(Professor) selects the question set and specifies the E-mail id of the students and clicks the send button then the link using which a student can connect to the chatbot to take the survey will be sent to their respective Mail ID’s.
 
![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/14.png)

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/SecondIncrement/Documentation/15.png)

This is the screenshot of the mail sent to the users which contain the URL of the chatbot so that the user can give feedback

![](https://user-images.githubusercontent.com/39362921/67731878-9e3b3800-f9c7-11e9-95e0-34e7725e2ec8.png)

## **7. Email template for student:**
The student will get an email for the respective professor’s evaluation in the below format.
After clicking on the link student will connect to Chatbot.

![](https://user-images.githubusercontent.com/39362921/69303779-db1fd680-0be3-11ea-8af6-80f03788b0f8.png))

## **8. Dashboard graph:**
Here we are showing a graph according to per evaluation.

![](https://user-images.githubusercontent.com/39362921/69303787-e4a93e80-0be3-11ea-8ce0-9cd537525577.png)

On the ‘x’ axis we are showing the professor’s evaluation set and on the ‘y’ axis we are showing count of student responses for professor’s evaluation.
Suppose there are 7 students and the professor has asked only 2 questions then the total count of responses should be 14. Thus, we have 7 positive responses, 5 Negative and 2 Neutral responses.

![](https://user-images.githubusercontent.com/39362921/69303796-ec68e300-0be3-11ea-802b-048f93aa973c.png)

![](https://user-images.githubusercontent.com/39362921/69303804-f4288780-0be3-11ea-97dc-4c9dd2feda60.png)

![](https://user-images.githubusercontent.com/39362921/69303812-fb4f9580-0be3-11ea-973d-c8ed9c455483.png)

If professor wants to send same questions which he has sent for previous evaluation set then he can select from drop down. (drop down is editable)
![](https://user-images.githubusercontent.com/54335412/70022860-49a55280-155b-11ea-9c62-481465fcf93d.jpeg)

After selecting existing set, all the questions for that evaluation in database getting added in table, then professor just need to add email id’s and send email to them.
![](https://user-images.githubusercontent.com/54335412/70022861-49a55280-155b-11ea-88f3-7a4ee4382069.jpeg)


In Dashboard part, we are sending responses to model through API from chatbot while saving responses in database. On load of professor page we are retrieving data from database, which are nothing but the probabilities of (positive/negative/neutral) responses.
![](https://user-images.githubusercontent.com/54335412/70022862-49a55280-155b-11ea-962b-c7262d80fe21.jpeg)

## **Deployment of Chat-Bot:**

### **ChatBot:**

The objective is to implement a conversational Chatbot that enquires with the student about feedback for a specific professor. The professor has the power over which questions to be asked, which can be set in their profile.  The responses are recorded and stored. 

![image](https://user-images.githubusercontent.com/15259752/67735525-684f8100-f9d2-11e9-9fa4-bb1afe3b3c52.png)

After a response is entered, the next question is asked. 

![image](https://user-images.githubusercontent.com/15259752/67735569-8b7a3080-f9d2-11e9-8e11-4d0458b755a0.png)


![image](https://user-images.githubusercontent.com/15259752/67735576-9339d500-f9d2-11e9-8c42-b15d84434346.png)

The responses can either be text or audio. The microphone needs to be enabled to record the audio. 
GetUserMedia() Method is used to record the responses using the microphone from the device. Upon clicking on the start recording button, the microphone gets enabled and the audio starts recording. Upon clicking on the stop recording button, the recording stops and the audio file is ready for preview. 
When clicked on StartRecording:

![image](https://user-images.githubusercontent.com/15259752/67735580-97fe8900-f9d2-11e9-8696-d2c47e771904.png)

> When clicked on stop-recording:

![image](https://user-images.githubusercontent.com/15259752/67735588-9d5bd380-f9d2-11e9-8220-fa04f09b4d76.png)

The feedback given by the students is recorded and saved in MongoDB through an Nodejs API.
![](https://user-images.githubusercontent.com/54335412/70023829-2def7b80-155e-11ea-974d-66d7292d9b6b.jpeg)

## **Sentiment Analysis:**

 ### **Approach:**

In this sentiment Analysis part, User gives data to the chatbot, then chatbot saves data to a database which is then retrieved to model either data is in audio/text format. The model predicts the user data into 3 emotions like Positive, Negative and Neutral and results are sent back to the dashboard which is created to show the trends of all the users.

### **Introduction:**
  The dataset used for audio emotion detection is the RAVDESS dataset, here are the following details.



![](https://user-images.githubusercontent.com/15259752/67731660-faea2300-f9c6-11e9-9cfb-0823574026fc.png)

>This is the distribution of data.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 16 02 PM" src="https://user-images.githubusercontent.com/15259752/67732161-7bf5ea00-f9c8-11e9-81c5-60b90ff3aa69.png">

Here for learning the dataset, First audio files are converted into spectrograms images(which is a visualizing the change of a nonstationary signal’s frequency content over time. And then converted images split into train, test, Val and applied VGG16 model, which is a pre-trained model to extract features and then created a neural network model for classification.
 
<img width="1037" alt="Screen Shot 2019-10-28 at 9 16 28 PM" src="https://user-images.githubusercontent.com/15259752/67732169-7f897100-f9c8-11e9-83e2-c35574f4b04c.png">

Here, this model gives a test accuracy of around 76% with basic pre-processing of audio data.

![](https://user-images.githubusercontent.com/15259752/67731663-fd4c7d00-f9c6-11e9-89eb-5d46324b1509.png)

This is one of the test sample predictions for the trained model.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 17 41 PM" src="https://user-images.githubusercontent.com/15259752/67732176-82846180-f9c8-11e9-9c17-eddee7ff5d04.png">

Finally, This is another pre-processing technique for data-augmentation, which is masing the spectrogram image by either time masking or frequency masking.

<img width="1037" alt="Screen Shot 2019-10-28 at 9 17 55 PM" src="https://user-images.githubusercontent.com/15259752/67732182-84e6bb80-f9c8-11e9-8728-7f4cfc8e5b3a.png">

### Deployment of Sentiment Analysis Flask app into Heroku.

![](https://user-images.githubusercontent.com/15259752/69303792-ea9f1f80-0be3-11ea-9272-0ca396389ca3.png)

### This is the predicted result obtained through the deployed app.

![](https://user-images.githubusercontent.com/54335412/70023640-b4578d80-155d-11ea-8f7b-ffa313cccedc.jpeg)

![](https://user-images.githubusercontent.com/54335412/70023641-b4578d80-155d-11ea-83b1-24b248ee758a.jpeg)


## **Project Management:**

![](https://github.com/bharaniy/-AIChatBasedSurveySystem/blob/master/Documentation/Screen%20Shot%202019-10-07%20at%2010.36.40%20PM.png)

## **Implementation Status Report:**

Work Completed: We have created a web application with a login page, registration page, and different web pages for Organization Admin, Global Admin, and User. So, that by validating the credentials entered by the user, based on the user type it navigates to Home Page of Organization Admin or Global Admin or User. The details entered by the user while registering are stored in MongoDB and while logging in it checks if the credentials entered by the user are correct by comparing with the details stored in MongoDB.Adding question sets by organization admin which is saved in the database. Implemented the audio part for the chat-bot application. Deployed the Sentiment Analysis model and created API and deployed the model in the Heroku.

Work to be Completed: We have to display sentimental analysis results on the dashboard. Deploying the audio emotion model and have to create API. The model has to be deployed in the Heroku.



 