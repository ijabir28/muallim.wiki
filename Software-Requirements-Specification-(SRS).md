# Chapter 1
## Introduction
### 1.1 Purpose
Every year, millions of Muslims go to Mecca, Saudi Arabia, on a religious pilgrimage known as the "Hajj."
Due to the enormous number of pilgrims, limited Hajj season, and particular geographical region for pilgrim
mobility, Bangladeshi authorities and Hajj organizers face a difficult challenge in managing Hajj operations.
The enormity of the Hajj pilgrimage is unrivaled, and travelers encounter a slew of issues.Many agencies have
failed to deliver on their pledges to provide pilgrims with different amenities after they arrive in Mecca-Medina
in the past. Our goal is to design a project management system that will give better services and clear rules to
users so that they may make the best decision possible. The website gives a list of recognized agencies as well
as instructions with contact information to help consumers distinguish between false and genuine documents
also it will help with notice and package information about the Hajj.

### 1.2 Intended Audience
This document is intended for:

* Project Manager
* Developers
* QA

### 1.3 Intended Use
* **Project Manager**: This document will help the project managers to structure and
organize his/her team. So that the project can be completed on time and also meets
all the requirements.
* **Developer**s: This document will help the developers to focus on the portion of the
work according to priority. Developers can use the document as a reference to do the
work perfectly. This enhances the productivity of the developers.
* **QA**: This document will help the testing team to test the product efficiently and
perfectly. Finding bugs will be much easier using this document as a reference.

### 1.4 Product Scope
  This Hajj Management System will provide better services and proper guidelines to the user. 
* The Database contains every information about a hajji, authorized hajj agencies, monazzems and guides. 
* Details of any registered hajji could be inserted through the website to the database by admin members.
* The website provides a list of authorized agencies and the guides with their contacts for people to differentiate between fake and original ones. 


### 1.5 Risk Definition
* Too many server requests is not controllable for the server.
* Too much user at a same time can cause server traffic.

# Chapter 2

## Overall Description
Our team wants to create a project management system "muallim" and that will provide better services and proper guidelines to the user. 
We develop this based on some important notes.
* Lack of proper information about the Hajj & umrah Agencies.
* Lack of information about the Hajj & umrah  Packages.
* It will provide proper information.
* Economically friendly.
* It will be helpful for mass people to find information easily.
### 2.1 User Classes and Characteristics
This web based application helps Haji who want to go for Hajj or umrah. Those who want to go for Hajj & umrah can take proper guidelines from this application. This application is user friendly so anyone can use this application to get the proper information.
* user can be an haji.
* user can be any people.
* user can be a Hajj & umrah Agencies.

### 2.2 User Needs
Haji will be using this application to get Hajj & umrah proper guidelines. if they want they can buy Hajj & umrah  Packages for agencies who are approved by the government.

### 2.3 Operating Environment
* Operating environment for the haji help service is as listed below:
    * Operating system: Any kind of OS which supports browsing.
    * Database: SQLite.
    * Platform: JavaScript, ReactJs Framework.

### 2.4 Constraints
This product is based on serverless architecture. Therefore, some of the constraints are:  
**From a business perspective**  
* Reduced overall control.
* Vendor lock-in requires more trust for a third-party provider.
* Additional exposure to risk requires more trust for a third-party provider.
* Security risk.
* Disaster recovery risk
* Cost is unpredictable because the number of executions is not predefined
 
**From a developer perspective**
* Immature technology results in component fragmentation, unclear best practices.
* Architectural complexity.
* The discipline required against function sprawl.
* Testing locally becomes tricky.
* Significant restrictions on the local state.
* Execution duration is capped.
* Lack of operational tools 

**From a user perspective**
* Unless architected correctly, an app could provide a poor user experience as a result of increased request latency.

### 2.5 Assumptions
* Users can read and write English.
* Users have devices that support internet service.
* Users have internet connection .
* Users are familiar with web browsing and can interact with website

# Chapter 3
## Requirements
### 3.1 Functional Requirements
1. **As a user,**<br/>
**I want to** purchase packages online.<br/>
**so that,** I can browse and purchase packages from anywhere<br/>

**Confirmation**<br/>
* Users will be able to browse and choose packages online
* Users can choose between packages
* Users can buy packages online

2. **As a user,**<br/>
**I want to** get important notices through text messeges<br/>
**so that,** I don't miss any important notices<br/>

**Confirmation**<br/>
* Users will be notified of any important notices.
* Users will get through text message
* Users can be notified through email also

3. **As a user,** <br/>
**I want** a valid license agency that is approved by the government <br/>
**so that,** I can decide which agency I will choices for my hajj <br/>

**Confirmation**<br/>
* User can see which agencies are approved by the government which one is not
* Users can choices for different agencies for the list
* Users can see some past history of the agencies
* Users can see if they fall into a fake agency
* Users can communicate with agencies

4. **As a user,**<br/>
**I want to** know all the packages and what it delivers<br/>
**so that,** I can decide which packages are best for me in my budget<br/>

**Confirmation**<br/>
* Users can see which agencies offer which packages
* Users can compare packages
* Users can get packages details
* Users can custom their packages

5. **As a user,**<br/>
**I want to** be able to pay both online and offline<br/>
**so that,** I have the flexibility to choose between options.<br/>

**Confirmation**
* Users will be able to pay through VISA/MasterCard or any other bank card.
* User will be able to pay through mobile banking systems like bKash, Nagad, Rocket, etc.
* User will be able to pay through bank check/cash directly to our office.

6. **As a user,**<br/>
**I want to** be able to take a virtual tour.<br/>
**so that,** I can visit all the places and events of Holy Hajj and Umrah virtually.<br/>

**Confirmation**<br/>
* User will be able to travel the places of Makkah and Madinah virtually.
* User will be able to see the events during Holy Hajj and Umrah virtually.

7. **As a user,**<br/>
**I want to** be able to message the support team directly<br/>
**so that,** I can get my queries and get my questions answered directly <br/>

**Confirmation**<br/>
* User will be able to send direct massage though message box. 
* User will be able to talk via chat message with support team to clarify their queries. 

8. **As a user,**<br/>
**I want to** be able to see vlogs of people participating in holy Hajj and Umrah <br/>
**so that,** I can be able to know about the experience of other people <br/>

**Confirmation**<br/>
* User will be able to go to vlog section from the navigation menu 
* User will be able to other people vlogs about participating Holy Hajj and Umrah from the vlog option.


### 3.2 Non Functional Requirements

#### Performance Requirements:
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

#### Security Requirements:
* The system will use a secure database.
* Normal users can just read or write information but they can not edit or modify existing information.

#### Error Handling:
* OS must handle expected or non-expected errors in ways that prevent loss in information and long downtime period.

#### Safety Requirements:
* System use must not cause any harm to human users.

# Appendix A
## Glossary
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**Muallim:** The word muallim (معلم) is an Arabic word. It means teacher. Often the guide of a kafila (group) of hajj/umrah doing people is called muallim.

**Kafila:** The group of people who are doing hajj/umrah is called kafila.
