# Route Finder Software Requirements Specification

```
İrfan Doğan BACAKSIZ, Ebru GÜNDÜZ, Ali Cem KOÇ, Nilay Gizem TEZER
Department of Computer Engineering, Cankaya University
Nov 23, 2018
```
# 1.INTRODUCTION

This document provides detailed information about the requirements of the route finding
system software. It will explain the purpose and scope of this project, the features that will
facilitate the user and the similarities and differences between this method and the previous
developed methods. This document is intended for stakeholders and developers working on
such work.

## 1.1 Purpose

The main objective of this project are to help local and foreign tourists to plan their travels in
the city and to show the public transport vehicles they will use and the average cost for their
travels. The main motivation of this project is to minimize the time a person spends on travel,
to provide English language support for foreign tourists, to guide the public to public
transport, and to calculate the average fare that the traveler will cost.

## 1.2 Scope of the Project

This software system will be a route finding and tour guide application for users using public
transport and especially for locals and foreign tourists. This application will be designed to
create the best route for reaching a desired location from a specified location and to
determine the popular and touristic places on this route, to minimize the time loss and to
ensure the efficient use of time.By helping users to use time efficiently, they will meet the
needs of the users. More specifically, the application is designed to list the most appropriate
route to reach the desired location from the specified location, the public transports to be used
to reach the destination, and their average cost, the popular places to visit on the designated
route.

## 1.3 Glossary
[![awE6q.png](https://i.imgyukle.com/2018/11/26/awE6q.png)](https://imgyukle.com/i/awE6q)

Table 1

## 1.4 References

[2] IEEE. “IEEE Std 830- 19 98 IEEE Recommended Practice for Software Requirements
Specifications”. IEEE Computer Society. October 20, 1998.

## 1.5 Overview of the Document

The rest of this paper is organized as follows:
Section 2 describes the definition, specification of the project and properties of the method
and its application for users who use the system and read the document. The constraints and
risks of this method are mentioned. Section 3 is mainly written for developers of this system
and describes in technical terms the details of the requirements of this system. Section 4
describes the specifications of actors and stakeholders and their interactions with the
developed method are presented. The functions used by the user in order to use the project
software and the tasks of these functions are described.

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective

The software described in this SRS allows users to find the best route to reach the desired
destination from the specified location. After determining the best route, the software lists the
possible transportation vehicle and the average fare for the user to reach the destination. The
software informs the user of the popular and touristic places on the route, increasing the
efficiency of the time spent reaching the destination.

## 2.2 User Characteristics

Expectation from users who read the document is that they have information about A*
algorithm, best path problem and swift programming language. Expectation of users using the
system is that having a phone using ios operating system, using an active icloud account to
download the application through the app store and the basic smart phone usage capabilities.

## 2.3 Constraints

Some of the operating system and programming languages to be used in the system are a
limitation for this software. The Mac environment and swift language are required to develop
programs for the IOS operating system.

This software is also limited to the cellular data, as it will use the internet, and the storage
capacity of the device as it takes up space in the device to be used.

## 2.4 Risks

Failure to draw the desired route due to the bugs in the system or misuse of the data from
other sources may be considered as a risk because it may mislead the use.


## 2.5 Assumptions

During the use of the application, the phone with the ios operating system correctly calculates
the instant location and sends it to the application. The application algorithm works correctly
and shows the user the necessary information. The public transport vehicle to be used arrives
at the stop of the user without any delay.

# 3. REQUIREMENTS

## 3.1 Specific Requirements

## 3.1.1 User Interfaces

The UI informations shown in this project is the main form divided into sub parts which are:
➔ Search bar: to search for and search for the desired location.
➔ The map will appear in the background.
➔ The destination for public transportation charges for the destination.
➔ The part of the public transport that the user can use.

## 3.1.2 Hardware Interfaces

No hardware interfaces needed to run this software

## 3.1.3 Software Interfaces

Software presented in this SRS only needs an IOS Operating System

## 3.1.4 Communications Interfaces

There is an internet connection is required to run this software.

## 3.2 Functional Requirements


➔ the user should be able to search for the location they want to go to.
➔ user should be able to see the cost of going to the location.
➔ user should be able to see the cost of going to the location.
➔ the user should be able to view the entire trip plan.

## 3.3 Software System Attributes

## 3.3.1 Performance

Depending on the user's cell data provider, the application will not take more than 10 seconds
to determine the user's current location. It will not take more than 10 seconds for the
application to find and show the route and the public transport vehicles to be used.

## 3.3.2 Availability

Users can use the application in an IOS environment. To be able to use the application in an
ios environment, the application is initiated with determination the user's location information
and the location of the desired target to be reached.


## 3.3.3 Security

There is no security limitation as there is no important information to keep. In no event will
the user location be recorded by us.

## 3.3.4 Portability

Because the system will be developed on IOS environment, it can work only on IOS.

## 3.3.5 Usability


➔ The application is battery friendly.
➔ It will be designed so that the users can use it very easily.
➔ It determines by public transport the best route between your current location and the
location you want to go.
➔ The user can navigate to the location he / she wants to go.

## 3.3.6 Scalability

There is no user limitation at the same time. But in the free version of the application, total
route search limit is 25.000 search per day.

## 3.3.7 Ease of Use

Since the developed application is a user-oriented project, the it should have a user interface
that will provide simple usage to user and this interface should be understandable and user-
friendly.

# 4. UML ANALYSIS MODEL

## 4.1 Use Cases

## 4.1.1 Actor(s)

User: The user is a person who download the application and uses it. For using the
application, user must accept the Loc. Sharing Permission only one time, because route will
created according to user's current location. The user should enter destination location for
creating route. The user accept the route which suggested by application. The user can see
Route, Average cost, Time and Public transport information.

## 4.1.2 Stakeholder(s)

Project Advisor: The project advisor is responsible for delivering the project on time and on a
given budget. They usually work together and guide the team that develops the project so that
the goals in the project can be fulfilled correctly.

The Project Manager's goals are;
To follow the project and check if it is done as requested.
To ensure that the risks and problems are properly handled.
Working with the group to motivate them and give the necessary support.


Project Development Team: It is a team of people who design the project given by the project
advisor according to the desired characteristics and who play an active role in the project by
working together within the project.

The Project Development Team's goals are;
To make the project timely and correctly.
To be able to complete the project in accordance with the quality and rules as much as
possible. [3]

User: The user is the person who will use the project after the project is finished. User is the
person who gives an idea to the project developer about the needs of the project and be
reference in the project development process.
The User’s Goals are;

- Accessing the best route information to achieve the desired destination.
- Receiving suggestions to use time efficiently
- Accessing to the type of transportation vehicle, travel time and average cost information

### 4.1.3 Use Case Diagram

Figure 1 presents a use case diagram for the subject route finder application. The system
shows the operations that end users can perform.

[![awVCY.png](https://i.imgyukle.com/2018/11/26/awVCY.png)](https://imgyukle.com/i/awVCY)

Figure 1 : Route Finder Use Case Diagram

### 4.1.3.1 Brief Description of Use Case Diagram

After the program has been run by the user, if the location share is not allowed, the user will
be asked to allow location information sharing first. The program then asks the user to enter
the address of the destination. After entering the address, user must click “Create Route"
button to continue. After user clicking "Create Route" button, program makes distance and
time optimization. The app then shows a “Trip Plan” containing the route, vehicle
information, average fare and time to the user on a new page. When the user clicks the “GO!”
button, the Start the Trip step works and the user starts his / her journey with the Route
Finder program.

### 4.1.4 Use Case Description

Use Case Location Sharing Permission

Primary Actor User

Goal in Context Sharing the current location into the system for route
calculation.

Preconditions None

Trigger None

Scenario If the user wants to use the application, he must accept that
the location information will be used by the application.

Exceptions Location error due to cellular data or another external factor.

| Use Case        | Location Sharing Permission                                                                                             |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| Primary Actor   | User                                                                                                                    |
| Goal in Context | Sharing the current location into the system for route calculation.                                                     |
| Preconditions   | None                                                                                                                    |
| Trigger         | None                                                                                                                    |
| Scenario        | If the user wants to use the application, he must accept that the location information will be used by the application. |
| Exceptions      | Location error due to cellular data or another external factor.                                                         |

Table 4.1.1 Location Sharing Permission Use Case Description


Use Case Enter Destination Location

Primary Actor User

Goal in Context Locating / identifying places to visit

Preconditions Acceptance of location information sharing.

Trigger None

Scenario The user enters the destination in the search bar.

Exceptions Incorrect orientation if map information is out of date.

| Use Case        | Enter Destination Location                             |
|-----------------|----------------------------------------------------------|
| Primary Actor   | User                                                     |
| Goal in Context | Locating / identifying places to visit                   |
| Preconditions   | Acceptance of location information sharing.              |
| Trigger         | None                                                     |
| Scenario        | The user enters the destination in the search bar.       |
| Exceptions      | Incorrect orientation if map information is out of date. |

Table 4.1.2 Enter Destination Location Use Case Description

Use Case Create Route

Primary Actor User

Goal in Context User acceptance of the route found by the application.

Preconditions The destination should be selected.

Trigger **Click “Create Route” Button**

Scenario If the user likes the route after selecting the destination, he
can accept the route drawn with the create route and
calculate the trip plan.

Exceptions None

| Use Case        | Create Route                                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Primary Actor   | User                                                                                                                                          |
| Goal in Context | User acceptance of the route found by the application.                                                                                        |
| Preconditions   | The destination should be selected.                                                                                                           |
| Trigger         | Click “Create Route” Button                                                                                                                   |
| Scenario        | If the user likes the route after selecting the destination, he can accept the route drawn with the create route and calculate the trip plan. |
| Exceptions      | None                                                                                                                                          |

Table 4.1.3 Create Route Use Case Description

Use Case Display Trip Plan

Primary Actor User

Goal in Context Display of accepted route information. This information:
route, average cost, estimated time, and public transport
information.

Preconditions **Click “Create Route” Button**

Trigger **Click “Create Route” Button**

Scenario The user can easily see the information such as the time and
cost to pass to the destination location.

Exceptions Missing or incomplete data from 3rd party applications.

| Use Case        | Display Trip Plan                                                                                                     |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------|
| Primary Actor   | User                                                                                                                            |
| Goal in Context | Display of accepted route information. This information: route, average cost, estimated time, and public transport information. |
| Preconditions   | Click “Create Route” Button                                                                                                     |
| Trigger         | Click “Create Route” Button                                                                                                     |
| Scenario        | The user can easily see the information such as the time and cost to pass to the destination location.                          |
| Exceptions      | Missing or incomplete data from 3rd party applications.                                                                         |

Table 4.1.4 Display Trip Plan Use Case Description

Use Case Start the Trip

Primary Actor User

Goal in Context After the trip plan is set, the trip start if the user click the
**“GO!” Button.**

Preconditions **Click “GO!” Button**

Trigger **Click “GO!” Button**

Scenario The user starts his / her journey with the route he / she
desires and gets in the way with all the information he
needs.

Exceptions Confirmation of an incorrect or out-of-date route.

| Use Case        | Start the Trip                                                                                                           |
|-----------------|--------------------------------------------------------------------------------------------------------------------------|
| Primary Actor   | User                                                                                                                     |
| Goal in Context | After the trip plan is set, the trip start if the user click the “GO!” Button.                                           |
| Preconditions   | Click “GO!” Button                                                                                                       |
| Trigger         | Click “GO!” Button                                                                                                       |
| Scenario        | The user starts his / her journey with the route he / she desires and gets in the way with all the information he needs. |
| Exceptions      | Confirmation of an incorrect or out-of-date route.                                                                       |

Table 4.1.5 Start the Trip Use Case Description


## 4.2 State Chart Diagram

[![awni0.png](https://i.imgyukle.com/2018/11/26/awni0.png)](https://imgyukle.com/i/awni0)

 Route Finder System

### 5. REFERENCES

[1] techopedia, «Mobile Application,» 16 11 2018. [Online]. Available:
https://www.techopedia.com/definition/2953/mobile-application-mobile-app.

[3] E. Ö. -. A. ER, «Software Requirements Specification,» 12 Mar 2018. [Online]. Available:
https://github.com/CankayaUniversity/ceng- 407 - 408 - 2017 - 2018 - project-blood-vessel-
segmentation/wiki/Software-Requirements-Specification. [Accessed: 2018 11 16].

[4] S. W. H. T. W. S. w. Examples, «Software Requirements Specifications,» The Business of IT Blog, 18
September 2017. [Online]. Available: https://www.bmc.com/blogs/software-requirements-specification-
how-to-write-srs-with-examples/. [Accessed: 16 11 2018].

[5] Demirkol, Ö. E., & DEMİRKOL, A. (2003). DIJKSTRA VE BELLMAN-FORD EN KISA YOL
ALGORİTMALARININ KARŞILAŞTIRILMASI. Sakarya Üniversitesi Fen Bilimleri Enstitüsü
Dergisi, 7(3), 55-62.

[6] Flushing, E. F., Kudelski, M., Gambardella, L. M., & Di Caro, G. A. (2014, June). Spatial prediction
of wireless links and its application to the path control of mobile robots. In Industrial Embedded Systems
(SIES), 2014 9th IEEE International Symposium on (pp. 218-227). IEEE.

[7] Casey, B., Bhaskar, A., Guo, H., & Chung, E. (2015). Design and implementation of an intermodal
trip planner. Road & Transport Research: A Journal of Australian and New Zealand Research and
Practice, 24 (4), 45.

[8] VibhakarMohta. A Search Algorithm. GeeksforGeeks. Retrieved from
https://www.geeksforgeeks.org

[9] Anonymous. Bellman Ford Algorithm. Programiz. Retrieved from https://www.programiz.com/dsa/

[10] Chumbley A., Moore K., Yang J. Floyd-Warshall Algorithm. Brilliant. Retrieved from
https://brilliant.org/wiki/

[11] Crainic, T. G., Ricciardi, N., & Storchi, G., “Advanced freight transportation systems for congested
urban areas”, Transportation Research, Part C: Emerging Technologies, 12(2), 119-137, 2004.

[12] Taniguchi, E., Thompson, R. G., Yamada, T., & Van Duin, R., “City Logistics. Network modelling
and intelligent transport systems”, Amsterdam : Pergamon, 2001.

[13] Crainic, T. G., Gendreau, M., & Potvin, J. Y., “Intelligent freight- transportation systems:
Assessment and the contribution of operations research”, Transportation Research Part C: Emerging
Technologies,
17(6), 541-557, 2009.

[14] Azevedo, J.A., & Martins, E.Q.V., “An algorithm for the multiobjective shortest path problem on
acyclic networks”, Investigação Operacional, 11 (1), 52–69, 1991.

[15] Clímaco, J.C.N., & Martins, E.Q.V., “On the determination of the nondominated paths in a
multiobjective network problem”, Methods in Operations Research 40, 255–258, 1981.

[16] Chumbley A., Moore K., Khim J. Johnson's Algorithm. Brilliant. Retrieved from
https://brilliant.org/wiki/

[17] Anonymous (2015). Topological Sort. Algorithmist. Retrieved from
[http://www.algorithmist.com/index.php/](http://www.algorithmist.com/index.php/)

[18] Anonymous. University of Nottingham. Retrieved from
[http://www.cs.nott.ac.uk/~psznza/G5BADS04/graphs2.pdf](http://www.cs.nott.ac.uk/~psznza/G5BADS04/graphs2.pdf)

[19] Corley, H.W., & Moon, I.D., “Shortest paths in networks with vector weights”, Journal of
Optimization Theory and Applications 46, 79–86, 1985.

[20] Shaw, M., & Garlan, D. (1996). Software architecture (Vol. 101). Englewood Cliffs: Prentice Hall.

[21] Jacobson, I., & Ng, P. W. (2004). Aspect-oriented software development with use cases (addison-
wesley object technology series). Addison-Wesley Professional.

[22] Martin, R. C. (2002). Agile software development: principles, patterns, and practices. Prentice Hall.

[23] Gomaa, H. (2001, July). Designing concurrent, distributed, and real-time applications with UML. In
Proceedings of the 23rd international conference on software engineering (pp. 737-738). IEEE Computer
Society.

[24] Shaw, M., & Garlan, D. (1996). Software architecture (Vol. 101). Englewood Cliffs: Prentice Hall.

[25] Leffingwell, D., & Widrig, D. (2000). Managing software requirements: a unified approach.
Addison-Wesley Professional.

[26] Constantine, L. L., & Lockwood, L. A. (1999). Software for use: a practical guide to the models and
methods of usage-centered design. Pearson Education.

[27] Fielding, R. T., & Taylor, R. N. (2000). Architectural styles and the design of network-based
software architectures (Vol. 7). Irvine, USA: University of California, Irvine.

[28] Gomaa, H. (2011). Software modeling and design: UML, use cases, patterns, and software
architectures. Cambridge University Press.

[29] Richard N. Taylor, Nenad Medvidovic, and Eric M. Dashofy.Software Architecture: Foundations,
Theory, and Practice.John Wiley & Sons, © 2010, 736 pages. ISBN-10: 0470167742. ISBN-13: 978-
0470167748



