# Table of Contents

- [1. Introduction](#1-introduction)
- [2. Constraints](#2-constraints)
- [3. General System Description](#3-general-system-description)
- [4. Functional requirements](#4-functional-requirements)
- [5. Interface requirements](#5-interface-requirements)
- [6. Non-functional requirements](#6-non-functional-requirements)
- [7. Software modelling](#7-software-modelling)
- [8. Software Quality Assurance (SQA) requirements](#8-software-quality-assurance-sqa-requirements)


## 1. Introduction

The bank system is a software solution developed to manage bank accounts in a streamlined and efficient manner.

### Why the Software is Being Developed

The software is designed to bridge the gap between traditional banking systems and modern web-based applications. With the rise of digital banking, there's a need for a system that is both robust and user-friendly. This bank system aims to provide a seamless experience for users while ensuring secure and efficient management of bank accounts.

### Most Important Features and Capabilities

- **Backend System**: Built using Flask, it manages the business logic, data models, and API routes. It supports CRUD operations for bank accounts and is equipped to handle different operational modes based on environment variables.
  
- **Frontend Interface**: Developed using Vue.js, it provides an interactive user interface for managing bank accounts. It integrates BootstrapVue for enhanced UI components and VueRouter for efficient route management.
  
- **Infrastructure**: Designed for deployment on Azure, the infrastructure is defined using Bicep. It specifies the resources required for both frontend and backend components and supports different environment configurations.

### Objectives

The primary objective of this software project is to offer a comprehensive banking system that:
- Provides a modern, web-based interface for users.
- Ensures secure and efficient management of bank accounts.
- Is scalable and easy to deploy on cloud platforms, specifically Azure.
- Adheres to best practices in software development, ensuring reliability and maintainability.

In summary, the decision to develop this particular type of software stems from the need for a modern banking system that aligns with current technological advancements while ensuring security and user satisfaction.


## 2. Constraints

Constraints are conditions outside the control of the project that limit the design alternatives. For the bank system, the following high-level constraints have been identified:

### Standards Imposed on the Solution

- **Backend**: The backend system is developed using Flask and relies on SQLAlchemy for database operations. It also uses CORS for handling cross-origin requests.

- **Frontend**: The frontend is developed using Vue.js, with BootstrapVue integrated for UI components.

- **Infrastructure**: The infrastructure is designed for deployment on Azure, defined using Bicep.

### Schedule

The project's development and deployment schedule might be constrained by milestones, release dates, or other external factors.

### Budget

While the exact budget cannot be easily estimated, it's essential to consider the costs associated with cloud deployment, especially on platforms like Azure.

### Preferred Software Programming Language(s)

The primary programming languages used are:
- **Backend**: Python (Flask framework)
- **Frontend**: JavaScript (Vue.js framework)

### Required Development Tools

- **Backend**: Flask, SQLAlchemy
- **Frontend**: Vue.js, BootstrapVue
- **Infrastructure**: Bicep for Azure deployment

### Handling of Security Requirements

- The backend system uses environment variables for configuration, which can include sensitive information like database credentials.
- The infrastructure files indicate the use of secure parameters, especially for database-related configurations.

### Potential Risks

- **Database Security**: Ensuring the security of the database, given that it contains sensitive bank account information.
- **Deployment**: Potential issues during deployment to Azure, especially if configurations are not set correctly.

### Policy and Regulation

The system must adhere to banking regulations and data protection policies, especially when handling user data and transactions.

In summary, these constraints provide a framework within which the bank system operates. It's crucial for developers, DevOps, and Software Engineers to be aware of these constraints to ensure the successful development, deployment, and operation of the system.


## 3. General System Description

### System Context

The bank system is a comprehensive solution designed to manage bank accounts. While it can function as a self-contained software, it consists of multiple components that interact with each other:

- **Backend (`iebank_api`)**: Manages the business logic, data models, and API routes. It interfaces with the database and provides endpoints for the frontend.
  
- **Frontend**: Provides the user interface, allowing users to interact with their bank accounts. It interfaces with the backend through API calls.
  
- **Infrastructure**: Contains the infrastructure-as-code files for deploying the application to Azure.

### System Environments and Modes

- **Environments**:
  - **Local**: For local development and testing.
  - **Development (`dev`)**: For staging and pre-production testing.
  - **GitHub CI (`ghci`)**: For continuous integration and testing. 
  - **Production**: For live deployment and user access.

- **Modes**:
  - **Normal**: Regular operation with full functionality.
  - **Recovery**: In case of failures, ensuring data integrity and availability.
  - **Debug**: For identifying and resolving issues.

### User Characteristics

- **Input Display and User Interface**: The frontend provides a web-based interface developed using Vue.js. It's designed to be user-friendly and intuitive.
  
- **Operator Control Requirements**: The backend provides various API endpoints for CRUD operations on bank accounts, ensuring operators have full control over data management.
  
- **User Operations and Practices**: Users can create, read, update, and delete bank accounts. They can also view transaction histories and perform fund transfers.

### Operational Scenarios

- **Normal Operation**: Users access the frontend to manage their bank accounts. The frontend communicates with the backend to fetch or update data. The backend interacts with the database to store or retrieve information.
  
- **Disaster Mode**: In case of a system failure, the recovery mode ensures data integrity and availability. Regular backups and data redundancy measures are in place to handle such scenarios.

### Standards, Procedures, and Processes Used in this Project

- **Documentation Procedures**: The repository contains README files and inline comments to guide developers.
  
- **Software Coding Standards**: The backend, developed in Python, follows PEP 8 coding standards. The frontend, developed in JavaScript, adheres to ES6 standards.
  
- **Reports**: Error logs and system reports are generated to monitor system health and performance.
  
- **Review Standards & Git Branching Strategy**: Mandatory pull requests alongside code reviews are conducted before merging changes to the main branch to ensure code quality and functionality. Another branch rule for the `main` branch is to require working deployments in other branches before merging them to `main`. In addition, signed commits are required when submitting pull requests to the main branch.


## 4. Functional requirements

### Business Functions

**Account Management**: The system allows users to create, read, update, and delete bank accounts.

**Transaction Management**: Users can view transaction histories and perform fund transfers between accounts.

### Engineering Algorithms and Business Rules

- The system uses standard CRUD operations for account management.
- Transactions are timestamped and recorded in the order they occur.
- Fund transfers between accounts are atomic to ensure data consistency.

### Sources of Inputs

- **Manual Data Entry**: Users can input data through the frontend interface, such as creating a new account or initiating a transaction.
- **Backend API**: The frontend fetches data from the backend through API calls.

### Input Validity and Validation

- Inputs for account creation, such as account number and user details, are validated for format and uniqueness.
- Transaction amounts are checked for validity, ensuring they don't result in negative balances.

### Processing Requirements

- **Validity Checks**: Before processing transactions, the system checks for sufficient funds and valid account numbers.
- **Sequence of Operations**: Transactions are processed in the order they are received.
- **Error Handling**: In case of invalid inputs or system errors, appropriate error messages are displayed to the user.
- **Degraded Operations**: In case of system failures, the recovery mode ensures data integrity and availability.

### Outputs

- **Account Details**: Users can view their account details, including balance and transaction history.
- **Transaction Receipts**: After each transaction, users receive a detailed receipt.

### Requirements Traceability Matrix (RTM)

| Requirement ID | Description                          | Source File/Module       |
|----------------|--------------------------------------|--------------------------|
| FR-01          | Account Creation                     | `backend/iebank_api/routes.py` |
| FR-02          | Transaction Management               | `backend/iebank_api/routes.py` |
| FR-03          | Input Validation                     | `backend/iebank_api/models.py` |
| FR-04          | Error Handling                       | `backend/iebank_api/routes.py` |
| FR-05          | Display Account Details              | `frontend/src/App.vue`   |
| FR-06          | Display Transaction Receipts         | `frontend/src/App.vue`   |

The RTM helps in ensuring that each functional requirement is implemented and can be traced back to its source in the software.


## 5. Interface requirements

The bank system interfaces with both users and potentially external systems or hardware devices. Here are the major interfaces:

### User Interfaces

**Frontend Web Interface**: The primary interface for users. Developed using Vue.js, it provides an interactive platform for users to manage their bank accounts. This interface allows users to:
- Create, view, update, and delete bank accounts.
- Initiate and view transactions.
- View account details and transaction history.

### External Interfaces

**Backend API Interface**: The frontend communicates with the backend through a set of API endpoints. This interface facilitates:
- Fetching account details.
- CRUD operations on bank accounts.
- Transaction management.

**Database Interface**: The backend system interfaces with a database to store and retrieve information related to bank accounts and transactions. It uses SQLAlchemy for database operations, ensuring a seamless interaction with the database.

**Infrastructure Interface**: The system interfaces with Azure for deployment. The infrastructure-as-code files, defined using Bicep, specify the resources and configurations required for deploying the application on Azure.

Even if this bank system is not used in interfaces with external hardware devices or other application systems, the above interfaces will always be crucial for the operation and deployment of the bank system.


## 6. Non-functional requirements


### Security

- **Authentication**: The system should have a secure authentication mechanism to ensure that only authorized users can access their bank accounts.
  
- **Authorization**: Once authenticated, users should have specific permissions based on their roles, ensuring they can only perform actions they are authorized to.

### Availability

The system should be available 24/7, with scheduled maintenance windows preferably during off-peak hours to minimize disruption to users.

### Reliability

The bank system should process transactions correctly and completely. It should have a high probability of successful operation without unexpected terminations or errors.

### Recoverability

In the event of system failures, the system should be able to recover to its last known good state. Data backups should be regularly taken, and there should be mechanisms in place for data restoration.

### Business Continuity

In case of catastrophic events, the system should have a business continuity plan that ensures:
- Resumption of critical functions within an acceptable timeframe.
- Protection and recovery of sensitive data.
- Minimal disruption to users.

### Maintenance and Support

- **Maintenance**: Regular updates should be scheduled to ensure the system is up-to-date with the latest security patches and feature enhancements.
  
- **Support**: A dedicated support team should be available to address user queries, issues, and provide technical assistance.

### Performance, Capacity, and Scalability

- **Performance**: The system should be able to handle a large number of simultaneous users without performance degradation.
  
- **Capacity**: Based on current data:
  - Support for at least 10,000 simultaneous users.
  - Handle up to 1 million bank account entries.
  
- **Scalability**: As the user base grows, the system should be scalable to accommodate increased transaction volumes. It should be designed to handle at least a 20% growth in business transactions annually for the next 3-5 years.

### Technical Reviews, Audits, and Walk-Through

- **Review Meetings**: Scheduled quarterly to assess system performance, security, and user feedback.
  
- **Technical Reviews**: Conducted semi-annually to evaluate code quality, system architecture, and adherence to best practices.
  
- **Pass/Fail Criteria**: Based on system uptime, performance metrics, security audits, and user satisfaction scores.

## 7. Software modelling

### Use Case and Sequential model

Given the bank system's primary functionality revolves around account management and transactions, let's consider a use case for "Account Creation".

#### Use Case Name: Create Account

**Summary**: To enable users to manage their finances, they must first create a bank account. This use case outlines the steps involved in account creation.

**Basic Flow**:
1. The use case starts when a user indicates the desire to create a new bank account.
2. The system requests essential details like name, email, and initial deposit amount.
3. The user provides the required details.
4. The system checks if an account with the provided email already exists.
5. If not, the system creates a new bank account, assigns an account number, and initializes it with the provided deposit amount.
6. The system confirms successful account creation and displays the account number to the user.

**Alternative Flows**:
- **Step 4**: If an account with the provided email already exists, the system displays an error message, and the use case returns to step 2.
  
**Extension Points**: None for this use case.

**Preconditions**: The user does not have an existing account with the provided email.

**Postconditions**: The user now has a bank account and can perform transactions.

**Business Rules**:
- Each user can have multiple bank accounts, but each account must have a unique email associated with it.
- The initial deposit amount should be greater than a predefined minimum value.


### Class model

The bank system's primary data structure revolves around the concept of an `Account`. Here's a breakdown of the class model:

#### Class: Account

**Attributes**:
- **id**: A unique identifier for each account.
- **name**: The name associated with the account.
- **account_number**: A unique 20-digit number assigned to the account.
- **balance**: The current balance of the account, initialized to 0.0 by default.
- **currency**: The currency type for the account, defaulting to "€".
- **status**: The status of the account, defaulting to "Active".
- **created_at**: The timestamp indicating when the account was created.

**Methods**:
- **__repr__**: Returns a string representation of the account, primarily the account number.
- **__init__**: Initializes the account with a name and currency. It also generates a random 20-digit account number and sets the default values for balance and status.

This class model provides a foundational structure for managing bank accounts within the system. It encapsulates the essential attributes and behaviours associated with a bank account.

<img src="https://ummcsnegloedxcrwlucz.supabase.co/storage/v1/object/public/chatgpt-diagrams/2023-09-19/457a6013-4356-4e5f-83fd-b9d66342a939.png" alt="Account Class Diagram" width="40%">


### Database modelling

The DFD below shows how data flows through the system:

![Detailed Data Flow Diagram](https://ummcsnegloedxcrwlucz.supabase.co/storage/v1/object/public/chatgpt-diagrams/2023-09-19/86aa0e64-53d4-4200-a161-0b80061157c9.png)




## 8. Software Quality Assurance (SQA) requirements

### Quality Plan

While specific procedures might be defined in an organization's documentation, based on the repository, we can infer the following:

- **Change Control**: Changes to the project scope are managed through pull requests on GitHub. Major changes require approval from lead developers or maintainers.

- **Configuration Management**: Multiple development builds are tracked using Git branches. Stable versions are merged into the main branch.

- **Release Control**: Before releasing software, it undergoes thorough testing. Verification ensures the software functions correctly, while validation ensures it meets requirements.

- **Testing Description**: Testing is conducted at various levels, including unit testing and functional testing. Automated tests ensure code quality and functionality.

- **Defect Tracking**: Defects are tracked using GitHub issues. Developers can report bugs, and they are addressed based on priority.

### Test Plan

- **Testing Approach**: The system undergoes unit tests for individual components and integration tests for overall functionality. Testing tools like `pytest` are used.

- **Testing Tasks to be Performed**: Tasks include testing CRUD operations for accounts, transaction processing, and error handling. Developers and QA teams share responsibilities.

#### Functional Tests

**The following two functional tests were added aside from the base given ones:**

1. `test_update_account(testing_client)`
This test is designed to validate the functionality of updating an account in the Flask application. Initially, an account is created with certain attributes (name, country, and currency). The test then performs a `PUT` request to the `/accounts/<id>` endpoint, aiming to update the name of the account with ID `1`. The assertion checks that the response status code is `200`, indicating a successful update. This test ensures that:
- The API endpoint for updating an account (`PUT /accounts/<id>`) is **functioning correctly**.
- The account data can be **updated** and is **processed** successfully by the server.

2. `test_delete_account(testing_client)`
This test aims to validate the deletion functionality of an account in the Flask application. Similar to the previous test, an account is first created. The test then performs a `DELETE` request to the `/accounts/<id>` endpoint, intending to delete the account with ID `1`. The assertion checks that the response status code is `200`, indicating a successful deletion. This test ensures that:
- The API endpoint for deleting an account (`DELETE /accounts/<id>`) is **functioning correctly**.
- The account data can be **deleted** and is **processed** successfully by the server.

Both functional tests are crucial in validating that the API endpoints for updating and deleting accounts are working as intended, ensuring data integrity and reliable functionality in the application.


#### Unit Tests

**The following two unit tests were added apart from the base ones:**

1. `test_update_account_status()`
This test focuses on the **status attribute** of the `Account` model. Initially, an account instance is created and the test asserts that its default status is "Active". Subsequently, the status is updated to "Inactive" and the test asserts that this change is accurately reflected in the model. Essentially, this test ensures that:
- The `status` attribute can be **updated** correctly.
- The updated status can be **retrieved** accurately from the model.

2. `test_update_account_balance()`
This test is centered around the **balance attribute** of the `Account` model. An account instance is created and the test asserts that its initial balance is `0.0`. After updating the account balance to `100.0`, the test asserts that this new balance is accurately reflected in the model. In essence, this test verifies that:
- The `balance` attribute can be **updated** correctly.
- The updated balance can be **retrieved** accurately from the model.

Both unit tests are pivotal in ensuring that the `Account` model behaves as expected when its attributes are manipulated, providing a safeguard against potential issues in the application logic.



### Testing Schedule

Testing milestones align with development sprints. Key milestones include the completion of unit tests, integration tests, and regression tests.

### Documentation Plan

- **Planned Documentation**: The repository includes README files for setup and usage. Additional documentation might include API documentation, design documents, and user manuals. The main source of documentation will be this document, the Software Requirements Specifications.

- **Documentation Schedule**: Documentation updates align with feature releases. Developers are responsible for updating relevant documentation when introducing or modifying features.

### Delivery, Installation, and Acceptance

- **Installation**: Users can set up the system locally following the provided README instructions. For production deployment, infrastructure-as-code files for Azure are provided.

- **Usability**: The frontend is designed to be user-friendly, with intuitive interfaces for account management and transactions.

- **Acceptance**: The system is considered ready for production when it passes all tests, meets performance benchmarks, and receives approval from stakeholders.