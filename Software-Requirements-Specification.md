












Software Requirements Specification


Development of a Karaoke Application for Language Learning


Ege Naz Alarslan

201311002

Mehmet Ali Bekereci

201311009

Tolga Karaman

201111029

















 

Table of Contents
1. Introduction	4
1.1	Purpose	4
1.2	Scope of Project	4
1.3 Glossary	5
1.4 References	6
1.5 Overview of Document	6
2. Overall Description	8
2.1 Product Perspective	8
2.1.1 Development Methodology	8
2.2 User Characteristics	8
2.2.1 Administrator	8
2.2.2 User	8
3. Requirements Specification	9
3.1 External Interface Requirements	9
3.1.1 User Interfaces	9
3.1.2 Hardware Interfaces	9
3.1.3 Software Interfaces	9
3.1.4 Communications Interfaces	9
3.2 Functional Requirements	9
3.2.1 Operations of Administrator Use Case	9
3.2.2 Operations of User Use Case	11
3.3 Performance Requirements	13
3.4 Software System Attributes	14
3.4.1 Portability	14
3.4.2 Performance	14
3.4.3 Usability	14
3.4.4 Adaptability	14
3.4.5 Scalability	14
4. REFERENCES	15






























List of Figures

Figure 1 Operations of Administrator Use Case
Figure 2 Operations of User Use Case





 
1. Introduction

1.1	Purpose

The purpose of this document is explaining that “Development of a Karaoke Application for Language Learning” which is our senior project. Aim of this project is teaching English to the children who are pre-kindergarten level or elementary school level. This SRS document consists of detail information about requirements like as hardware and software requirements and describes target audience and its user interface of our senior project. Also, the SRS document explains how user and administrator can interact with the application or system.

1.2	Scope of Project

Language is acquired spontaneously by natural ability existing in people. Every child learns their own language via hearing and imitates what they hear. In other words, there is no conscious and systematic learning-teaching situation. Because of that reason, learning foreign language education is not effective enough because it is based on reading, writing and grammar.

Aim of "Development of a Karaoke Application for Language Learning” which is our senior project is providing to learn English to children who are kindergarten level and elementary school level with using karaoke education tool application that is based on the natural language learning process. Children will try to learn English simply via singing the song they hear.

In the project, there are two actors who are administrator and user. Administrator has the authority on the system and user. Administrator add song and their lyrics to system and singer who being in the user account, can sing existing songs. Also, administrator give user account to users.
 






 
1.3 Glossary




Term


Background Subtraction

Feature

Extraction


Stakeholders



Karaoke




Scrum




Sprint



Functional Requirement


Non-Functional Requirement
 







Definition



Background subtraction is a technique in the fields of image processing and computer vision [7].


Feature extraction is a term used with computers and machine learning [1].



Any person who has contribution in the project.


Form of entertainment in which a machine plays the tunes of songs, and people take it in turns to sing the words [2].

Management and control process that cuts though complexity to focus on building products that meets business needs [4].

Regular, repeatable work cycle in scrum methodology during which work is completed and made ready for review [5].

Requirement Document defines the functionality of a system or one of its subsystems [6].

Non-functional requirements are any other requirement than functional requirements. These are the requirement that specifies criteria that can be used to judge the operation of a system, rather than specific behaviors [3].

 













Page

 
1.4 References


•	[1] Alleydog. (tarih yok). Alleydog. December 8, 2017 tarihinde Alleydog.com's online

glossary: https://www.alleydog.com/glossary/definition.php?term=Feature+Extraction adresinden alındı
•	[2] HarperCollins Publishers. (tarih yok). Collins English Dictionary. December 1, 2017 tarihinde Karaoke Definition and Meaning | Collins English Dictionary: https://www.collinsdictionary.com/dictionary/english/karaoke adresinden alındı

•	[3] LBushkin. (2013, May 10). Stack Overflow. December 1, 2017 tarihinde What is

functional	and	non-functional	requirements?	-	Stack

Overflow: https://stackoverflow.com/questions/16475979/what-is-functional-and-non-functional-requirement/16476014#16476014 adresinden alındı
•	[4] Scrum. (2017, November). Scrum. December 4, 2017 tarihinde What is Scrum?: https://www.scrum.org/resources/what-is-scrum adresinden alındı
•	[5] Techopedia. (tarih yok). Techopedia. December 5, 2017 tarihinde What is Scrum

Sprint	-	Definition	from

Techopedia: https://www.techopedia.com/definition/13687/scrum-sprintadresinden alındı
•	[6] TutorialsPoint. (tarih yok). TutorialsPoint. December 1, 2017 tarihinde Functional Requirements: https://www.tutorialspoint.com/software_testing_dictionary/functional _requirements.htmadresinden alındı

•	[7] Wikipedia. (2017, December 2). Background Substraction- Wikipedia. December

9,	2017	tarihinde

Wikipedia: https://en.wikipedia.org/wiki/Background_subtraction adresinden alındı





1.5 Overview of Document


The second part of the document explains the purpose of the project and target audience, the development methodology of project and requirements of actors. In the
 





Page

 
requirements specifications part, functional and non-functional requirements of the project is explained.

2. Overall Description


2.1 Product Perspective


This project is an application that based on the correct pronunciation of the words during singing and score is designated according to these words different from other karaoke applications. This application will be developed suitably for children who are kindergarten level and elementary school level.

2.1.1 Development Methodology

We decided to use the scrum, which is one of the agile project management methodologies for our project because of the success rate of the agile method is higher than the waterfall method [1]. Our project is based on that works by integrating libraries and API's. Because of this, we think that using scrum to reduce the problems that could occur in their integration.

2.2 User Characteristics

2.2.1 Administrator


1.	Administrator must know how to use a computer.

2.	Administrator must know English because of application is based on English.


2.2.2 User


1.	User should has kid or kids who are pre-kindergarten level or elementary school level

2.	User must know how to use a computer.

3.	User must know English because of application is based on English.
 




 



3. Requirements Specification


3.1 External Interface Requirements
 

3.1.1 User Interfaces

	The user interface will be worked on Ubuntu 14.04+ and Debian8+ [3].

3.1.2 Hardware Interfaces


This software requires one microphone, one speaker, a microphone jag and speaker jag. Depends on the microphone that user provide, it might requires installing necessary drivers in order to use device properly.
3.1.3 Software Interfaces


	There are no external software interfce requirements.

3.1.4 Communications Interfaces

	There are no external communications interface requirements

3.2 Functional Requirements

3.2.1 Operations of Administrator Use Case

Use Case:


•	Login 


 
•	Add Song

•	Add Lyrics

•	Delete Song

•	Create User Account

•	Delete User

•	Logout


Diagram:


<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/userCaseAdmin.png">





































 

Figure 1 Operations of Administrator Use Case

Brief Description:

Figure 1 is related to what can administrator do in the system and what changes can be made by administrator.
 



 
Initial Step by Step Description:


1.	Administrator shall entry to application via using mail and their password. 1.1. If the mail or password is invalid, administrator will try to login again.
2.	Administrator shall add songs to the system according to level. Songs shall be three levels. At the same time, their lyrics have to add to the system.
3.	Administrator has the authority to update the song like as changing lyrics, rename song name etc.
4.	Administrator has the authority to delete song from system.

5.	Administrator has the authority creating user account. 

6.	Administrator has the authority to delete user from system.

7.	Administrator can exit from the application.


3.2.2 Operations of User Use Case

Use Case:


•	Login

•	Sing Song

•	View Score Table

•	Update Personal Information

•	Add Singer 
 


•	Delete Singer

•	Logout


Diagram:





<img src="https://github.com/CankayaUniversity/ceng-407-408-project-project-karaoke/wiki/images/userCaseUser.png">














































Figure 2 Operations of User Use Case

Brief Description:

Figure 2 is related to the operations that users what can do in application. User has the 
 
authority singing song, viewing score table, adding singer, deleting singer and updating personal information.

Initial Step by Step Description:


1.	User shall entry to application via using mail and their password.
1.1. If the mail or password is invalid, user will try to login again.

2.	User shall select singer and song. Singer shall sing a song that is uploaded by the administrator to system and the rate of singing correctly will be shown as a score.

3.	User will be able to see scores of the song that singing by singers beforehand.
4.	User can update personal information like that changing mail, password, name, surname.
5.	User shall add singer to application for being able karaoke.

6.	User can delete singer from the application.

7.	User can exit from the application.


3.3 Performance Requirements

Displaying lyrics on the screen with the song simultaneously is mandatory. Also, total period of processing the recorded song, calculating and displaying the score table may change based on users and hardware that affects to the software based on how rapidly it runs. Minimal requirements for processing the songs are listed as below [2].

1.	Minimum 25GB storage

2.	Any PC that supports OpenGL version 3.0 or higher
 

 
3.	Ubuntu 14.04 (with kernel version 3.19 or higher), Ubuntu 15.10, Ubuntu 16.04, Debian 8, Debian 9 that must be 64-bit OS.
4.	Minimum 2GHz dual core processor

5.	Minimum 2GB RAM

6.	A speaker and microphone jag on PC


3.4 Software System Attributes

3.4.1 Portability

Karaoke Application for Language Learning will be developed with using combinations of Java programming language, JavaFX, MySQL and Sphinx and Java libraries.

This project can be used in all operating systems that are Mac OS, Windows and Ubuntu. However, the Sphinx provides a guarantee for the Ubuntu operating system. Although, it works on Windows and Mac OS, guarantee is not provided.

3.4.2 Performance

The calculation of the success rate should within 1 to 3 minutes.

3.4.3 Usability


•	Each song takes about 2 minutes.

•	When singer finish singing song, their score should be displayed.
3.4.4 Adaptability

This project can be used in all operating systems that are Mac OS, Windows and Ubuntu.


3.4.5 Scalability

There is no scalability because of only one of the user types use application at a time.
 






Page

 
3.3.5	Safety Requirements

There should not be anything between the monitor and child. Otherwise, the child who is student in elementary school will not be able to see the lyrics. On the other hand, the fact that the monitor is close to the child can cause eye disorder. The environment should be quiet for the microphone should properly perceive the sound. If child listens the song loudly  from headphones, the loudness of the headphones can be harmful to the ear of the child and can cause yelling when singing.

4. REFERENCES
[1] Atmaca, G. (2014, November 04). AGILE YAKLAŞIM VE SCRRUM YÖNTEMİ. Retrieved December 9, 2017, from KoçSistem: https://www.kocsistem.com.tr/agle-yaklasm-ve-scrum-yontem/
[2] CMU Sphinx. (2017). Sphinx. Retrieved December 1, 2017, from System Requirements - Sphinx - Guide 0.23.1 Documentation: https://developer.parrot.com/docs/sphinx/system-requirements.html
[3] Ubuntu. (2017, October 3). Ubuntu Documentation. Retrieved December 1, 2017, from Installation/System Requirements: https://help.ubuntu.com/community/Installation/SystemRequirements

