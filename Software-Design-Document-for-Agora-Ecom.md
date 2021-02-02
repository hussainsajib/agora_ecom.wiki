**Table of Contents**
<!-- MarkdownTOC -->

- Introduction
	- Purpose
	- Scope
	- Terminologies
	- Contributor
	- Document Overview
- Application Overview
- Specific Requirements
	- Requirements of Seller/Admin
	- Requirements of Buyer/User
	- Advanced Requirements
- Major Use Cases
	- User Authentication System
	- Product Management System
	- Cart Management System
	- Order Management System
- Domain Class Diagram
- Design Considerations
- Architectural Design
- System Design
- Database Design
- Security Design
- Release Plan
- References
- Appendices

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
One of the major design consideration for the application was to make it RESTful. The reasons behind this considerting are:

* Separation of concern (SOC)
* Keeping the implementation of front-end independent
* Serving information with minimal latency

Another major design consideration was to keep things modular and decoupled. This would make the implementation and modification of the application. This would also be congruent to Agile development methodology. Also the implementation would follow Model-View-Controller (MVC) design pattern to follow through with modularity and decoupling principles.


## Architectural Design
`This section is still empty`








## System Design
`This section is still empty`






## Database Design
![Entity Relationship Diagram](https://raw.githubusercontent.com/HussainIslam/agora_ecom/master/design_assets/agora_erd.svg)



## Security Design
`This section is still empty`




## Release Plan
`This section is still empty`


## References
* Shirvani, M. (2011). Software architectural considerations for the development of secure software systems. _7th International Conference on Networked Computing_, 84–88.



## Appendices
`This section is still empty`


