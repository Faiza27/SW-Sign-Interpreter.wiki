# Software Requirements Specification for Bengali Sign Language Interpreter 
###  Prepared By - 

Faiza Feroz (298) <br>
Neelima Monjusha Preeti (297)  <br>
Sushmoy Barua Rahul (337)  <br>
Fariha Akter Promi (293)  <br>
Nazma Sarker (294)  <br>


**Jahanagirnagar University**  <br>
**Software Engineering (CSE - 355)**  <br>
**10 March, 2021**  <br>

## Chapter 1

# Introduction

This document is a Software Requirement Specification of Bengali Sign Language Interpreter application using CNN and TensorFlow. Through this document, we are going to provide all specifications, classes, and functionalities as well as what our resultant application will provide. This document will provide specifications of the external interface which will be with end-users, performance features, attributes, that is if our application is portable, maintainability, design constraints on implementation, input-output specifications, implementation language as well as output expectations.

### 1.1  Purpose
The aim of this document is to specify the features, requirements of the final product, specifications, and the interface of BSL using TensorFlow. It will explain the scenario of the desired project and necessary steps in order to succeed in the task. To do this throughout the document, overall description of the project, the definition of the problem that this project presents a solution, and definitions and abbreviations that are relevant to the project will be provided. The preparation of this SRS will help consider all of the requirements before design begins and reduce later redesign, recording, and retesting. If there will be any change in the functional requirements or design constraints part, these changes will be stated by giving reference to this SRS in the following documents.


### 1.2  Intended Audience

The project manager, developers, and testers will have the access throughout the whole document. Sales and marketing team will only have the access of Introduction and Overall Description part.

### 1.3  Intended Use

Project manager will overview the document and ensure that all the functional requirements meet user need properly and user can user the intended product smoothly, PM will also discuss about functional requirements with developers and testers to ensure that all possible criteria and dependencies are cleared. Developers will follow the requirements and develop the project while testers will write test cases based on the requirements. Then after the development process, tester will test and make sure all those criteria are fulfilled.  

### 1.4  Product Scope

The project which is going to be presented in this document is called Bengali Sign Language Interpreter. This application is planned to be used by hearing and speech impaired people in order to ease their life and express themselves to the rest of the world, and also government offices that should serve all of its citizens equally,private companies that want to reach and serve hearing and speech impaired people as well, organisations which aims to help hearing and speech-disordered people. The application will work as the person whose gestures to be recognised (called “user” here after) stand in front of the device(here web application). For system to specify the special points on the body, the user should stand in a certain position in order to track his/her body.After tracking the user’s body, system is ready to use.It will provide an output of what it sees in front of its camera in the form of the hand movements mainly on the body. The project will use the output come from using TensorFlow and will match them with the pre-defined gestures.In order to define gestures, we will use TensorFlow again, and store the output of each gesture to a database.After this when a user performs a gesture, the program will try to determine and match it with a pre-defined gesture.If successful , it will give the meaning of the gesture in text format or audio version as user chooses.Again if user types text or inputs audio by selecting an avatar output will be converted into Bengali sign language and avatar will show the output as sign language. In this project it is aimed to interpret Bengali Sign Language and translate it into a text/audio in Bengali only. Other languages will neither be considered as input language nor as output language. Obviously, our program will have some limitations like gestures based on finger movements, so the program will not cover abstract words of BSL. For the beginning the program will recognise only 10 gestures pre-defined. Yet, it will be possible to define more gestures once it is proved that the program works well enough. The program will work on PC environment mainly.

### 1.5  Risk Definition

If model is not trained properly with database could predict wrong words which will create miscommunication that will create fatality in all communication sectors between speech impaired people and able/normal people. Database should contain clear words and vocabulary . Without clarity words could be misinterpreted.

## Chapter 2

# Overall Description

### 2.1  User Classes and Characteristics

This application will be used by 2 categories of users. The users are speech and hearing-impaired people and normal human beings.The user, speech and hearing-impaired person, is required to know Bengali sign language. Normal user must know Bengali language. Both users have to know basic functions of a smartphone specifically operating camera and microphone.

### 2.2  User Needs

The user, speech and hearing-impaired person, wants to communicate with a normal person without any help of a human interpreter and vice-versa.The speech and hearing impaired user wants to convert an audio recording to sign gestures. The user may also want to learn Bengali sign language or look up the meaning of a sign gesture really quickly.

### 2.3  Operating Environment

1.The system will be a hybrid app that will be available in both android and iOS. <br>
2.We will use TensorFlow 2.0 which requires python version 3.5-3.7 supported in a 64-bit system. <br>
3.Windows operating system requires more than windows 7 and for Linux Ubuntu 16.04 or later. <br>

### 2.4  Constraints & Assumptions

**1.  A Standard Language:** Every area in Bangladesh has a unique use of language.  Each region in Bangladesh has its own dialect. The process of using sound, pronunciation, expression differs from one to another. This will be a big challenge for us to overcome this complication, but for now, we are willing to focus on a standard version. <br><br>
**2. Front-line User:** Our system is equally compatible for a normal person, but we are targeting speech &hearing impaired peoples as our primary users. <br><br>
**3. Completion time:** As this will be the first attempt to make a complete interpreting system, this will require quite a bit of time to complete this system. <br><br>
**4. Lack of sufficient light:** As per the system it is built on recognising the hand gestures of the user. So sufficient lighting is a must to have the correct interpretation. <br><br>
**5. Background Noise:** To communicate using audio messages, it is mandatory to have a quiet background. <br><br>
**6. Dependency on the third-party tool:** As per our feature of having an association with online meeting platforms like( Zoom, Google Meet) we are dependent on their input form for interpretation and connectivity issues for collaborating with us. <br><br>
**7. Distance from device to object** The user should stand between 1 to 1.5 meters away from the interface. The program will work on the PC environment mainly. <br><br>


## Chapter 3

# Requirements

### 3.1  Functional Requirements


### 3.1.1 Sign to Audio:
This feature will convert the recognised gesture into the textual meaning of the gesture and then convert it into audio and output the converted audio to the user.<br>

**3.1.1.1 Description and Priority**
System will recognise the appropriate movement of the hands and will search its database to match the movement with the pre-defined gestures. After matching system will add the meaning of the sign and parse it into audio format and output it in audio format.<br>

**3.1.1.2 Stimulus**<br>

**Data Flow:**<br>

**Normal Flow of Events:**<br>
1.User selects a voice personality.<br>
2.select sign input.<br>
3.select open camera option.<br>
4.select output as audio.<br>
5.User performs the movement.<br>
6.Gesture is recognised and has a match.<br>
7.Gesture is converted to a text file.<br>
8.Text is parsed and converted to audio.<br>
9.Audio is added to the file and outputs to user.<br>

**Alternative flow of the events:**<br>

1.Gesture could not be recognised due to background noise or standing out of device’s range.<br>
2.User gets a feedback explaining the correct position or existence of noise in the background.<br>
3.Connection lost . Try again Later.<br>

**3.1.1.3. Functional Requirements:**<br>

**REQ-1:** Performed movement must be a pre-defined movement in order to get the meaning of it as return value.<br>
**REQ-2:** User should be positioned 6 (1.8 m) to 8(2.4 m) feet away from the system.<br>
**REQ-3:** Background should be external noise free.<br>
**REQ-4:** Internet connection must be there .<br>

### 3.1.2. Audio to Sign:
This feature will convert audio into text and then into sign gesture and display the output gesture to the user.<br>

**3.1.2.1 Description and Priority**<br>

System will parse the audio and after converting into text,search database for pre-defined gesture. After matching system will add sign of the text and show the output.<br>

**3.1.2.2 Stimulus**<br>

**Data Flow:**<br>

**Normal Flow of Events:**<br>
1.User selects a avatar.<br>
2.User presses on microphone option as long as he/she speaks.<br>
3.Release microphone and speech is stored locally.<br>
4.Audio is converted to text.<br>
5.Dependency parser for analysing grammatical structure of the sentence and establishing relationship between words.<br>
6.Text has a match and recognises with pre-defined gesture.<br>
7.The gesture is added to the file and displayed to the user.<br>

**Alternative flow of the events:**<br>
1.Converted text does not have a match with any pre-defined gesture in the database.<br>
2.User gets a feedback to pronounce the sentence/word clearly or correct grammatical structure of sentence/-word.<br>
3.User gets a feedback to reduce noise from background .<br>

**3.1.2.3. Functional Requirements:**<br>
**REQ-1:** Converted text must be in the database to match with a pre-defined gesture.<br>
**REQ-2:** Text included in the database should be clear and concise and without ambiguity .<br>
**REQ-3:** Noise free background and as close as possible to microphone for getting a match with converted text from database.<br>



### 3.1.3 Sign to Text:

This feature will convert the recognised gesture into the textual meaning of the gesture and display the converted text to the user.<br>

**3.1.3.1 Description and Priority** <br>

System will recognise the appropriate movement of the hands and will search its database to match the movement with the pre-defined gestures. After matching system will add the meaning of the sign and show the output. <br>

**3.1.3.2 Stimulus** <br>

**Data Flow:** <br>

**Normal Flow of Events:** <br>
1.User selects a avatar. <br>
2.select sign input.<br>
3.select open camera option.<br>
4.select output as text.<br>
5.User performs the movement.<br>
6.Gesture is recognised and has a match.<br>
7.The text is added to the file and displayed to the user.<br>

**Alternative flow of the events:**<br>

1.Gesture could not be recognised due to background noise or standing out of device’s range.<br>
2.User gets a feedback explaining the correct position or existence of noise in the background.<br>
2.Connection lost . Try again Later.<br>

**3.1.3.3. Functional Requirements:**<br>

REQ-1:Performed movement must be a pre-defined movement in order to get the meaning of it as return value.<br>
REQ-2:User should be positioned 6 (1.8 m) to 8(2.4 m) feet away from the system.<br>
REQ-3:Internet connection must be there .<br>

### 3.1.4. Text to sign:

This feature will convert text into the sign gesture and display the output gesture to the user.<br>

**3.1.4.1 Description and Priority**<br>

System will parse the text and search database for pre-defined gesture .After matching system will add sign of the text and show the output.
<br>
**3.1.4.2 Stimulus**<br>

**Data Flow:**<br>

**Normal Flow of Events:**<br>
1.User selects a avatar.<br>
2.Writes text in text box.<br>
3.select open camera option.<br>
4.Text has a match and recognises with pre-defined gesture .<br>
5.The gesture is added to the file and displayed to the user.<br>

**Alternative flow of the events:**<br>
1.Text doesn’t have a match with any pre-defined gesture in the database.<br>
2.User gets a feedback explaining to change word or type synonyms of that sentence or word to match output.<br>

**3.1.4.3. Functional Requirements:**<br>

**REQ-1:** Inputted text must be in the database to match with a pre-defined gesture.<br>
**REQ-2:** Text included in the database should be clear and concise and without ambiguity .<br>
**REQ-3:** Internet connection must be there.<br>

### 3.1.5. Choose Avatar:

This feature will choose an avatar for the user to display the sign gestures.<br>

**3.1.5.1 Description and priority:**<br>

System will provide a few avatars e.g male, female, kid and after selecting the avatar the sign outputs will be shown according to the avatar.<br>

**3.1.5.2 Stimulus:**<br>

**Data flow**<br>

**Normal flow of events:**<br>

1.User clicks the option for choosing an avatar.<br>
2.User selects an avatar according to preference.<br>

**Alternative flow of the events:**<br>

There’s no alternative flow for this functionality.<br>

### 3.1.6. Voice personality:<br>

This feature will choose a voice personality for the user to output audio, converted from sign gestures.<br>

**3.1.6.1 Description and priority:**<br>

System will provide some voice personalities. After the user chooses their preferred voice personality, the audio output will be played with that voice.<br>

**3.1.6.2 Stimulus:**<br>

**Data flow:**<br>

**Normal flow of events:**<br>

1.User clicks option for choosing voice personality.<br>
2.User selects a voice personality according to preference. <br>

**Alternative flow of the events:**<br>
There’s no alternative flow for this functionality.<br>

### 3.1.7. Recording to sign:<br>

This feature will upload any audio recording of max 2 minutes with .mp3 or .wav file format to the cloud server of the application and show the sign output of the audio through avatar.<br>

**3.1.7.1 Description and priority:** <br>

System will detect the audio from the recording file and recognise the matched sign from database by searching. Then it will present the the associate sign one by one through the avatar.<br>

**3.1.7.2 Stimulus:**<br>

**Data flow:**<br>

**Normal flow of events:**<br>

1.User clicks the option for uploading any audio record.<br>
2.User selects option for Watch Now when the output it ready to show.<br>
3.User selects an avatar according to preference to watch the output.<br>

**Alternative flow of the events:**<br>

1.If any sign match for any word is not found then a pop up will show with a message that "Sign not found for audio".<br>
2.If the recording is not uploaded to the cloud then an error message will show ""Error occurred with uploading file, please try again".<br>

**3.1.7.3. Functional Requirements:**<br>
**REQ-1:** Internet connection must be there.<br>
**REQ-2:** Audio to sign feature must be done to initiate this feature.<br>

### 3.1.8. Reload:<br>

This feature will show the sign output again which was just shown on display.<br>

**3.1.8.1 Description and priority:**<br>

System will store every sign output as cache and delete the second last sign every time after the last sign encounters. Then it will show the stored sign using the avatar.<br>

**3.1.8.2 Stimulus:**

**Data flow:**

**Normal flow of events:**<br>
1.User clicks the option for reload on the display.<br>
2.User sees the previous sign through the selected avatar.<br>

**Alternative flow of the events:**<br>
1.If the system can’t store the sign then an error message will show "Failed to reload. Please input again."<br>
2.If the sign output isn’t produced then an error message will show "Couldn’t find match. Please try again."<br>

**3.1.8.3. Functional Requirements:**<br>

**REQ-1:** Sign output must be produced.<br>
**REQ-2:** Showing though avatar must be functional.<br>

### 3.1.9. Association:

This feature will collaborate with third-party communication tools like (Zoom, Google Meet) by which interpretation can be done at online conferences and meet-ups.<br>

**3.1.9.1 Description and priority:**<br>

The system will take audio as input from the speaker and will convert it into the sign and represent it through avatar to the end-user(speech & hearing impaired person) and vice versa when an impaired person is on speaker mode.<br>

**3.1.9.2 Stimulus:**<br>

**Data flow:**<br>

**Normal flow of events:**<br>

1.As soon as the user opens a third-party meeting software, he will be asked for confirming the access of the interpreter.<br>
2.After confirmation the system will be ready for accepting audio inputs from third party tools.<br>
3.User will be asked to select an avatar or stay with the default one.<br>
4.Audio will be parsed into list of text and checked for validation.<br>
5.User selects open camera option.<br>
6.And accordingly selects output as sign option.<br>
7.Valid texts will be visually demonstrated by the selected avatar.<br>

**Alternative flow of the events:**<br>
1.Connection error will be popped up in case system fails to connect.<br>

**3.1.9.3. Functional Requirements:**<br>

**REQ-1:** Inputted text must be in the database to match with a pre-defined dataset.<br>
**REQ-2:** User must have internet connectivity.<br>

### 3.1.10. Sign Dictionary:

This feature will show a visual representation of the text given by the user by recognising text.<br>

**3.1.10.1 Description and priority:**<br>

The system will take input as a valid text and compare it with the internal dataset of sign language. If the match is found a pictorial display will be shown in the case of a single alphabet or number. In the case of a sentence, a visual demonstration will guide the user.
<br>

**3.1.10.2 Stimulus:**<br>

**Data flow:**<br>

**Normal flow of events:**<br>

1.The user selects a preferred avatar or continues with the default one.<br>
2.The user selects the dictionary option from the menu-bar.<br>
3.Then the user gets redirected to the dictionary interface that asks for input from the user.<br>
4.The system accepts the user input and checks the validity.<br>
5.Successful validation brings a pictorial or visual demonstration of that input in sign language.<br>

**Alternative flow of the events:**<br>

1.User input doesn’t match with dictionary database, shows a pop up of "no match found". <br>
2.User gets a list of similar words as a suggestion of the following input. <br>

**3.1.10.3. Functional Requirements:**<br>
**REQ-1:** Inputted text must be in the database to match with a pre-defined dataset.<br>
**REQ-2:** User must have an internet connection. <br> 

### 3.2  Non Functional Requirements:<br>
### 3.2.1 Performance Requirements:<br>
1. The system must translate sign to text/audio and vice-versa with at least 98\% accuracy.<br>
2. The system should complete the required conversion in real-time. <br>

### 3.2.2 Design Requirements: <br>
For the time being, we will use TensorFlow to control the input stream and the python programming language in the Visual Studio will be used with several additional libraries and CNN for neural network implementation. Software architecture will be based on real-time continuous gesture recognition methods. However these are not strictly decided constraints, there will be some changes in the training model and SDK or programming language, etc. Any alteration that we made in the design constraints will be mentioned in the following documents.

### 3.2.3 Error Handling: <br>
1. Invalid input will provide a pop-up of "Please enter valid input" to the user.
2. "Can't recognise hand" will show up if the user tries to use the system in absence of light.
3. Absence of required functionality (Ex: trying to get sign output without selecting an avatar, using audio before allowing the system to access the microphone, etc) will be shown in asterisk.
4. Database will use sharding to be redundant to prevent loss of data.
5. Backups of the databases should be done accordingly with the expansion of signs. <br>

### 3.2.4 Interface requirement:
### 1. User interface requirement:<br>
- Front-end software: React <br>
- Back-end software: Node js, Django <br>
- Databases software:  AWS, Google cloud <br>
### 2. Hardware interface requirement:<br>
-  This will be a hybrid app, the software will be compatible with android, mac and windows operating system, so compatible devices are Android smartphones, Iphone, windows tablets and pc.  <br>
-  Mobile camera & mobile microphone with speaker, desktop external camera and microphone with speaker will be required to use this software.<br>

### 3. External interface requirement:<br>
Here the first external requirement is a cloud database. The database will accept sign and validate with the predefined signs. Second requirement is specific associated third party software like Zoom, Google Meet.<br>

### 3.2.5 Safety Requirements: <br>
1. System must have a secure database.
2. Only the developer can modify or edit, delete the database. Users don't have access to modify them.
3. The conversion which took place with the user, can't be decoded by an outside third party.<br>
4. For third-party association integrating those apps with sign language converter , all user informations should be safe and not shared with any other apps

## Appendices

# Appendix A
# Glossary

**AWS** - Amazon Web Service

**BSL** - Bangla Sign Language

**CNN** - Convolutional Neural Network

**Dataset** - A collection of data with a defined structure.

**Hybrid App** - A hybrid app is a software application that combines elements of both native apps and web applications. Hybrid apps are essentially web apps that have been put in a native app shell. Once they are downloaded from an app store and installed locally, the shell is able to connect to whatever capabilities the mobile platform provides through a browser that’s embedded in the app. The browser and its plug-ins run on the back end and are invisible to the end user.

**iOS** - iPhone Operating System.

**PM** - Project Manager

**Sharding** - Sharding is a method of splitting and storing a single logical dataset in multiple databases.

**SRS** - Software Requirement Specification.

**TensorFlow** - TensorFlow is Google's open source AI framework for machine learning and high performance numerical computation and also a Python library which supports many classification and regression algorithms, and more generally, deep learning and neural networks.


[SRS_Sign_Language_Interpreter](https://github.com/Faiza27/SW-Sign-Interpreter/blob/main/SRS_Sign_Language_Interpreter.pdf)