<p align="center">
<img src="https://i.hizliresim.com/9mvZn5.png">
</p>
 <h1 align="center">ÇANKAYA UNIVERSITY FACULTY OF ENGINEERING COMPUTER ENGINEERING DEPARTMENT</h1>
<h2 align="center">Development of a Karaoke Application for Language Learning</h2>
<h2 align="center">CENG 408</h2>
<p align="center">
<b align="center">Innovative System Design and Development II</b>
<\p>

<p align="center">
<b align="center">Mehmet Ali Bekereci      Ege Naz ALARSLAN      Tolga KARAMAN</b><br>
<\p>
<p align="center">
<b align="center">{c1311009, c1311002, c1111029}@student.cankaya.edu.tr</b><br>
<\p>
<p align="center">
<b align="center">Advisor: Assist. Prof. Dr. Nurdan SARAN</b><br>
<\p>

<br/>

# 1.	INTRODUCTION
## Version Control
|Version No|	Description of Changes|	Date|
|---|---|---|
|1.0|	First Version	|Dec 12, 2017|
|1.1|	Second Version|	March 13, 2018|

## Overview
The use case of “Development of a Karaoke Application for Language Learning”’ system users namely participant and admin which had been determined in SRS document will be tested.

## Scope
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

## Terminology

|Acronym|	Definition|
|---|---|
|KM|	Karaoke Mode|
|GUI|	Graphical User Interface|


# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
## Karaoke Mode (KM)
This part contains explanation of test cases and test plans of Karaoke Mode which includes speech recognition process, environmental factors that affect the recorded voice and, speech-to-text process by participant. Participants will choose a song from the list provided by software, and they will sing the song to the microphone while listening the instrumental background sound from headphone. System will record the sound come from microphone and perform the speech recognition process on to the recorded sound. After that, recognized speech from application will translate into the text. Testing of the stated requirements will occur in this document. 
## Graphical User Interface (GUI)
Graphical user interface components are used in this project. This part contains several different parts which are Main Menu, Login Page, and Lyric Animation and Display includes sub-parts itself also. Graphical user interface part includes testing of the function of GUI components that contains quality and reliability of the lyric animations, panels and button, etc.

# 3.	ITEM PASS/FAIL CRITERIA
## Exit Criteria
* 	100% of the test cases are executed
* 	89% of the test cases passed
* 	All High and Medium Priority test cases passed

# 4.	REFERENCES
* [1] 	SRS_V2.0, March 13, 2018 
* [2] 	SDD_V2.0, March 13, 2018

 
# 5.	TEST DESIGN SPECIFICATIONS
## 5.1 Karaoke Mode (KM)
### 5.1.1 Sub features to be tested
#### 5.1.1.1	Select Song (KM.SLCT_SNG)
After user enters to application, s/he can select song for singing.
#### 5.1.1.2	Sing Song (KM.SNG_SNG)
After user select a song, karaoke will be started, and user shall sing a song. 

### 5.1.2 Test Cases

|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|KM.SLCT_SNG.01|	3.2.1|	L|	After selected "Sing Song" choice, graphical user interface of karaoke mode of song will be displayed.|
|KM.SNG_SNG.01|	3.2.1	|H|	If the words in the file with the extension .gram that the Sphinx library will hold the lyrics of the songs and the words that user said in the song are exactly same, speech recognizing will controlled.|
|KM.SNG_SNG.02|	3.2.1	|H|	If the words in the file with the extension .gram that the Sphinx library will hold the lyrics of the songs and the words that user said in the song are same but user also said that extra words, speech recognizing will controlled.|
|KM.SNG_SNG.03|	3.2.1	|H|	If the words in the file with the extension .gram that the Sphinx library will hold the lyrics of the songs and the words that user said in the song less than file with the extension .gram, speech recognizing will controlled.|
|KM.SNG_SNG.04|	3.2.1	|H|	If the words in the file with the extension .gram that the Sphinx library will hold the lyrics of the songs and the words that user said in the song differen from each other, speech recognizing will controlled.|
|KM.SNG_SNG.05|	3.2.1|	M|	The words in the file with the extension .gram that the Sphinx library will hold the lyrics of the songs and the words that user said in the song will it match or not, if there are some environmental factors.|
## 5.2 	Graphical User Interface (GUI)
### 5.2.1 Sub features to be tested
#### 5.2.1.1	Login Button (GUI.S_LGN_BTN)
The user can write the information correctly and log in to the system.
#### 5.2.1.2	Add Songs Button in Admin  (GUI.ADDSONG_BTN)
This is done only with admin login. Admin performs this process by adding the song file to the system and the lyric files for that song.
#### 5.2.1.3	Accounts Button in Admin (GUI.ACC_BTN)
A new teacher was created to add users or family users. Only admin can use it.
#### 5.2.1.4	Logout Button in Admin (GUI.LOUT_BTN)
Admin can close the application with selecting “Logout” button.
#### 5.2.1.5	Add Teacher Button in Admin (GUI.ADDT)
New teacher user information is entered completely. The addition to the system is performed.
#### 5.2.1.6	Add Family Button in Admin (GUI.ADDF)
New family user information is entered completely. The addition to the system is performed.
#### 5.2.1.7	Previous Button in Teacher (GUI.PRE_BTN)
It is used to switch to the previous page. 
#### 5.2.1.8	Start Button (GUI.START_BTN)
Starts the karaoke application.
#### 5.2.1.9	View Score Table Button in Teacher (GUI.VIEW_BTN)
Opens a page where student can view their previous scores.
#### 5.2.1.10	Classes Display Button in Teacher (GUI.CDPLAY_BTN)
Provides to display class information.
#### 5.2.1.11	Add New Class Button in Teacher (GUI.ADDC_BTN)
Used to create a new class.
#### 5.2.1.12	Delete Class Button in Teacher (GUI.DLTC_BTN)
It is used to delete the class from the system.
#### 5.2.1.13	Update Button in Teacher (GUI.UPD_BTN)
It updates class information registered to the system.
#### 5.2.1.14	View Score Table Button in Family (GUI.VIEW_BTN)
Opens a page where people can view their previous scores.
#### 5.2.1.15	Add Person Button (GUI.ADD_BTN)
Used to add new participants. This button performs the same operation as the family user and the teacher user.
#### 5.2.1.16	Delete Button (GUI.DLT_BTN)
Deletes the selected contact information from the system. This button performs the same operation as the family user and the teacher user.
#### 5.2.1.17	Update Button (GUI.UPD_BTN)
Used to update contact information. This button performs the same operation as the family user and the teacher user.

### 5.2.2 Test Cases

|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.S_LGN_BTN|3.2.1	|H|Click on id and password will pull the server to send. It will enter when it returns correctly.|

#### Admin
|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.ADDSONG_BTN	|3.2.1|H|	Music and lyric files must be selected before the Add music button can be activated.|
|GUI.ACC_BTN|3.2.1|H|When it is clicked, the new teacher and family user will be directed to the insert page.|
|GUI.LOUT_BTN|||			It is used to logout the system.|


|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.ADDT|3.2.1|L|Name, surname, username and password are set and 'Add Teacher' button is clicked.|
|GUI.ADDF|3.2.1|L|Name, surname, username and password are set and 'Add Family User' button is clicked.|
|GUI.LOUT_BTN|||			It is used to logout the system.|
|GUI.Pre_BTN			  |||Used to return to the previous page.|

|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.START_BTN|3.2.1|M|Student and song are selected and karaoke is started.|
|GUI.VIEW_BTN|3.2.1|M|It is used to open the table showing the previous success of the student.|
|GUI.CDPLAY_BTN|3.2.1	|M|The classes and their information are displayed.|
|GUI.ADDC_BTN|3.2.1|M|Allows creation of a new class.|
|GUI.DLTC_BTN|3.2.1|M|Used to delete the desired class.|
|GUI.UPDC_BTN|3.2.1|M|Used to update the information of the desired class.|
|GUI.ADD_BTN|3.2.1	|M|Allows creation of a new student.|
|GUI.DLT_BTN|3.2.1|M|Used to delete the desired student.|
|GUI.UPD_BTN|3.2.1|M|Used to update the information of the desired student.|
 

|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.CDPLAY_BTN|3.2.2|L|First, a class should be selected from the table.|


|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.ADDC_BTN|3.2.2|L|Create a new class by entering class information.|


|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.DLTC_BTN|3.2.2|L|The selected class from the list is deleted from the system.|


|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.UPTC_BTN|3.2.2|L|	Changes and saves class information from the system.|



|TC ID|	Requirements|	Priority|	Scenario Description|
|---|---|---|---|
|GUI.START_BTN|3.2.2|L|Person and song are selected and karaoke is started.|
|GUI.VIEW_BTN|3.2.1|M|It is used to open the table showing the previous success of the person.|
|GUI.ADD_BTN|3.2.1|M|Add a new person.|
|GUI.DLT_BTN|3.2.1|M|The desired contact is deleted from the system.|
|GUI.UPD_BTN|3.2.1|M|The person's information can be changed from the system.|

# 6.	DETAILED TEST CASES
## 6.1 	KM.SLCT_SNG.01
|||
|---|---|
|TC_ID|	KM.SLCT_SNG.01|
|Purpose|	Select song for singing.|
|Requirements	|3.2.1|
|Priority|	Low|
|Estimated Time Needed|	1 Minute|
|Dependency|	User should be enter to application.|
|Setup|	There must be at least one song in the application.|
|Procedure|	[A01] Select song from list.|
|	|[V01] Karaoke will be started and graphical user interface that lyrics of the selected song, will appear on the screen.|
|Cleanup|	Go back to main page of application.|



## 6.2 	KM.SNG_SNG.01

|||
|---|---|
|TC_ID|	KM.SNG_SNG.01|
|Purpose|	To correct speech recognizing and match them words in file with .gram extension.|
|Requirements	|3.2.1|
|Priority	|High|
|Estimated Time Needed|	3 Minute|
|Dependency	|User must have selected a song.|
|Setup	|Lyrics of the song must be in the .gram extension file.|
|Procedure	|[A01] Lyrics of songs that hold in file with .gram extension and the words that user said in the song, are exactly same.|
||	[V01] Rate of singing correctly will display as a score. |
|Cleanup|	Close Karaoke mode.|

## 6.3 	KM.SNG_SNG.02

|||
|---|---|
|TC_ID|	KM.SNG_SNG.02|
|Purpose	|To correct speech recognizing and if these are to be more than words in the file with .gram extension, these words should not be score.|
|Requirements|	3.2.1|
|Priority|	High|
|Estimated Time Needed|	3 Minute|
|Dependency|	User must have selected a song.|
|Setup	|Lyrics of the song must be in the .gram extension file.|
|Procedure	|[A01] Lyrics of songs that hold in file with .gram extension and the words that user said in the song are same but user also said that extra words|
||	[V01] Rate of singing correctly will display as a score. |
|Cleanup	|Close Karaoke mode.|

## 6.4 	KM.SNG_SNG.03

|||
|---|---|
|TC_ID|	KM.SNG_SNG.03|
|Purpose	|To correct speech recognizing and if these are to be less than words in the file with .gram extension, these words should not be score.|
|Requirements|	3.2.1|
|Priority|	High|
|Estimated Time Needed|	3 Minute|
|Dependency|	User must have selected a song.|
|Setup|	Lyrics of the song must be in the .gram extension file.|
|Procedure|	[A01] Lyrics of songs that hold in file with .gram extension and the words that user said in the song less than file with the extension .gram|
||	[V01] Rate of singing correctly will display as a score. |
|Cleanup|	Close Karaoke mode.|

## 6.5 	KM.SNG_SNG.04

|||
|---|---|
|TC_ID|	KM.SNG_SNG.04|
|Purpose|	To correct speech recognizing and if these are to be different from words in the file with .gram extension, these words should not be score.|
|Requirements	|3.2.1|
|Priority	|High|
|Estimated Time Needed|	3 Minute|
|Dependency	|User must have selected a song.|
|Setup	|Lyrics of the song must be in the .gram extension file.|
|Procedure	|[A01] Lyrics of songs that hold in file with .gram extension and the words that user said in the song differen from each other.|
||	[V01] Rate of singing correctly will display as a score. |
|Cleanup|	Close Karaoke mode.|



## 6.6 	KM.SNG_SNG.05

|||
|---|---|
|TC_ID|	KM.SNG_SNG.05|
|Purpose|	Environmental factors should not affect speech recognition and score.|
|Requirements	|3.2.1|
|Priority|	High|
|Estimated Time Needed|	3 Minute|
|Dependency	|User must have selected a song.|
|Setup	|Lyrics of the song must be in the .gram extension file.|
|Procedure	|[A01] Lyrics of songs that hold in file with .gram extension and the words that user said in the song song will it match, in the case of there are some environmental factors.|
||	[V01] Rate of singing correctly will display as a score. |
|Cleanup	|Close Karaoke mode.|




## 6.7 	GUI.S_LGN_BTN

|||
|---|---|
|TC_ID|	GUI.S_LGN_BTN|
|Purpose|	Login to the system.|
|Requirements||	
|Priority|	High|
|Estimated Time Needed|	3 second|
|Dependency	||
|Setup|	The application should install on the computer.|
|Procedure|	[A01] Enter username correctly.|
||	[V01] Enter the password correctly.|
|Cleanup|	Go back to previous page.|

## 6.8 	GUI.ADDSONG_BTN

|||
|---|---|
|TC_ID|	GUI.ADDSONG_BTN|
|Purpose|	Adds a new song.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed|	1 Minutes|
|Dependency|	Selecting “Add” button which occurs in main menu.|
|Setup|	Login with admin user.|
|Procedure	|[A01] Select a song file.|
||	[V01] Select the text file where the lyrics are located.|
||[V01] Music and lyrics are recorded in the system.|
|Cleanup	|Go back to previous page.|
 

## 6.9 	GUI.ACC_BTN

|||
|---|---|
|TC_ID	|GUI.ACC_BTN|
|Purpose|	The new user opens the added page.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed|	3 Second|
|Dependency|	Selecting “Accounts” button which occurs in main menu.|
|Setup	|Login with admin user.|
|Procedure|	[A01] The username must be unique and must not contain any Turkish characters.|
||[A01] The password must be between 8 and 16 characters and must not contain any Turkish characters.|
||[V01] It redirects to the add new user page.|
|Cleanup|	Go back to previous page.|

## 6.10 	GUI.LOUT_BTN

|||
|---|---|
|TC_ID|	GUI.LOUT_BTN|
|Purpose|	To exit the system|
|Requirements||	
|Priority|	High|
|Estimated Time Needed|	3 Second|
|Dependency||	-
|Setup|	Access to the system should be done.|
|Procedure	|[A01] Go to login page.|
||[V01] Go to login page.|
|Cleanup|	Exit|
 

## 6.11 	GUI.ADDT_BTN

|||
|---|---|
|TC_ID|	GUI.ADDT_BTN|
|Purpose|	Adding a new teacher user|
|Requirements||	
|Priority|	High|
|Estimated Time Needed	|1 Minutes|
|Dependency|	-|
|Setup|	Login with admin user.|
|Procedure	|[A01] Enter teacher information.|
|	|[A02] The username must be unique and must not contain any Turkish characters.|
||	[A03] The password must be between 8 and 16 characters and must not contain any Turkish characters.|
||[V01] The new teacher user is added to the system.|
|Cleanup|	Go back to previous page.|

## 6.12 	GUI.ADDF_BTN

|||
|---|---|
|TC_ID	|GUI.ADDF_BTN.01|
|Purpose|	Adding a new Family user|
|Requirements||	
|Priority|	High|
|Estimated Time Needed|	1 Minutes|
|Dependency|	-|
|Setup|	Login with admin user.|
|Procedure|	[A01] Enter teacher information.|
||[A02] The username must be unique and must not contain any Turkish characters.|
||[A03] The password must be between 8 and 16 characters and must not contain any Turkish characters.|
||[V01] The new teacher user is added to the system.|
|Clean up|	Go back to previous page.|
 

## 6.13 	GUI.PRE_BTN

|||
|---|---|
|TC_ID|	GUI.PRE_BTN|
|Purpose|	Back to previous page|
|Requirements||	
|Priority|	Low|
|Estimated Time Needed|	3 Second|
|Dependency	|At least one page needs to be advanced.|
|Setup	|Access to the system should be provided.|
|Procedure|	[A01] Select “Previous” button.|
||[V01] It is redirected to the previous page.|
|Cleanup|	Go back to previous page.|

## 6.14 	GUI.START_BTN

|||
|---|---|
|TC_ID|	GUI.START_BTN|
|Purpose|	Launch karaoke|
|Requirements||	
|Priority|	High|
|Estimated Time Needed|	30 Second|
|Dependency	|-|
|Setup|	The karaoke should be started.|
|Procedure|	[A01] Select “Start” button.|
||[V01] Karaoke is started.|
|Cleanup|	Karaoke Screen|
 

## 6.15 	GUI.VIEW_BTN

|||
|---|---|
|TC_ID	|GUI.VIEW_BTN|
|Purpose|	Score chart display.|
|Requirements||	
|Priority|	Low|
|Estimated Time Needed	|30 Second|
|Dependency|	Karaoke must be terminated.The program should not be doing another process.|
|Setup	|Karaoke should be started and login with teacher user.|
|Procedure|	[A01] Select “Start” button.|
||[A02] Select “View Score Table” button.|
||[V01] The score table opens.|
|Cleanup|	Go back to previous page.|

## 6.16 	GUI.CDPLAY_BTN

|||
|---|---|
|TC_ID|	GUI.CDPLAY_BTN|
|Purpose	|Display the instruction panel.|
|Requirements|	See classroom knowledge|
|Priority|	Low|
|Estimated Time Needed|	30 Second|
|Dependency	|Must be at least 1 class registered in the system.|
|Setup	|  Must be entered with the teacher user.|
|Procedure	|[A01] Select “Classes Display” button.|
||[V01] Opens the class's information sheet.|
|Cleanup|	Go back to previous page.|
 

## 6.17 	GUI.ADDC_BTN

|||
|---|---|
|TC_ID|	GUI.ADDC_BTN|
|Purpose|	Adding a new class.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed|	1 Minutes|
|Dependency|	-|
|Setup|	Login with teacher user.|
|Procedure|	[A01] “ADD NEW CLASS” button should be visible.|
||[V01] Redirects to the class add page.|
|Cleanup	|Go back to previous page.|

## 6.18 	GUI.DLTC_BTN

|||
|---|---|
|TC_ID|	GUI.DLTC_BTN|
|Purpose|	Delete a class.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed	|1 Minutes|
|Dependency	|Must be at least 1 class registered in the system.|
|Setup	|Login with teacher user.|
|Procedure|	[A01] Select “Delete Class” button.|
||[A02] The desired class to delete is selected from the list.|
||[A03] Select the class from the list, click the Delete button.|
||[V01] Deletes the selected class from the system.|
|Cleanup|	Go back to previous page.|
 

## 6.19 	GUI.UPD_BTN

|||
|---|---|
|TC_ID|	GUI.UPD_BTN|
|Purpose|	Update class information.|
|Requirements	||
|Priority|	Medium|
|Estimated Time Needed	|1 Minutes|
|Dependency|	Must be at least 1 class registered in the system.|
|Setup|	Login with teacher user.|
|Procedure|	[A01] Select “Update Class” button.|
||[A02] The information to be changed is written in the relevant box.|
||[A03] The update button is pressed to save the changed information.|
||[V01] Updates class information.|
|Cleanup|	Go back to previous page.|

## 6.20 	GUI.VIEW_BTN

|||
|---|---|
|TC_ID	|GUI.VIEW_BTN|
|Purpose|	Score chart display.|
|Requirements	||
|Priority|	Low|
|Estimated Time Needed	|30 Second|
|Dependency|	Karaoke must be terminated.The program should not be doing another process.|
|Setup	|Karaoke should be started and login with family user.|
|Procedure|	[A01] Select “Start” button.|
||[A02] Select “View Score Table” button.|
||[V01] The score table opens.|
|Cleanup|	Go back to previous page.|
 

## 6.21 	GUI.ADD_BTN

|||
|---|---|
|TC_ID|	GUI.ADD_BTN|
|Purpose|	Add new person or student.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed|	1 Minutes|
|Dependency|	-|
|Setup	|Login with teacher or family.|
|Procedure|	[A01] Select Add Person/Students button.|
||[A02] Enter person/students information|
||[A03] Person's information is written in the boxes without using Turkish characters.|
||[V01] New student or person is added to the system.|
|Cleanup	|Go back to previous page.|

## 6.22 	GUI.DLT_BTN

|||
|---|---|
|TC_ID	|GUI.DLT_BTN|
|Purpose|	Delete a person or student.|
|Requirements	||
|Priority|	High|
|Estimated Time Needed	|1 Minutes|
|Dependency	|-|
|Setup|	Login with teacher or family.|
|Procedure	|[A01] Select 'Delete' button.|
||[A02] The person to be deleted is selected from the list.|
||[A03] Select 'Delete' button.|
||[V01] The contact is deleted from the system.|
|Cleanup|	Go back to previous page.|
 

## 6.23 	GUI.UPD_BTN

|||
|---|---|
|TC_ID	|GUI.UPD_BTN|
|Purpose|	Update persons or students information|
|Requirements||	
|Priority	|High|
|Estimated Time Needed	|1 Minutes|
|Dependency	|-|
|Setup	|Login with teacher or family.|
|Procedure	|[A01] Select 'Update' button.|
||[A02] The information to be changed is written in the relevant box.
||[A03] The update button is pressed to save the changed information.
||[V01] Updates class information.|
|Cleanup|	Go back to previous page.|

