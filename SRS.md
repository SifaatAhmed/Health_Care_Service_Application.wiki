# Software Requirements Specification <br/> For <br/> Hospital Help Service Application


**Prepared by**
1. Md. Sifaat - 1632285042
2. Tanjiba Nowrin - 1721461042
3. Md. Imran Hasan - 1711460042
4. Sabbir Hossain Talukder - 1731334042


**North South University**<br/>
**Software Engineering (CSE - 327)**<br/>
**27 July 2020**


# Revision History

|Revision  |Date   |Author(s)   |Description   |
|---|---|---|---|
|1.0 |15.11.2020   |Md. Sifaat   |   |
|2.0 |16.11.2020   |Tanjiba Nowrin  |   |
|3.0 |18.11.2020   |Md. Imran Hasan  |   |
|4.0 |22.11.2020   |Sabbir Hossain Talukder  |   |

# Chapter 1
## Introduction
Hospitals are the institution providing medical & surgical treatment and nursing care for any ill or injured people. It is an integral part of social and medical organizations. The function is to provide complete health care to the needy one, both curative and preventive. The service of our government hospital was not so good. People face a lots of hustle. As a result not everyone getting proper health care in our country. If some of this medical services could be provided online this will decrease the suffering for patient.

### 1.1	Purpose
To Create a "HOSPITAL Help Service" Web Application that provides the ability to check Doctor’s appointment, Covid-19, Reserve hospital bed/cabin, Request or donate blood, Diabetes checkup, Heart care, Emergency, Medicine, and  patient booking list, seek urgent consultation with doctor at any time, tests procedures surgeries rate & reports and ambulance services. Doctor will in touch with their patient from their records for further condition or help. Hospital authority can manage doctors, nurses, patients. So that, they can help those people in need. COVID-19 test & treatment out there.

### 1.2	Intended Audience
* Developers
* Project Testers
* Marketing Department

### 1.3	Intended Use
* **Developers:** <br/>
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

* **Project Testers:** <br/>
Testers can use this SRS to test the software as per requirements. This will make the testing more organize as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

* **Marketing Department:** <br/>
Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how this features will help the clients or users.
 
### 1.4	Product Scope
Basically this web based application is for Hospital patient. This is a completely new application that we will built from scratch which will contain some features and will ease up the sufferings of the patient. Because this will help patient to get proper treatment.<br/>

Benefits of this web application:
1. User can make an appointment with doctor’s at home.
1. User can get emergency services like ICU, Ambulance.
1. User can get emergency blood request or donation service.
1. User can reserve ward or cabin online.
1. User can order COVID-19 test at home.
1. User can get COVID-19 treatment.
1. User can consultant with Doctor as form.
1. User can get the special care for heart patient & diabetes.
1. User can search for alternative medicine brands for similar medicine.
1. Hospital authority can also use this application to update their information and services.

Objective of our web application is to:
1. Give online health service to the patient.
1. Give online health advice to the patients.

Goals:
1. Our goal is to ensure that, no-one would die for want of a health service.
1. Not just better healthcare, but a better healthcare experience.
1. We are providing online service so that user can take instant health care.
1. User can take health tips from online Doctors that would save their time.

### 1.5	Risk Definition
1. For unstable network connection, conversation between User and doctor can be disrupted.
1. Too many server request is not controllable for the server.
1. Too much user at a same time can cause server traffic.
 
 
# Chapter 2
## Overall Description
We are going to build a web based application that will provide hospital management system to the user.  This project is to maintain the doctor appointment, patient details, book patient bed or cabin, emergency service, emergency ICU, blood donation, Covid-19 test, diabetic check-up, cardio check-up and medicine. This platform will have both service recipients and service provider. This system will provide search functionality to facilitate the search for doctor's information. It will show all the information about the doctor.

### 2.1	User Classes and Characteristics
This management system application that will provide very useful medical services to the user. It's very simple to use so anyone can use it for their emergency situation.
* User can be anyone.
* User can be a doctor. 
* User can be emergency help service provider.
* User should understand English.

### 2.2	User Needs
Patients will be using this application for their emergency situations specially diabetic and cardio patients. If they need online emergency service like emergency ambulance, medicines, ICU service, emergency blood service they will find this services from using this application. Doctors, hospital stuff and emergency service providers will be able to communicate with the users using this application. Another application is Covid-19 test. User will get an appointment for the covid-19 test without any hassle. The product is designed for both the service recipients and service provider. It will be a helpful product in a very effective way as it will reduce the tiresome workload from both Users.

### 2.3	Operating Environment
This product will be designed for web based application. All of the users are in the same class, only one type of user exists.<br/>

Operating environment for system is listed below:

* Operating system: Any kind of OS which supports browsing. Our database server and services can operate on any OS like Windows that can supply the database server’s fundamental dependencies and needs.
* Database: SQLite.
* Platform: Python, Django Framework.

### 2.4	Constraints
* The system database used should be an open source technology.
* The system should be implemented in Python language. 
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months.

### 2.5 Assumptions
* Users can read and write English.
* Users have devices that support internet service. 
* Users have internet connection.
* It is assumed that the optimum internet connectivity speed will be more than 512 Kbps. If the bandwidth is less than this then the transaction completion will take more time be to processed and be complete.
* Users are familiar with web browsing and can interact with website.

 
 
# Chapter 3
## Requirements
### 3.1	Functional Requirements
1. **As a user** <br/>
**I would like to** get an appointment for doctor.

#### Confirmation
* User will see the doctor's information. It will show all information about the doctor.  
* User has to register their name, age, contact number.
* User needs to select the available appointment schedule.
* User will get the confirmation message for appointment.

2. **As a user** <br/>
**I would like to** get an appointment for the covid-19 test without any hassle. 

#### Confirmation
* User has to put patient's name, age, phone number, NID number/ birth certificate, email ID and house address.
* User has to select date and time to fix an appointment.
* User will get the test result as mobile message. 
* If the test result is positive, management will suggest the user to contact with doctor immediately and make conversation with Doctor.
* User can get emergency plasma request or donation service.

3. **As a user** <br/>
**I want to** get Emergency medical services (EMS) such as ambulance services, paramedic services, urgent medical care and also oxygen delivery at home <br/>
**So that,** I can get immediate transportation service to hospital or get paramedic services, urgent medical care and oxygen service in home.

#### Confirmation 
* User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number and house address to request emergency medical services (EMS).                                                                                                                                                         
* User have to select which service he/she needed (ambulance / paramedic / urgent medical care / oxygen). 
* User will be able to see if emergency medical services is available or not. 
* User can view Emergency medical services details.
* User can call for reserve an ambulance service or oxygen service.

4. **As a user** <br/>
**I want to** donate or request for blood <br/> 
**So that,** I can donate or get blood in case of emergency. 

#### Confirmation
* User has to choose between donate or request option. 
* User has put his/her name, age, blood group, NID number/Passport number/Birth Certificate number, contact number, email id and location to request or donate blood.
* User can view blood request list if he/she wants to donate. 
* User can search for blood by blood group to check it’s available or not.

5. **As a user** <br/>
**I want to** check my diabetic status <br/> 
**So that,** I can know my sugar level any time.

#### Confirmation
* User has to put his/her name, age.
* User must have a Glucometer machine.
* User can get the direction method of test.

6. **As a user** <br/>
**I want to** know my heart condition <br/> 
**So that,** I can know my cardiac condition.

#### Confirmation
* User has to put his/her name, age, sex, marital status, address.
* User has to face some question to know about his/her heart condition.
* If he/she has sudden severe and central chest pain he has to admit in hospital as soon as possible.
* If above mention condition are not present then he/she should get an appointment and consult with doctor.

7. **As a user** <br/>
**I want to** search similar medicine <br/> 
**So that,** I can get alternative medicine if prescribed one is not found.

#### Confirmation
* User have to put the medicine generic name to search for similar medicine brands.
* User can also search by medicine name.
* User can view the medicine indication.
* User can order medicine from the hospital store.
* User can view the medicine price.                                                                                                                                                         
 
8. **As a user** <br/>
**I want to** reserve or book ward sit or cabin

#### Confirmation
* User has put his/her name, age, NID number/Passport number/Birth Certificate number, contact number and disease to book a ward or cabin.
* User will find Disease wise category.
* User have to select which ward or cabin he/she needed.
* User will able to see ward or cabin available or not.
* User can view ward/cabin details.
* User can call for reserve a ward/cabin.

9. **As a hospital admin** <br/>
**I want to** provide ICU, hospital bed, plasma/blood <br/> 
**So that,** patients can get admit into hospital and also get for treatment.

#### Confirmation

* Hospital authority will update their available bed and cabin list.
* Hospital authority will update their available blood donor list.
* Hospital authority will have all the records of patient & their stuff.

### 3.2	Non Functional Requirements
**Performance Requirements:** <br/>
* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**
* System will use secure database.
* Normal users can just read or write information but they cannot edit or modify existing information.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users.
 
# Glossary
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**ICU:** An intensive care unit (ICU), also known as an intensive therapy unit or intensive treatment unit (ITU) or critical care unit (CCU), is a special department of a hospital or health care facility that provides intensive treatment medicine.

**NID:** The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s license, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.


