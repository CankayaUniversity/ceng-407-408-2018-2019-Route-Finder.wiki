# Route Finder Software Design Description

```
İrfan Doğan BACAKSIZ, Ebru GÜNDÜZ, Ali Cem KOÇ, Nilay Gizem TEZER
Department of Computer Engineering, Cankaya University
Dec 14 , 201 8
```
# 1.INTRODUCTION

This document provides detailed information about the requirements of the route finding
system software. It will explain the working principles of the proposed method, and design
of the user interface of this method. This document prepared to guide to users.

## 1.1 PURPOSE

The purpose of this document is providing the details of the proposed project "Optimal route,
public transportation and average cost detection to reach the desired location". This
determination will help local and foreign tourists to plan their travels in the city and see the
average cost of travel for public transport. Our goal is to minimize the time spent by the user
while traveling, to provide English language support to foreign tourists, to guide the public to
public transportation and to calculate the cost of the journey.

## 1.2 SCOPE

For a tourist visiting our country, considering the transportation to the desired destination,
s/he will want to do this in the easiest way, in the shortest time and with the mean cost. The
main purpose of this project is to help travelers to design travel routes in the best way before
they start traveling. The main motivation of the traveler to use this application is to see the
public transportation information and average fare information that will be used to plan its
journey in the best way and to get the knowledge of the popular places on the route. The
software itself will be developed using Swift Programming Language and popular place
suggestions will be made by using CreateML.

## 1.3 GLOSSARY

```
Term Definition
```
```
SDD Software Design Description
```
```
Stakeholder People with any interest in project’s outcome
```
```
A* A* Search algorithm is one of the best and popular technique
used in path-finding and graph traversals.
```
```
Mobile application A mobile application, most commonly referred to as an app,
is a type of application software designed to run on a mobile
device, such as a smartphone or tablet computer.
Table 1 : Glossary of SDD
```

## 1.4. REFERENCES

[2] IEEE. “IEEE Std 1016-2009 IEEE Recommended Practice for Software Design
Description”. IEEE Computer Society. 20 July 2009.

## 1.5. OVERVIEW OF THE DOCUMENT

This section provides information about the contents of the rest of the document as follows:
Section 2 describes the problem and details the design of this project along with the class
architecture. Section 3 displays and explains the block diagram of the system, which is
designed according to use cases in SRS document.

## 1.6. MOTIVATION

We are a group of senior students in computer engineering department who are interested in
machine learning. As a group, in this project we aimed to help tourists to plan their travels in
the city, to see the average cost of transportation for public transport and travel. We are
working on the IOS application that will determine the most optimal travel plan, and we have
searched how to use the Swift Programming Language to improve the processes required for
this subject. On the other hand, we have searched the CreateML for machine learning to
improve this process.

# 2. DESIGN OVERVIEW

## 2.1 Description of Problem

Especially when tourists visit our country, they encounter various problems in address
descriptions about places to visit. The most important of these problems is the lack of foreign
language knowledge in our country, so people cannot clearly describe the address. That's why
tourists usually want to travel by taxi. However, as they will pay money a lot more than
normal public transport when using a taxi, this situation of causes tourists to travel less.
Also, there are some problems for local tourists in our country. For example, according to
statistical research conducted in October, the highest number of accidents occurred in
Ankara[1]. If people prefer public transport, the accident rate will also decrease. The software
provided in this SDD enables local and foreign tourists to easily use public transport.

## 2.2 Technologies Used

This software will be developed with Swift programming language for use on IOS platforms.
The target platform will be Mac OS X and development environment will be Xcode.


## 2.3 Architecture Design

### 2.3.1 Simulation Design Approach

### 2.3.1.1 Class Diagram

```
Figure 1 : Class Diagram of Route Finder System
```
```
Figure 1 displays classes used in this system. In Create Plan class, the plan retrieves the
necessary information from the user to create. Route System master class here, is responsible
of all main operations. In this class, with the information gathered from the Create Plan class,
the location is checked on the map in order to create the route and to check the accuracy of
the collected information. In the GUI class, a plan is created from the generated routes.
```
## 2.3.2 Architecture Design of Route Finder System

### 2.3.2.1 Create Plan

```
Summary: This system is used by participant. The participant can select his/her location,
determine the target position, select the time to start the journey, select the travel types.
```
```
Actor: User
```
```
Precondition: The user must be connected to the Internet and keep the location settings
open.
```

```
Basic Sequence:
```
1. The user selects his/her own location to begin the journey or sharing the current
    location into the system.
2. The user selects the desired destination location.
3. The user can choose the type of travel he wishes to travel on.
4. The user can select when to start travel.
5. The user can start to create his/her plan by selecting the create plan button.

```
Exception:
● Location error due to cellular data or another external factor.
● Incorrect orientation if map information is out of date.
```
```
Post Conditions: User must fill start and destination location information, travel type
information and start time information.
```
```
Priority: High
```
### 2.3.2.2 Plan Menu

```
Summary: This system is used by participant. The participant can see the details of the plan
that he/she selected on the previous page on this page.
```
```
Actor: User
```
```
Precondition: The user must enter the information requested on the previous page correctly.
In other words, click “Create Route” button.
```
```
Basic Sequence:
```
1. The user can select one of the alternative departure time.
2. The user sees the details about the plan that he has chosen.
3. The user can see his / her own plan on the map.

```
Post Condition: None
```
```
Exception: Confirmation of an incorrect or out-of-date route
```
```
Priority: Medium
```

## 2.3.3 Project Plan

```
Table 2 : Gantt Chart of Work Plan
```
Descriptions for the work packages and their assignees are presented in Table 2. We decided
that we can obtain best results if we distribute the workload evenly.

| Work Package                                   | Brief Description                                                                                                                                                         | Assignee(s) |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| Project Proposal Form                          | Making a project proposal to  the consultant to get  the project.                                                                                                         | Team        |
| Project Selection Form                         | The document of formalize  the project, after the project  advisor has accepted  the project proposal.                                                                    | Team        |
| Research About Project                         | Investigation of similar  projects and applications in  our project.                                                                                                      | Team        |
| GitHub Repository                              | Opening and organizing of  the project’s GitHub page.                                                                                                                     | Team        |
| Project Work Plan                              | Represents our whole  development plan of the  project.                                                                                                                   | Team        |
| Literature Review                              | Researching, reading,  documenting and making  comparison the articles about  the project and the  algorithms used in  the project.                                       | Team        |
| Preparing Software   Requirement Specification | Determination, research and  documentation of what the project  will do                                                                                                   | Team        |
| Preparing Project Webpage                      | Designing, writing and  publishing of the project  web page.                                                                                                              | Team        |
| Preparing Software  Design Document            | Specifying how to perform  the actions specified  in Software Requirement  Specification and the  design of the project.                                                  | Team        |
| Project Report                                 | Collecting every data,  research, design and  work in a single document.                                                                                                  | Team        |
| Meeting and Tracking Form                      | Document each meeting  about the project  and sign the project advisor.                                                                                                   | Team        |
| Preparing Presentation                         | Presentation slide  designing and scripting  the presentation flow.                                                                                                       | Team        |
| Dataset                                        | Research about popular places.  The names, google ratings, addresses  and phone numbers of these  places are written to  the excel file according  to the type of places. | Team        |
| Learning Swift Programming Language            | Researching and learning  the Swift programming language.                                                                                                                 | Team        |

```
Work Package Brief Description Assignee(s)
```
```
Project Proposal Form Making a project proposal to
the consultant to get the
project.
```
```
Team
```
```
Project Selection Form The document of formalize
the project, after the project
advisor has accepted the
project proposal.
```
```
Team
```
```
Research About Project Investigation of similar
projects and applications in
our project.
```
```
Team
```
```
GitHub Repository Opening and organizing of
the project’s GitHub page.
```
```
Team
```

```
Project Work Plan Represents our whole
development plan of the
project.
```
```
Team
```
```
Literature Review Researching, reading,
documenting and making
comparison the articles about
the project and the
algorithms used in the
project.
```
```
Team
```
```
Preparing Software
Requirement Specification
```
```
Determination, research and
documentation of what the
project will do
```
```
Team
```
```
Preparing Project Webpage Designing, writing and
publishing of the project web
page.
```
```
Team
```
```
Preparing Software Design
Document
```
```
Specifying how to perform
the actions specified in
Software Requirement
Specification and the design
of the project.
```
```
Team
```
```
Project Report Collecting every data,
research, design and work in
a single document.
```
```
Team
```
Meeting and Tracking Form Document each meeting
about the project and sign the
project advisor.

```
Team
```
```
Preparing Presentation Presentation slide designing
and scripting the presentation
flow.
```
```
Team
```
```
Dataset Research about popular
places. The names, google
ratings, addresses and phone
numbers of these places are
written to the excel file
according to the type of
places.
```
```
Team
```

```
Learning Swift
Programming Language
```
```
Researching and learning the
Swift programming
language.
```
```
Team
```
# 3. USE CASE REALIZATION

## 3.1. Project Components

```
Figure 2 : Block Diagram of System Components
```
## 3.1.1. Brief Description of Figure 2

The components of the Route Finder project are shown in the figure 2. All designed systems
of the system are displayed in the block diagram in the figure. There are two main
components of the system which have their own sub-systems.


### 3.1.1.1 GUI Design

The GUI design is responsible for the interaction between actors and the system. The
components of the Route Finder project are shown in the figure 2. All designed systems of
the system are displayed in the block diagram of the figure. The system has four main
components with its own subsystems. The Main Page has a sub-system named toolbar, and
the toolbar has four subsystems called Get Location, Travel Type, Departure Time, and
Create Plan. The subsystem of the Plan Page called the toolbar has a subsystem called
Alternative Routes. The subsystem of the Map Page called the toolbar has three subsystems,
Voice, Center, and Exit. Finally, the subsystem of the Trip Plan Page's toolbar has a
subsystem called Route Plan.
The Main Page is a start page. Here the user is expected to enter the desired information to
create a travel plan. In the Plan page offers an alternative route within the information
received from the user in the Main Page. The desired type of route is created on the Trip Plan
Page.

### 3.1.1.2 Map Processing

Map Processing is responsible for all locations processing. Find Departure/Arrival Location
checks the accuracy of the user's location on Google Maps. If the location entered is not
found by google map, the user is asked to re-enter the information. In the Create Route
section, various routes are created with the location information received.

## 3.2 User Interface

In this section of the document, layout of the pages are presented in below figures.

### 3.2.1 Overview of User Interface

### 3.2.1.1 Main Page Layout

The main page is the interface that the user of the software will see when opening the
application (Figure 3 ). On the main page, the user is asked to enter the location information
and the location information of the destination that user wants to go to. Then the user is
expected to choose the travel type. Finally, on this page, the user is expected to select the
time to start travel. The user can create the plan by pressing the “Create Plan” button after
entering the required information. After this button is pressed, the plan page is displayed to
the user (Figure 4 ).


```
Figure 3 : Main Page Layout
```
### 3.2.1.2 Plan Page Layout

In this page, the user sees alternative times to selected departure time on the main page. In
addition to this, the user can select any of the alternative routes on this page.


```
Figure 4 : Plan Page Layout
```
### 3.2.1.3 Trip Plan Page Layout

The Trip Plan page is the page shown after the user created the plan on the main page and
plan page. In the other words, it is the page showing the details of the plan the user created.
These details indicate;

```
● The departure time at which the user will take the bus.
● The station at which the user should take the bus/subway/train
● The average time to arrive at the destination
● The name of the station that should land
● The plan of the route along the journey
● The average fare that you will spend on your journey.
```
After checking all the details, the user clicks on the “MAP” button and the user sees route on
the map (Figure 6 ).


```
Figure 5 : Trip Plan Page Layout
```
### 3.2.1.4 Map Page Layout

On this page, the user can see the plan she created on the map.

```
Figure 6 : Map Page Layout
```

# REFERENCES

[1] Anonymous.Trafik. Retrieved from [http://www.trafik.gov.tr/SiteAssets/istatistik/Ekim18.pdf](http://www.trafik.gov.tr/SiteAssets/istatistik/Ekim18.pdf)
[2] Richard N. Taylor, Nenad Medvidovic, and Eric M. Dashofy.Software Architecture: Foundations, Theory,
and Practice.John Wiley & Sons, © 2010, 736 pages. ISBN-10: 0470167742. ISBN-13: 978- 0470167748
[3] Gomaa, H. (2011). Software modeling and design: UML, use cases, patterns, and software architectures.
Cambridge University Press.
[4] Fielding, R. T., & Taylor, R. N. (2000). Architectural styles and the design of network-based software
architectures (Vol. 7). Irvine, USA: University of California, Irvine.
[5] Constantine, L. L., & Lockwood, L. A. (1999). Software for use: a practical guide to the models and
methods of usage-centered design. Pearson Education.
[6] Gomaa, H. (2001, July). Designing concurrent, distributed, and real-time applications with UML. In
Proceedings of the 23rd international conference on software engineering (pp. 737-738). IEEE Computer
Society.
[7] Jacobson, I., & Ng, P. W. (2004). Aspect-oriented software development with use cases (addison-wesley
object technology series). Addison-Wesley Professional.


