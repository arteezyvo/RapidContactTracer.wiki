#  Rapid Contact Tracer
## Team Member 
* Van Quoc Thinh Vo
* Minh Huynh 
* Nam Bui
## Introduction
### Purpose of the system
* With Covid-19 on the rise again throughout the country, its effects are visible even in our school Angelo State University. Currently, combating Covid-19 is very time-consuming and full of potential human errors, with people manually checking seating charts and emailing nearby students. The processes shave away too much precious time, especially when dealing with a contagious disease such as Covid-19. As such, we develop Rapid Contact Tracer, an automatic system with its main function is to trace who has been in contact with potentially infected students. Its main purpose is to drastically reduce the time and manpower needed to determine the potential infected student within the school.
* Rapid Contact Tracer would also allow students to safely do the test needed to determine if they have Covid-19 without needing to physically come to the test center and risk transmitting/getting the disease. Not only that, Rapid Contact Tracer would provide tools for professors to have a clearer view of the coronavirus situation in their classrooms. 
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
* how things are right now (not meaning the current software), it's the current world system, like what software is currently being used in the world, etc
* try and use diagram (to show the activity)
## Proposed system
### Overview
* With the new system (our system) coming, explain how thing will be done in our system (a couple of paragraphs)
### Functional requirements
* Put most of it in diagram format
* What are the very basic part of the system (step by step)
* User function (function can use it too)
### Nonfunctional requirements
* Put most of it in diagram format
#### Usability
* user expectation
* How user friendly is the user interface
* i.e: no need for prior training
* Also include user experience (the flow of thing between page and page)
* i.e when user switch between laptop and desktop the thing still work
#### Reliability
#### Performance
* Software related
* I.e: respond to the user in x second
#### Supportability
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
* User will be asked to sign up to create their account when they first visit the web application.
* There are many functions on the web applications that user can use such as About for website's information, seating charts in their classes, and testing information.
#### Legal
* Constrain of the program in regard to the law
* i.e: User privacy
### System models
* the main part (the driving force of how we design the system) (diagram oriented)
#### Scenarios
* explain the actor interacting with the system
* i.e: student interacting, get an email from the system (that the system get reported from a student with symptom), so this student now get a notification to go to testing (after testing go stay quarantine till testing is done then the test is done and the system get the test result and if positive send notifications to all the near-by student, and repeat to all those nearby students if still positive)
* i.e: look at infected student schedule, and look at the seating chart. This system has to talk to the registration system to get the seating chart (system interfacing with another system as a use case) 
#### Use case model

#### Object model
![](https://user-images.githubusercontent.com/56277195/97127399-80ea9800-1707-11eb-9145-dd8b879536b2.png)
#### Dynamic model
![](https://user-images.githubusercontent.com/56277195/97128024-4681fa80-1709-11eb-8e59-0a6ff02e21cf.png)
* i.e: https://blackboard.angelo.edu/bbcswebdav/pid-2732347-dt-content-rid-26327148_2/courses/12040.202110/uml-state-chart-diagram-weather-station.jpg
#### User interface—navigational paths and screen mock-ups
![](https://user-images.githubusercontent.com/56277195/97123404-b8eade80-16f9-11eb-8eb9-e326a06661e5.PNG)
## Glossary

## Note
* Have individual code file for each function (like log-in and seating chart or email stuff are all in sub-directory connecting to the main file) 