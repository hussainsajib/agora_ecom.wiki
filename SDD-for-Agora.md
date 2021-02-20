**Table of Contents**
<!-- MarkdownTOC autolink="true" bracket="round" -->

- [Introduction](#introduction)
	- [Purpose](#purpose)
	- [Scope](#scope)
	- [Terminologies](#terminologies)
	- [Contributor](#contributor)
	- [Document Overview](#document-overview)
- [Application Overview](#application-overview)
- [Specific Requirements](#specific-requirements)
	- [Requirements of Seller/Admin](#requirements-of-selleradmin)
	- [Requirements of Buyer/User](#requirements-of-buyeruser)
	- [Advanced Requirements](#advanced-requirements)
- [Major Use Cases](#major-use-cases)
	- [User Authentication System](#user-authentication-system)
	- [Product Management System](#product-management-system)
	- [Cart Management System](#cart-management-system)
	- [Order Management System](#order-management-system)
- [Domain Class Diagram](#domain-class-diagram)
- [Design Considerations](#design-considerations)
- [Architectural Design](#architectural-design)
- [System Design](#system-design)
- [Database Design](#database-design)
- [Security Design](#security-design)
	- [Authentication and Authorization](#authentication-and-authorization)
	- [Password Management Policy](#password-management-policy)
	- [Additional Identity Management Features](#additional-identity-management-features)
	- [Data at Rest](#data-at-rest)
	- [Data in Transit](#data-in-transit)
	- [Loggin and Monitoring](#loggin-and-monitoring)
- [Release Plan](#release-plan)
- [References](#references)
- [Appendices](#appendices)

<!-- /MarkdownTOC -->

## Introduction
The Software Design Document (SDD) for any application is expected to provide detailed information about the application in focus. 

### Purpose
The purpose of this document remains in line with that common purpose. This document is expected to prodive it's readers a detiled view of the specific problems that the application is looking to solve, high-level view of the architectural design, system design, data design, security aspect and most importanty the use cases that the application is willing to address.

### Scope
This document will provide a reference point for designing the actual software. This document will work as a proof of concept and would to demonstrate the operational feasibility of the project. This document should not be used as the alternative for financial feasibility analysis rather can lay the foundation for that. 

The scope of the application would be for a single vendor but should facilitate different types of product categories. The target customer of the application is scoped by the will of the vendor and would facilitate only the customers who are willing to buy products online. 

### Terminologies
The following table contains a brief summary of each of the terminologies or tech jargons used in this document. Keep this handy if you are a non-tech person.

|Term|Explanation/Definition|
|-|-|
|Web Service|Web based application that provides just data rather than providing actual page|
|REST|Representational State Transfer. Software architecture standard to help interacting web services|

### Contributor
The following person(s) are(is) the contributor(s) for this document:

* Md. Hussainul Islam Sajib: m.hussainul.islam@gmail.com

### Document Overview
This document is divided into several sections. The second section talks about the application itself, like the problem it is trying to address, the basic concept of the app, scopes, and limitations of the app. Then section three enlists the specific requirements that the app need to meet to become a _Minimum Viable Product (MVP)_. The fourth second discusses the uses cases of the application. The fifth section talks about the design cosiderations for the app. That is how the application will work. The sixth section discusses the architectural stack of this project. The seventh section will talk about the system design. The eighth section contains the data design for this app. The ninth section discusses about the security aspect or design of the project. The last two sections discusses the release plan and reference.


## Application Overview
The application would be a modular and decoupled e-commerce platform that is easily replicable and easily deployable. There are numerous e-commerce platforms ou there. However, the main purpose of building this was to create a structure that can be easily used by small to medium business owners to build and deploy their own e-commerce website. For this reason, the application has to be dynamic, abstracted, modular, and decoupled. On top of that, it should be built in such a way that it can be deployed with least amount of configurations.

The main purpose of this application would be to facilitate both buying and selling of unknown types of products, because we are trying to build a generic system of e-commerce. Although this application is expected to serve only one vendor, it should make the management of the product lines effortless. The vendor should also be able to sell different types of products using the same platform.

From the buyer's point-of-view, this application should be as effortless as possible. The buyers should be able to purchase something with minimum number of  interactions. However, convenience should not compromise the security. The application should take the privacy and confidentiality of the customer as one of its top priorities.

Specific application requirements and major use cases would be discussed later in the document. However, any specific situation may evolve over time and development team may consider adding some feature or reconsider implimenting already mentioned features.

## Specific Requirements
This is an application that is heavily based on interactions (both user and admin) and data. So, the application is expected to do something in a certain way. Also, this is expected to have some features to cater the requirements of the both parties. In our analysis of the requirements, would then segregate the requirements of seller/admin and user/customers.

### Requirements of Seller/Admin
* Add new information
* Modify existing information
* Delete existing information
* Query information
* Dashboard with analysis
* Run additional queries/analysis
* Dashboard for sales analysis
* Send emails to customers

### Requirements of Buyer/User
* Register a new account with email address
* Register a new account with social accounts
* Login to the account
* Reset Password
* Change personal information
* Delete account
* Suspend account
* View all products
* View products based on a category
* View a specific product
* Search for a product
* Add a product to cart
* Remove a product from the cart
* View and modify the cart
* Make payments for the products
* Check the order
* Cancel an order
* Track an order

### Advanced Requirements
* Parties should be able to send messages
* Email subscription system
* Auto email sending
* Chatbot
* Product reporting system
* Complaint system
* Inventory Management System for seller

## Major Use Cases

### User Authentication System
![Use case diagram of user authentication system](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/use_case_user_authentication_system.svg)

### Product Management System
![Use case diagram for product management system](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/use_case_product_management_system.svg)

### Cart Management System
![Use case diagram for cart management system](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/use_case_cart_management_system.svg)

### Order Management System
![Use case diagram for order management system](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/use_case_order_management_system.svg)


## Domain Class Diagram
![Domain class diagram](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/domain_class_diagram.svg)


## Design Considerations
The major design considerations for this service are:

* Easily customizable
* Deployable with minimal configuration
* Modular and decoupled in nature
* Keeping the implementation of front-end independent
* Serving information with minimal latency
* Keep personally identifiable information of customer secure

## Architectural Design
We will be following MVC architectural design pattern to implement this application. MVC stands for _Model-View-Controller_. This would make the implementation and modification of the application easier. This would also be congruent to our primary goal to design and create a e-commerce platform that can be easily deployable and customizable for different scenario. 

In addition, this application will be primarily divided into two sections: backend and frontend. The backend will be responsible for most of the logic, persisting data, and serving the data. The frontend will be completely segregated from the back and will handle the user interface (UI) of the application. The UI will depend primarily on the requirements of the vendor and can have customizable implementation for cross platform devices. This means that the UI could be only web-based, mobile-based, or both. To achieve this, we will implement the backend as a web service rather than a web application. Moreover, as RESTful is currently the defacto standard for web services, the backend will be a RESTful Web Service giving access to some states and functionality.

In essence, the backend will primarily dictate the _Model_ and _Controller_ portion of the design and serve the data that can be used for the _View_ part. On the other hand, the frontend will handle how the data is rendered to make the UI, the _View_ part.


## System Design
![system design diagram on aws](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/system_design.svg)






## Database Design
![Entity Relationship Diagram](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/agora_erd.svg)



## Security Design
Since this project will be a RESTful Web Service, we will need to adhere to the requirements of the REST. For this we will follow the guidelines suggested by [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html). Among all the considerations, the main ones regarding the security are:

### Authentication and Authorization
The authentication and authorization of users would be done through Token-based authentication. This is perfectly aligns with the application design that we are considering; the frontend and backend would be decoupled with the frontend could be implemented for web and/or mobile. For this reason, Session-based authentication would not be suitable. Then we would implement the Tokens using JWT because that is currently the defacto standard for RESTful services. Now, we would encrypt our token using signatures as signatures would cover a wider range of services and scope compared to MACs (Message Authentication Code) [RFC7515](https://tools.ietf.org/html/rfc7515#section-10.5). Other security measurements offered by OWASP would also be considered.

### Password Management Policy
The service will enforce strict password management policy following Memorized Secrets section of [NIST SP 800-63B](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf). This would include:

* Minimum password length of 8 characters
* Maximum password lenght of 128 characters
* Password should contain combination of lowercase, uppercase, number, and special character 
* Password can contain any Unicode characters
* Advised to change at least every 6 months
* Three wrong attemps with exponentially lock the account
* Last 10 passwords cannot be repeated

### Additional Identity Management Features
The service will offer some additional security features that the customer will be able to choose and pick based on their need and convenience:

* Password reset for forgotten password
* Manually change password
* Manually set a password, if it was not set at the time of account creation
* Activate account by verifying their email address
* Add mobile phone number to recover account
* Enable Multi-Factor Authentication
* Enable security questions to recover account
* Enable Single Sign-On (SSO) using OpenID

### Data at Rest
Data at rest would be primarily kept in RDBMS without being being encrypted. However, password and other sensitive data, including PII, are an exception to this rule.

### Data in Transit
The service will transport data only over HTTPS to make it secure. 

### Loggin and Monitoring
The application will also include event logging and monitoring to make a security responsive application. However, the details of this will be updated as the application progresses further.


## Release Plan
`This section is still empty`


## References
* Shirvani, M. (2011). Software architectural considerations for the development of secure software systems. _7th International Conference on Networked Computing_, 84–88.



## Appendices
`This section is still empty`


