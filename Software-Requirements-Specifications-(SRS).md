## 1. Introduction

This bank system is a comprehensive solution designed to manage bank accounts. It is structured into three main components:

#### Backend
This is the core of the system, responsible for handling the business logic, data models, and API routes. It is built using Flask, a lightweight Python web framework. The backend is further divided into:
- **iebank_api**: This module contains the main application initialization, data models for the bank accounts, and the API routes for CRUD operations on these accounts.
- **tests**: This module contains both functional and unit tests to ensure the reliability and correctness of the system.

#### Frontend
This component provides the user interface for the bank system. It is developed using Vue.js, a progressive JavaScript framework. The frontend contains:
- **App.vue**: The main Vue component that serves as the entry point for the application.
- **router**: This module manages the routing for the application, directing users to the appropriate components based on the URL.

#### Infrastructure
This component contains the infrastructure-as-code files, which are essential for deploying the application to cloud platforms, specifically Azure. The infrastructure is defined using Bicep, a domain-specific language for deploying Azure resources declaratively. The main files include:
- **app-service.bicep**: This file defines the Azure App Service resources required to host both the frontend and backend components of the bank system.
- **dev.parameters.json**: This file contains the parameters for deploying the infrastructure in a development environment.

The bank system is designed to be scalable, secure, and easy to deploy. It leverages modern technologies and best practices to ensure a seamless experience for both developers and end-users.

## 2. Constraints

The bank system, as outlined in the provided GitHub repository, operates within certain constraints that are essential for its functionality and deployment:

**Environment Configuration**: The backend system uses environment variables to determine its operational mode. It can run in:
* Local mode (`local`)
* Development mode (`dev`)
* GitHub CI mode (`ghci`)
* Production mode (default if none of the above)

**Database Constraints**: The backend system is designed to interact with a database, and specific environment variables such as `DBHOST`, `DBNAME`, `DBPASS`, and `DBUSER` are essential for its operation.

**Infrastructure Constraints**:
* The system's infrastructure is designed for deployment on Azure.
* The application's backend (`ie-bank-api-dev`) runs on Python 3.11, while the frontend (`ie-bank-dev`) operates on Node 18 LTS.
* The infrastructure is set up to run in a `nonprod` environment by default, as indicated in the `dev.parameters.json` file.
* The default location for deployment is set to `North Europe`.

**Frontend Constraints**: The frontend of the application is developed using Vue.js and relies on specific libraries and configurations, including BootstrapVue.

**Backend Constraints**: The backend system is developed using Flask and relies on SQLAlchemy for database operations. It also uses CORS for handling cross-origin requests.

**Testing Constraints**: The system has both functional and unit tests. The functional tests focus on route responses, while the unit tests ensure the correct creation of bank accounts.

These constraints provide a framework within which the bank system operates and are essential for its correct functionality and deployment. It's crucial for DevOps and Software Engineers to be aware of these constraints to ensure the successful deployment and operation of the system.


## 3. General System Description

The bank system is a comprehensive solution designed to manage bank accounts, offering both a frontend user interface and a backend API for handling data operations.

#### System

The bank system is divided into three primary components:

- **Backend (`iebank_api`)**: This is the heart of the system, built using Flask. It manages the business logic, data models, and API routes.
  
- **Frontend**: Developed using Vue.js, this component provides the user interface, allowing users to interact with their bank accounts.
  
- **Infrastructure**: Contains the infrastructure-as-code files, essential for deploying the application to Azure.

#### System Architecture Design

- **Backend**:
  - The backend initializes using environment variables to determine its operational mode.
  - It uses SQLAlchemy for database operations and Flask for defining API routes.
  - CORS is implemented to handle cross-origin requests.

- **Frontend**:
  - The frontend is structured around Vue components.
  - It uses VueRouter for managing routes, directing users to the appropriate components.
  - BootstrapVue is integrated for UI components.

- **Infrastructure**:
  - The infrastructure is defined using Bicep, a domain-specific language for Azure.
  - It specifies the resources required for both frontend and backend components.
  - Environment-specific parameters are defined in `dev.parameters.json`.

#### Release Strategy & Environments Design

- **Backend**:
  - The backend can operate in various modes: local, development, GitHub CI, and production. This flexibility allows for different configurations based on the deployment environment.

- **Infrastructure**:
  - The infrastructure is designed for deployment on Azure, with parameters specified for a `nonprod` environment in the `dev.parameters.json` file.
  - The default deployment location is set to `North Europe`.

This architectural design ensures scalability, security, and ease of deployment. It leverages modern technologies and best practices to provide a seamless experience for both developers and end-users.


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