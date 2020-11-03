#  Rapid Contact Tracer
## Team Member 
* Van Quoc Thinh Vo
* Minh Huynh 
* Nam Bui
## Introduction
### Purpose of the system
* With Covid-19 on the rise again throughout the country, its effects are visible even in our school Angelo State University. Currently, combating Covid-19 is very time-consuming and full of potential human errors, with people manually checking seating charts and emailing nearby students. The processes shave away too much precious time, especially when dealing with a contagious disease such as Covid-19. As such, we develop Rapid Contact Tracer, an automatic system with its main function is to trace who has been in contact with potentially infected students. Its main purpose is to drastically reduce the time and manpower needed to determine the potential infected student within the school.
* Rapid Contact Tracer would also allow students to safely do the test needed to determine if they have Covid-19 without needing to physically come to the test center and risk transmitting/getting the disease. Not only that, Rapid Contact Tracer would provide tools for professors to have a clearer view of the coronavirus situation in their classrooms. s 
### Scope of the system
* The system would first and foremost affect the students. It gives them a safe way to notify people of their current state while also allowing them to register for the testing remotely, reducing their chance to spread/get the disease. 
* The system would also affect professors by making their lives easier than before. With Rapid Contact Tracer, they can tell exactly how many students in their class are currently in quarantine, how many are in class, and the expected date on which the quarantined students return to class. 
* The system would be used in Angelo State University to combat Covid-19 by reducing the time and manpower needed to determine the potential infected student within the school. Which would free up resources to be used in other important tasks. 
* The more far-reaching effect of this system is that by combating Covid-19 in this school and reducing the number of infected patients out in the open, those infected patients won’t be able to spread the disease as effectively as before. Therefore reducing the number of cases that would have appeared in the county, state, and even country. 
### Objectives and success criteria of the project
* The system is fully functional and complete its job which is to reduce the time and manpower needed to determine the potential infected student within the school. 
* While the number of active cases of Covid-19 within our school is well below the national average at 23 per 10000 people, it’s still very high when comparing to a country like Japan, who is sitting at 7.64 cases per 10000 people. We wish to reduce that number by at least half so we set our goal to bring the school active cases down to 12 per 10000 people after the implementation of the system.
* Not only that, our goal is to keep the website running 24/7 with an MTBF rate of at least 438, while our email system needs to run for 8 hours per day and should have a capacity of at least 2000 emails per day. The loading speed should also never exceed 5 seconds using the ASU Wifi system.
### Definitions, acronyms, and abbreviations
* We use **Covid-19, coronavirus, covid** interchangeably. They all meant the virus that is currently sweeping the world.
* Similarly, we use **ASU, our school, Angelo State University** interchangeably. They all mean the school that this project originates from.
* **MTBF rate** is the mean time between failure, or the predicted elapsed time between inherent failures of a mechanical or electronic system, during normal system operation. It’s the sum of the lengths of the operational periods divided by the number of observed failures.
* **CDC** is referring to the U.S Centers for Disease Control and Prevention.
* **API** or application programming interface is a computing interface that defines interactions between multiple software intermediaries.
* **CID** refers to the student ID. It's unique to each student at Angelo State University. 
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
### Overview
* Currently in the school, tracing students potentially infected Covid-19 is all being done manually. From getting the information from Wellness Screening to checking with the seating charts to emailing closeby students, it's all manual work that someone needs to do. Rapid Contact Tracer will automate all of that. This will free up resources to be put elsewhere while also save on precious time that could mean the difference between 1 new case and 10 new cases.
## Current system
* All over the world there are multiple systems designated to deal with Covid-19. From apps to track the data and show the trend of the disease to apps that notify you if you are too close to a person that has been in contact with Covid-19. However, from my time researching, there has not been a lot, if any fully fleshed-out system that automatically tracks potentially infected patients. 
## Proposed system
### Overview
* Our system will automatically track potentially infected students. This will drastically reduce the time and manpower needed to determine the potential infected student within the school. This will free up resources to be put elsewhere while also save on precious time that could mean the difference between 1 new case and 10 new cases. Rapid Contact Tracer would also allow students to safely do the test needed to determine if they have Covid-19 without needing to physically come to the test center and risk transmitting/getting the disease. Not only that, Rapid Contact Tracer would provide tools for professors to have a clearer view of the coronavirus situation in their classrooms. 
### Functional requirements
* A user shall be able to search the information (name, location, how to make appointments) for all testing centers in San Angelo. 
* A user shall automatically receive a notification email of their risk if their seat were next to a positive case, enclosed with testing center information. The positive case’s identity shall be anonymous. 
* A user shall be able to check if he had contact with any infected case on the web and see the seating charts of all the classes that he attends.
* A user shall be able to log in and report daily health status: if he had symptoms or positive results of the covid-19 test, or if he just came back from another state.
* A user shall be able to check his quarantine time(counting from 14 to 0) if he had entered that he came back from another state or country, or if he had the positive testing result.
* The system shall generate each day and send emails to a list of students who had positive test results, a list of students who were close to those infected students in that class, and a list of professors of those classes.
### Nonfunctional requirements
##### Product requirement:
* All information and lists of students and email lists should be updated once every 24 hours. The website should be available 24/24. Downtime for maintenance should be informed in advance by mail. The website interface should be user-friendly. 
##### Organizational requirement:
* Each student shall authenticate themselves by their CID, username, and password; and professors are verified and identified by the information they input when they put the seating charts.
##### External requirement:
* The system shall keep the identity of all infected students and faculties anonymous. 
* The system will ensure email security is provided and there are no affiliate links, malware, or phishing attempts in every email sent by the system.
#### Usability
##### Ease of use: 
###### Goal: students and professors can use the program with no training. 
* Requirements: There must be at least two videos to introduce how to use the website to students. The percentage of students who watched the video and made an error compared to the total users should be lower than 1/100.
##### Speed and capacity:
###### Goal: the webpage should be fast to load, the service for sending email should be reliable.
* Requirements: load page speed should never exceed 5 seconds using ASU WIFI. The rate of failure to send the student’s information to the server should be lower than 1/1000. If such cases happen, a notification from the page should be delivered to the student immediately or an email should come later in the day. The server that sends emails should have a capacity of 2000 emails a day. 
#### Reliability
##### Goal: Deliver a reliable system with 2 checkups a month and minimal failure
###### Requirements:
* Mean time before failure: working hours /number of failures. Our website should be able to work  24 hours a day with errors up to 20 times a year. So, our MTBF rate should be 24*365/20 = 438.
* Our server for sending emails only works for 8 hours a day, from Mon to Fri so that is 160 hours a month. With the same rate, the server may be down 20 times a year, so that is 1.66 times a month, each may take 3 hours to repair. The inspection time is approximately 5 hours every 2 weeks. In total, our availability for the server would be: 160/(160+ 3*1.66 + 5*2) = 91.14% . So, the probability of unavailability shall be 9.86%
#### Performance
##### Goal: Take less than 5 seconds to load. 
* Requirements: Time to load for the first contentful page shall be less than 3s. For recording responses and seating charts, it should take less than 5 seconds to save data. Measurements can be done using Google Pagespeed Insights
#### Supportability
##### Goal: low rundown time and low rate of time out pages. Customer service and IT supports should be available to help. If the server is out of order, quickly fix the program.
###### Requirements: 
* Write instructions to the IT helpdesk department to make sure they can help instruct students on how to use our program. 
* Write a notification to the IT security department to let them know that even when our program is an automated email, we do not give out spams and we are working for a safer environment.
* Prepare a backup service in case the main program of automated emailing had a problem to reduce downtime. Downtime to fix any error should not exceed 5 hours.
#### Implementation
* https://github.com/arteezyvo/RapidContactTracer.git
#### Interface
* Home
![](https://user-images.githubusercontent.com/56277195/97123853-b4bfc080-16fb-11eb-8654-dab2b18fae16.PNG)
* About
![](https://user-images.githubusercontent.com/56277195/97123872-c7d29080-16fb-11eb-9562-41da6b6aa491.PNG)
* Seating Charts
![](https://user-images.githubusercontent.com/56277195/97123894-e3d63200-16fb-11eb-9277-a157680223f8.PNG)
* Testing
![](https://user-images.githubusercontent.com/56277195/97123905-f8b2c580-16fb-11eb-9c1f-a95eb8547f1a.PNG)
* Log-in
![](https://user-images.githubusercontent.com/71451066/97128433-564e0e80-170a-11eb-8620-68657ea38cdc.png)
* Start Wellness Screening Quiz
![](https://user-images.githubusercontent.com/71451066/97128552-a927c600-170a-11eb-884e-0e5405c03566.png)
* Submit Wellness Screening Quiz
![](https://user-images.githubusercontent.com/71451066/97128437-56e6a500-170a-11eb-9283-bfa1793210bc.PNG)
#### Packaging
* Users will be asked to sign up to create their account when they first visit the web application.
* There are many functions on the web applications that users can use such as About for website's information, seating charts in their classes, and testing information.
#### Legal
* We as the creator of Rapid Contact Tracer will not trade, sell our users' information in anyway shape, or form. All data will be used purely for the academic purpose of this project and will be kept safe to the best of our ability. 
### System models
#### Scenarios
* Minh is a student at ASU. One day, she tested covid-19 and the result was positive. She wanted to inform her classmates so that they could take the test but she did not have their contact information. Also, she doesn't want her identity to be known. She filled in the wellness screening and it took a record of it but the app could not track who her classmates were to warn them about the risk. She remembered that ASU has a contact tracer that has all the seating charts of her classes and it can notify her classmates without exposing her identity. She logged in on the contact tracing website on her mobile phone using her ASU email, filled in some questions. She received an email confirming her case and a countdown for her self-quarantine and some suggestions for testing centers for the next tests. Her professors would be informed so she did not need to write to all of them to notify about her absence. 
##### Using Rapid contact tracer
###### Initial assumption: 
* Student type(a): a student with a positive test result that has an internet connection on a laptop, pc, or mobile phone. He/she has logged on to our website. 
* Student type(b): a healthy student that wants to stay healthy and keep the Ramfam safe. He/she has logged in to our website. 
* Student type(c): a student that traveled from another state and had to self-quarantine 14 days, tested negative. 
###### Normal:
* The professors fill in the seating charts at the beginning of the semester. The professor can update if there are any changes to the seating chart. Seating charts are available to view for students in his class.
* The student filled in three questions. The server will send an email back to verify the test results or the plane ticket. The student confirms. Then the answers go to our server and our program works with the data. If they were in type (a) or (c), the quarantine time of 14 days will automatically start for them. If they were in type (a), our program would go through all the seating charts of every class that he/she took to find out who was close to him/her. Then, the program will send an email to notify the professors and send an email of testing information to these students to encourage them to test for the covid-19. 
* The healthy student (b) can check if they are exposed to the risk or not (if they were sitting close to (a) or not) in his/her profile page without knowing who (a) is. The student (a) and (c) can check when her self-quarantine time will end on her profile page.
###### What can go wrong:
* The student accidentally entered the wrong answer. They will receive a confirmation email. In this step, they fixed their answer and the data was deleted from our server. 
* The student entered the right answer but lost proof of the test result. 
* One possible approach: They can call the testing center, request a number of confirmation, and email that number to us. The testing center will send us that matching number of confirmation. If what we receive from the student and the center matches, the server will process the data. 
* The student had an internet connection problem. His/her answers are not recorded. Students can check in their profiles and resubmit the questions. 

#### Use case model
![](https://user-images.githubusercontent.com/65977877/97139372-5a892480-1728-11eb-8661-31524c9bf09b.PNG)
![](https://user-images.githubusercontent.com/65977877/97139373-5b21bb00-1728-11eb-9e03-1468011d1605.PNG)
#### Object model
![](https://user-images.githubusercontent.com/56277195/97127399-80ea9800-1707-11eb-9145-dd8b879536b2.png)
#### Dynamic model
![](https://user-images.githubusercontent.com/56277195/97128024-4681fa80-1709-11eb-8e59-0a6ff02e21cf.png)
#### User interface—navigational paths and screen mock-ups
![](https://user-images.githubusercontent.com/71451066/97128960-b42f2600-170b-11eb-8d28-1de7472509db.png)
## Glossary
* We use **Covid-19, coronavirus, covid** interchangeably. They all meant the virus that is currently sweeping the world.
* Similarly, we use **ASU, our school, Angelo State University** interchangeably. They all mean the school that this project originates from.
* **MTBF rate** is the mean time between failure, or the predicted elapsed time between inherent failures of a mechanical or electronic system, during normal system operation. It’s the sum of the lengths of the operational periods divided by the number of observed failures.
* **CDC** is referring to the U.S Centers for Disease Control and Prevention.
* **API** or application programming interface is a computing interface that defines interactions between multiple software intermediaries.
* **CID** refers to the student ID. It's unique to each student at Angelo State University. 