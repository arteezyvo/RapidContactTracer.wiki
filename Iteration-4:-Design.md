#  Rapid Contact Tracer
## Team Member 
* Van Quoc Thinh Vo
* Minh Huynh 
* Nam Bui
## Introduction
### Purpose of the system
* With Covid-19 on the rise again throughout the country, its effects are visible even in our school Angelo State University. Currently, combating Covid-19 is very time-consuming and full of potential human errors, with people manually checking seating charts and emailing nearby students. The processes shave away too much precious time, especially when dealing with a contagious disease such as Covid-19. As such, we develop Rapid Contact Tracer, an automatic system with its main function is to trace who has been in contact with potentially infected students. Its main purpose is to drastically reduce the time and manpower needed to determine the potential infected student within the school.
* Rapid Contact Tracer would also allow students to safely do the test needed to determine if they have Covid-19 without needing to physically come to the test center and risk transmitting/getting the disease. Not only that, Rapid Contact Tracer would provide tools for professors to have a clearer view of the coronavirus situation in their classrooms.
### Design goals
* We wish for Rapid Contract Tracer to be usable to students and professors with no prior training. As such, the interface must be intuitive and easy to understand.
* The webpage should be fast to load, the service for sending email should be reliable: Load page speed should never exceed 5 seconds using ASU WIFI. The rate of failure to send the student’s information to the server should be lower than 1/1000. If such cases happen, a notification from the page should be delivered to the student immediately or an email should come later in the day. The server that sends emails should have a capacity of 2000 emails a day.
* Take less than 5 seconds to load: Time to load for the first contentful page shall be less than 3s. For recording responses and seating charts, it should take less than 5 seconds to save data. Measurements can be done using Google Pagespeed Insights.
* A user shall be able to search the information (name, location, how to make appointments) for all testing centers in San Angelo. 
* A user shall automatically receive a notification email of their risk if their seat were next to a positive case, enclosed with testing center information. The positive case’s identity shall be anonymous. 
* A user shall be able to check if he had contact with any infected case on the web and see the seating charts of all the classes that he attends.
* A user shall be able to log in and report daily health status: if he had symptoms or positive results of the covid-19 test, or if he just came back from another state.
* A user shall be able to check his quarantine time(counting from 14 to 0) if he had entered that he came back from another state or country, or if he had the positive testing result.
* The system shall generate each day and send emails to a list of students who had positive test results, a list of students who were close to those infected students in that class, and a list of professors of those classes.
### Definitions, acronyms, and abbreviations
* We use **Covid-19, coronavirus, covid** interchangeably. They all meant the virus that is currently sweeping the world.
* Similarly, we use **ASU, our school, Angelo State University** interchangeably. They all mean the school that this project originates from.
* **MTBF rate** is the mean time between failure, or the predicted elapsed time between inherent failures of a mechanical or electronic system, during normal system operation. It’s the sum of the lengths of the operational periods divided by the number of observed failures.
* **CDC** is referring to the U.S Centers for Disease Control and Prevention.
* **API** or application programming interface is a computing interface that defines interactions between multiple software intermediaries.
* **CID** refers to the student ID. It's unique to each student at Angelo State University. 
* **NoSQL** refers to our databases. NoSQL databases (aka "not only SQL") are nontabular and store data differently than relational tables. NoSQL databases come in a variety of types based on their data model. The main types are document, key-value, wide-column, and graph. They provide flexible schemas and scale easily with large amounts of data and high user loads.
* **SMTP** refers to Simple Mail Transfer Protocol, **MIME** refers to Multipurpose Internet Mail Extensions. MIME encodes all non-text into texts, and SMTP helps it to transfer data. 
* **TCP/IP** protocol in the network layer.
* **SSL** secure socket layer for SMTP.
* **TLS** transport layer security.
* **STARTTLS** utilizes SSL in TLS to increase security.    
### References
#### We use data from the CDC to weight between the symptoms in our Wellness Screening Quiz.
* CDC. (2020, May 13). Symptoms of Coronavirus. Retrieved October 25, 2020, from https://www.cdc.gov/coronavirus/2019-ncov/symptoms-testing/symptoms.html
* CDC. (2020, October 06). Similarities and Differences between Flu and COVID-19​. Retrieved October 25, 2020, from https://www.cdc.gov/flu/symptoms/flu-vs-covid19.htm
#### Definition and how to calculate MTBF
* Fiix. (2020). What is Mean Time Between Failure?: How to Calculate MTBF. Retrieved October 25, 2020, from https://www.fiixsoftware.com/mean-time-between-fail-maintenance/
#### Definition of API
* Freeman, J. (2019, August 08). What is an API? Application programming interfaces explained. Retrieved October 25, 2020, from https://www.infoworld.com/article/3269878/what-is-an-api-application-programming-interfaces-explained.html
#### Rate of Covid-19
* Angelo.edu. (2019, September 25). Angelo State Posts Record Fall Enrollment. Retrieved October 25, 2020, from https://www.angelo.edu/content/news/17350-angelo-state-posts-record-fall-enrollment
* Angelo.edu. (n.d.). Reported Cases. Retrieved October 25, 2020, from https://www.angelo.edu/covid-19/reported-cases.php
* Worldometers. (n.d.). Coronavirus Cases. Retrieved October 25, 2020, from https://www.worldometers.info/coronavirus/
#### Securing SMTP email traffic 
23, P. (2019, January 22). Securing SMTP Email Traffic. Retrieved November 08, 2020, from https://www.itprotoday.com/email-and-calendaring/securing-smtp-email-traffic
### Overview
* Currently in the school, tracing students potentially infected Covid-19 is all being done manually. From getting the information from Wellness Screening to checking with the seating charts to emailing close by students, it's all manual work that someone needs to do. Rapid Contact Tracer will automate all of that. This will free up resources to be put elsewhere while also save on precious time that could mean the difference between 1 new case and 10 new cases.
## Current software architecture
* Currently, we have built the UI of our Rapid Contact Tracer web application. The links to the pages such as Home, Seating Chart, and Testing have worked well. We have also been able to create a sign in and sign up a pop-up for users when they access the page. The home and testing page is basically done. However, we are still working on the seating page. We only build a demo for the seating chart for now. We also have created a model for the seating chart so that when the professors input the information, we will get the first name, last name, ID, and email. Finally, we still work on syncing the information we collected to a database through NoSQL.
## Proposed software architecture
### Overview
* Our system will automatically track potentially infected students. This will drastically reduce the time and manpower needed to determine the potential infected student within the school. This will free up resources to be put elsewhere while also save on precious time that could mean the difference between 1 new case and 10 new cases. Rapid Contact Tracer would also allow students to safely do the test needed to determine if they have Covid-19 without needing to physically come to the test center and risk transmitting/getting the disease. Not only that, Rapid Contact Tracer would provide tools for professors to have a clearer view of the coronavirus situation in their classrooms.
### Subsystem decomposition
![](https://user-images.githubusercontent.com/71451066/98511335-2898b780-222a-11eb-82d0-bd430fd5778c.PNG)
### Hardware/software mapping
![](https://user-images.githubusercontent.com/71451066/98512921-af4e9400-222c-11eb-94f8-cf501d98e816.png)
### Persistent data management
![](https://user-images.githubusercontent.com/56277195/98501957-bb335980-221e-11eb-8fc1-b691e28def60.png)
### Access control and security
#### Access control
* Only professors have access control to make changes in the seating charts. Professors also have access to view their students’ quarantine time. They verify using their ASU emails.
* Students only have access to a wellness quiz. Students have permission to view only the screening chart and quarantine time. Students can log in using ASU for their emails. 
* Configuration management makes sure that all developers and developers only have access to the project code, documents, and testing. They will be informed when some changes are made, for example, maintenance notification or any problem that needs to be fixed. 
#### Security
* Our email sender is built using SMTP protocol (Simple mail transfer protocol). It is part of the application layer of the TCP/IP protocol. Because it only delivers text, we also used MIME (Multipurpose Internet Mail Extensions) to handle fonts, links attachments. MIME encodes all non-text into texts, and SMTP helps it to transfer data. 
* In order to enhance security, we use SSL (secure socket layer) for SMTP connections. We called STARTTLS, which lets an SMTP client and server negotiate the use of Transport Layer Security (TLS) for an SMTP connection. “Each end of the connection can choose to authenticate the other, or the TLS connection can be used purely for privacy”. There are several benefits to this:
        1. It does not interfere with other servers and clients. If the client does not have STARTTLS, SMTP still works for them.
        2. It provides automatic security if your user enables SSL/TLS in their email client.
        3. It protects the email header. 
### Global software control
* When the professor inputs seating chart information, the software will collect the students' name, ID, and email. That information will be synced with the database through NoSQL.
* When a student is identified positive, the software will identify the student's information and people who are nearby. That information will be put in a list by NoSQL and our email program will send emails to people in the list using their information from the database.
### Boundary conditions
* As we have not been able to sync with the database through NoSQL, the information will be lost when the web application is shutdown.
## Subsystem services
![](https://user-images.githubusercontent.com/71451066/98511286-1dde2280-222a-11eb-9849-4e1c73921a6f.png)
### Glossary
* **Covid-19, coronavirus, covid** are used interchangeably. They all meant the virus that is currently sweeping the world.
* **ASU, our school, Angelo State University** are used interchangeably. They all mean the school that this project originates from.
* **MTBF rate** is the mean time between failure, or the predicted elapsed time between inherent failures of a mechanical or electronic system, during normal system operation. It’s the sum of the lengths of the operational periods divided by the number of observed failures.
* **CDC** is referring to the U.S Centers for Disease Control and Prevention.
* **API** or application programming interface is a computing interface that defines interactions between multiple software intermediaries.
* **CID** refers to the student ID. It's unique to each student at Angelo State University. 
* **NoSQL** refers to our databases. NoSQL databases (aka "not only SQL") are nontabular and store data differently than relational tables. NoSQL databases come in a variety of types based on their data model. The main types are document, key-value, wide-column, and graph. They provide flexible schemas and scale easily with large amounts of data and high user loads.
* **SMTP** refers to Simple Mail Transfer Protocol, **MIME** refers to Multipurpose Internet Mail Extensions. MIME encodes all non-text into texts, and SMTP helps it to transfer data. 
* **TCP/IP** protocol in the network layer.
* **SSL** secure socket layer for SMTP.
* **TLS** transport layer security.
* **STARTTLS** utilizes SSL in TLS to increase security.
## Appendix. Project Plan
![](https://user-images.githubusercontent.com/71451066/98494947-bca35880-2203-11eb-962a-5e6919abe7df.png)
## _Reference._
* SDD explanations. https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html