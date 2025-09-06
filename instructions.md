A1: Assessment Brief
Backend data service

Overview
The modern web is built upon data and backend services, from simple, single page applications to enterprises systems. For frontend development to be of any significant value, it needs to communicate with a backend data service which handles the storing and serving of data.

This assessment is the first step of three in building a full stack website application, of which you will complete in the final assessment. Your website application must focus on a chosen subject matter of your choice, but must incorporate two levels of user access. For example, a coffee ordering app would consist of two levels of user access, the first being the customer who places the order for their coffee, and second being the barista who receives and makes the order.

In this assessment, you are tasked to build a backend data service API which serves user data and handles user authentication, i.e. matching user credentials (email and password) and providing an access token. Both these services form the minimum backend requirements necessary for any frontend application to function, that of which you’ll be building in assessment three.

The data service will be an API built using modern REST principles, providing all data in JSON format. The data service will connect to a MongoDB database containing 1 collection for storing user data. For authentication, you’ll need to use JSON Web Tokens (JWT) to generate and validate the access token, and password encryption to ensure all passwords stored in the database are secure.

Please note you are only required to build a backend data service in this assessment, thus no frontend website or visual design will be required for this assessment. 

Functionality
The backend data service needs to be built using Node JS and Express for the API, and MongoDB for database storage. Your API will consist of two endpoints:

1.	mydomain.com/user –handles all user related requests
2.	mydomain.com/auth – handles all authentication related requests

User Endpoint 
The API must provide the following CRUD (Create, Read, Update and Delete) functionality for user requests: 

•	Get all users [GET Method]
•	Create new user [POST method]
•	Get single user (by id) [GET Method]
•	Update user (by id) [PUT Method]
•	Delete user (by id) [DELETE Method]

Auth Endpoint
The API must provide the following functionality for handling authentication:
•	Sign in [POST Method]:
o	Match user credentials (email and password) from database, including decryption of stored password
o	Generating JSON web token (JWT) as an access token and sending back in response
•	Validate [GET Method]:
o	Verifying a JSON web token (JWT) validation, and providing decrypted token data in response

API Responses & Error Handling
All API responses must be sent as JSON format along with the correct HTTP status code. Furthermore all errors must be correctly handled, with both console logging on the backend, and by providing user friendly error messages in the JSON response.

User Data
The following fields/properties must be present for each user document in the users collection:
•	_id (auto generated)
•	firstName (type: String)
•	lastName (type: String)
•	email (type: String)
•	password (type: String)
•	bio (type: String)
•	accessLevel (type: Number)

Making API requests with Postman
Your API will be tested by the tutor using Postman - a free application for making API requests (without the need for a frontend website). For more information visit: https://www.postman.com/ .

Documentation
You will need to ensure all major code blocks are accompanied with a code comment block above, as documentation is an important aspect being a professional web developer. The comment needs to explain the basics of what the code is doing, both as an aid for yourself when you revisit the code at a later date, and for your tutor.

MongoDB Database Hosting
You will need to host your MongoDB database online which is separate to your NODE JS backend. Students are welcome to use a MongoDB host of their choice, however it is highly recommended to use the service MongoDB Atlas - https://www.mongodb.com/cloud/atlas which offers a free cluster and is easiest to use.

Subject Matter
Although you’ll be choosing a subject matter for your final application in assessment three, at this stage you will not need to choose the subject matter. This is because the backend functionality is purely just for accessing and managing users and handling authentication which is universal, regardless of your chosen subject matter.

Video Screen Capture of run-through
You are required to record a screen capture video, giving a walkthrough of all your project files, giving explanations for each block of code. This is to be recorded with audio, and to be no longer than 10mins. Below are some tutorials on how to video screen capture on both Windows and Mac OS, as well as free app to compress your video files, as raw screen captures are often very large.
•	Windows - https://www.youtube.com/watch?v=mVJsm_000c0 
•	Mac OS - https://www.youtube.com/watch?v=qwkW9hk1Brk 
•	Handbrake (video compressor) - https://handbrake.en.softonic.com/ 

Minimum Requirements
The student needs to ensure the following minimum requirements are met before assessment submission:

•	Server built using Node JS, Express and NPM (node package manager)
•	Mongo DB used as Database service
•	Mongoose used for database object modelling
•	JWT as access token provider
•	User collection must be setup as a Model with a Schema using Mongoose
•	Minimum of 10 users in the database collection
•	User documents contain minimum fields/properties (see above: Functionality > User Data)
•	All CRUD functionality is working as (see above: Functionality > User Endpoint)
•	Video screen capture video provided with audio, and no longer than 10mins


What, Where and When to Submit
Students must submit their assessment on Blackboard by the due date specified in the Unit Outline.

What to submit
Students need to submit the following in one ZIP file:
•	backend.zip – this is a zipped version of your backend project folder containing all your Node JS code.
•	VideoScreenCast.mp4 – Video screencast of project run-through with audio

