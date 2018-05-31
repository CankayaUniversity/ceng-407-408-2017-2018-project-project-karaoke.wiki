<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/9mvZn5.png">
</p>
 <h1 align="center">ÇANKAYA UNIVERSITY FACULTY OF ENGINEERING COMPUTER ENGINEERING DEPARTMENT</h1>
<h2 align="center">Software Requirements Specification</h2>
<p align="center">
<b>Version 1.1</b>
<\p>
<h2 align="center">CENG 407</h2>
<p align="center">
<b align="center">Innovative System Design and Development I</b>
<\p>
<h2 align="center"><i>Development of a Karaoke Application for Language Learning</i></h2>
<p align="center">
<b align="center">Mehmet Ali Bekereci      Ege Naz ALARSLAN      Tolga KARAMAN</b><br>
<\p>
<p align="center">
<b align="center">{c1311009, c1311002, c1111029}@student.cankaya.edu.tr</b><br>
<\p>
<p align="center">
<b align="center"><i>March 13, 2018</i></b><br>
<\p>

# 1. INTRODUCTION
## 1.1 Purpose
The purpose of this document is explaining that  “Development of a Karaoke Application for Language Learning” which is our senior project. Aim of this project is teaching English to the children who are pre-kindergarten level or elementary school level. This SRS document consists of detail information about requirements like as hardware and software requirements and describes target audience and its user interface of our senior project. Also, the SRS document explains how user types and administrator can interact with the application or system.

## 1.2 Scope of This Project
Language is acquired spontaneously by natural ability existing in people. Every child learns their own language via hearing and imitates what they hear. In other words, there is no conscious and systematic learning-teaching situation. Because of that reason, learning foreign language education is not effective enough because it is based on reading, writing and grammar.

Aim of "Development of a Karaoke Application for Language Learning” which is our senior project is providing to learn English to children who are kindergarten level and elementary school level with using karaoke education tool application that is based on the natural language learning process. Children will try to learn English simply via singing the song they hear.

In the project, there are three actors who are administrator, teacher and family user. Administrator has the authority on the system and user types. Administrator add song and their lyrics to system and users can sing existing songs. Also, administrator give user account to users according to their types. Both teacher and user basically reach same operations in the application such as singing song, viewing score table. However, they reach to the application interface in the same way that they are authorized. 

## 1.3 Glossary

| Term | Definition |
| --- | --- |
| Background Subtraction | Background subtraction is a technique in the fields of image processing and computer vision [7]. |
| Feature Extraction | Feature extraction is a term used with computers and machine learning [1]. |
| Stakeholders | Any person who has contribution in the project. |
| Karaoke | Form of entertainment in which a machine plays the tunes of songs, and people take it in turns to sing the words [2]. |
| Scrum	| Management and control process that cuts though complexity to focus on building products that meets business needs [4]. |
| Sprint | Regular, repeatable work cycle in scrum methodology during which work is completed and made ready for review [5]. |
| Functional Requirement | Requirement	Document defines the functionality of a system or one of its subsystems [6]. |
| Non-Functional Requirement | Non-functional requirements are any other requirement than functional requirements. These are the requirement that specifies criteria that can be used to judge the operation of a system, rather than specific behaviors [3]. |
## 1.4 References
* [1] Alleydog. (tarih yok). Alleydog. December 8, 2017 tarihinde Alleydog.com's online glossary: https://www.alleydog.com/glossary/definition.php?term=Feature+Extraction adresinden alındı
* [2] HarperCollins Publishers. (tarih yok). Collins English Dictionary. December 1, 2017 tarihinde Karaoke Definition and Meaning | Collins English Dictionary: https://www.collinsdictionary.com/dictionary/english/karaoke adresinden alındı
* [3] LBushkin. (2013, May 10). Stack Overflow. December 1, 2017 tarihinde What is functional and non-functional requirements? - Stack Overflow: https://stackoverflow.com/questions/16475979/what-is-functional-and-non-functional-requirement/16476014#16476014 adresinden alındı
* [4] Scrum. (2017, November). Scrum. December 4, 2017 tarihinde What is Scrum?: https://www.scrum.org/resources/what-is-scrum adresinden alındı
* [5] Techopedia. (tarih yok). Techopedia. December 5, 2017 tarihinde What is Scrum Sprint - Definition from Techopedia: https://www.techopedia.com/definition/13687/scrum-sprint adresinden alındı
* [6] TutorialsPoint. (tarih yok). TutorialsPoint. December 1, 2017 tarihinde Functional Requirements: https://www.tutorialspoint.com/software_testing_dictionary/functional_requirements.htm adresinden alındı
* [7] Wikipedia. (2017, December 2). Background Substraction - Wikipedia. December 9, 2017 tarihinde Wikipedia: https://en.wikipedia.org/wiki/Background_subtraction adresinden alındı

## 1.5 Overview of the Document
The second part of the document explains the purpose of the project and target audience, the development methodology of project and requirements of actors. In the requirements specifications part, functional and non-functional requirements of the project is explained.

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective 
This project is an application that based on the correct pronunciation of the words during singing and score is designated according to these words different from other karaoke applications. This application will be developed suitably for children who are kindergarten level and elementary school level.

### 2.1.1 Development Methodology

We decided to use the scrum, which is one of the agile project management methodologies for our project because of the success rate of the agile method is higher than the waterfall method [1]. Our project based on implementation of feature extraction methods, background subtraction methods, speech to text methods etc. and all of these steps related with each other. Because of this, main work is divided into sprints in scrum methodology and these sprints provide to reduce risk and releasing a high quality product.

## 2.2 User Characteristics 
### 2.2.1 Administrator
1.	Administrator must know how to use a computer.
2.	Administrator must know English because of application is based on English.
### 2.2.2 Teacher
1.	Teacher must work in a school or kindergarten.
2.	Teacher must know how to use a computer.
3.	Teacher must know English because of application is based on English.
### 2.2.3 Family User
1.	Family user should has kid or kids who are pre-kindergarten level or elementary school level.
2.	Family user must know how to use a computer.
3.	Family user must know English because of application is based on English.

# 3. REQUIREMENTS SPECIFICATION
## 3.1. External Interface Requirements 
### 3.1.1. User interfaces 
The user interface will be worked on Ubuntu 14.04+ and Debian8+ [3]. 
### 3.1.2. Hardware interfaces 
This software requires one microphone, one earphone, a microphone jag. The user will be listen the song from earphone and sing the song. Depends on the microphone that user provide, it might requires installing necessary drivers in order to use device properly.
### 3.1.3. Software interfaces 
There are no external software interfce requirements.
### 3.1.4. Communications interfaces
There are no external communications interface requirements
## 3.2 Functional Requirements

### 3.2.1 Operations of Administrator Use Case


Use Case:

* 	Login
* 	Add Song
* 	Add Lyrics
* 	Delete Song
* 	Create Teacher/Family User Account
* 	Delete User
* 	Logout

Diagram:

 <p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/userCaseAdmin.png">
<br/>
<i>Figure 1 Operations of Administrator Use Case</i>
</p>

Brief Description:

Figure 1 is related to what can administrator do in the system and what changes can be made by administrator.

Initial Step by Step Description:

1.	Administrator shall entry to application via using unique name and their password.
1.1.	If the user name or password is invalid,  user will try to login again.
2.	Administrator shall add songs to the system. At the same time, their lyrics have to add to the system.
3.	Administrator has the authority to update the song like as changing lyrics, rename song name etc..
4.	Administrator has the authority to delete song from system.
5.	Administrator has the authority creating account according to types of user. Teacher and family user will have access to the application interface that is specific to them and the operations that they can do will be determined by these interfaces.
5.1.	If user type is family user, s/he can add user, delete user, update user and update personal information different from teacher. 
5.2.	If user type is teacher, teacher can delete, update class roster or create a new class via teacher type account, different from family user. 
6.	Administrator has the authority to update all user types like as changing username or password.
7.	Administrator has the authority to delete all user types from system.
8.	Administrator can exit from the application.

3.2.2 Operations of User Types Use Case

Use Case:

* 	Login
* 	Sing Song
* 	View Score Table
* 	Update Personal Information
* 	Add Family User
* 	Update Family User
* 	Delete Family User
* 	Logout


Diagram:
 
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/useCaseUserFamily.png">
<br/>
<i>Figure 2 Operations of Family User Use Case</i>
</p>
<br/>
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/userCaseUserTeacher.png">
<br/>
<i>Figure 3 Operations of Teacher Use Case</i>
</p>

Brief Description:

Figure 2 is related to the operations that user types what can do in application according to own type. Both teacher and user basically do same operations in the application such as singing song, viewing score table. However, they reach to the application interface in the same way that they are authorized.

Initial Step by Step Description:

1.	Teacher and family user shall entry to application via using unique name and their password.
1.1.	If the user name or password is invalid,  user will try to login again.
2.	Both of teacher and family user shall sing a song that is uploaded by the administrator to system and the rate of singing correctly will be shown as a score.
2.1. The next level will be available after passing previous level.
3.	Both of teacher and family user can view score table of user for songs that sing beforehand.
4.	Family user can update personal information such as changing username and password.
5.	Family user can add user to application interface that own access.
6.	Family user can delete user from the application interface that own access.
7.	Family user can update existing user in the application interface that own access.
8.	Teacher can add new class roster to the application interface that own access.
9.	Teacher can delete existing class roster in the application interface that own access.
10.	Teacher can update existing class like as adding, deleting and updating user in the application interface that own access.
11.	Both user types can exit from the application.


## 3.3. Performance Requirement 
Displaying lyrics on the screen with the song simultaneously is mandatory. Also, total period of processing the recorded song, calculating and displaying the score table may change based on users and hardware that affects to the software based on how rapidly it runs. Minimal requirements for processing the songs are listed as below [2].
1.	Minimum 25GB storage
2.	Any PC that supports OpenGL version 3.0 or higher
3.	Ubuntu 14.04 (with kernel version 3.19 or higher), Ubuntu 15.10, Ubuntu 16.04, Debian 8, Debian 9 that must be 64 bit OS.
4.	Minimum 2GHz dual core processor
5.	Minimum 2GB RAM
6.	A speaker and microphone jag on PC
## 3.4. Software System Attributes  

### 3.4.1. Portability 
•	Karaoke Application for Language Learning will be developed with using combinations of Java, MySQL and Sphinx.
•	This project can be used in all operating systems that are Mac OS, Windows and Ubuntu. However, the Sphinx provides a guarantee for the Ubuntu operating system. Although, it works on Windows and Mac OS, guarantee is not provided.
 
### 3.4.2. Performance  

•	The calculation of the success rate should within 1 to 3 minutes.
  
### 3.4.3. Usability   
 
* 	Each song takes about 3 minutes.
* 	When user finish singing song, score should be displayed.

### 3.4.4.  Adaptability   
•	This project can be used in all operating systems that are Mac OS, Windows and Ubuntu.
### 3.4.5.  Scalability  
•	There is no scalability because of only one of the user types use application at a time.

## 3.5 Safety Requirement  
 
There should not be anything between the monitor and child. Otherwise, the child who is student in elementary school will not be able to see the lyrics. On the other hand, the fact that the monitor is close to the child can cause eye disorder. The environment should be quiet for the microphone should properly perceive the sound. If child listens the song from loud voice headphones, the loudness of the headphones can be harmful to the ear of the child and can cause yelling when singing.

# 4. REFERENCES

* [1] Atmaca, G. (2014, November 04). AGILE YAKLAŞIM VE SCRRUM YÖNTEMİ. Retrieved December 9, 2017, from KoçSistem: https://www.kocsistem.com.tr/agle-yaklasm-ve-scrum-yontem/
* [2] CMU Sphinx. (2017). Sphinx. Retrieved December 1, 2017, from System Requirements - Sphinx - Guide 0.23.1 Documentation: https://developer.parrot.com/docs/sphinx/system-requirements.html
* [3] Ubuntu. (2017, October 3). Ubuntu Documentation. Retrieved December 1, 2017, from Installation/System Requirements: https://help.ubuntu.com/community/Installation/SystemRequirements
