## 1. Introduction

## Introduction

The bank system, as found in the provided GitHub repository, is a comprehensive solution designed to manage bank accounts. It is structured into three main components:

### 1. Backend
This is the core of the system, responsible for handling the business logic, data models, and API routes. It is built using Flask, a lightweight Python web framework. The backend is further divided into:
- **iebank_api**: This module contains the main application initialization, data models for the bank accounts, and the API routes for CRUD operations on these accounts.
- **tests**: This module contains both functional and unit tests to ensure the reliability and correctness of the system.

### 2. Frontend
This component provides the user interface for the bank system. It is developed using Vue.js, a progressive JavaScript framework. The frontend contains:
- **App.vue**: The main Vue component that serves as the entry point for the application.
- **router**: This module manages the routing for the application, directing users to the appropriate components based on the URL.

### 3. Infrastructure
This component contains the infrastructure-as-code files, which are essential for deploying the application to cloud platforms, specifically Azure. The infrastructure is defined using Bicep, a domain-specific language for deploying Azure resources declaratively. The main files include:
- **app-service.bicep**: This file defines the Azure App Service resources required to host both the frontend and backend components of the bank system.
- **dev.parameters.json**: This file contains the parameters for deploying the infrastructure in a development environment.

The bank system is designed to be scalable, secure, and easy to deploy. It leverages modern technologies and best practices to ensure a seamless experience for both developers and end-users.

## 2. Constrains
## 3. General System Description
### System
### System Architecture design
### Release strategy & environments design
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