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
  
- **Review Standards**: Code reviews are conducted before merging changes to the main branch to ensure code quality and functionality.


## 4. Functional requirements
## 5. Interface requirements
## 6. Non-functional requirements
### System maintenance and support
## 7. Software modelling
### Use Case and Sequential model
### Class model
### Database modelling
## 8. Software Quality Assurance (SQA) requirements
### Test plan