# IE Bank - Software Requirements and Specifications

## Table of Contents

1. [Introduction](#1-introduction)
2. [Constraints](#2-constraints)
3. [General System Description](#3-general-system-description)
    - [System](#a-system)
    - [System Architecture Design](#b-system-architecture-design)
    - [Release Strategy & Environments Design](#c-release-strategy--environments-design)
4. [Functional Requirements](#4-functional-requirements)
5. [Interface Requirements](#5-interface-requirements)
6. [Non-functional Requirements](#6-non-functional-requirements)
    - [System Maintenance and Support](#a-system-maintenance-and-support)
7. [Software Quality Assurance (SQA) Requirements](#7-software-quality-assurance-sqa-requirements)
    - [Test Plan](#a-test-plan)
    - [Test Case Descriptions](#b-test-case-descriptions)


## 1. Introduction

This document outlines the Software Requirements and Specifications for the "IE Bank" project, as requested by IE Bank Corp. The project involves developing new features and deploying the web application to a new User Acceptance Testing (UAT) environment.

## 2. Constraints

The project is constrained by the following:

- Microsoft Azure cloud services
- Flask for backend development
- Vue.js for frontend development
- GitHub Workflows for CI/CD

## 3. General System Description

### a. System

The backend of the application is developed using the Flask framework in Python. It incorporates pytest for unit and functional tests and uses GitHub Workflows for deployment to Azure and facilitating CI/CD.

The frontend of the application is built using Vue.js and also uses GitHub workflows for deploying the frontend to Azure and enabling CI/CD.

The infrastructure of the application is deployed using the concept of infrastructure as code. For Azure deployment, Bicep files are employed in combination with GitHub Workflows to deploy the necessary resources to Azure, allowing for CI/CD.

### b. System Architecture Design

In response to a request from the IT directors, a significant change was made to the system architecture. Previously, the application was only deployed to a single environment, the development environment. Now, the architecture includes a new UAT environment in addition to the existing Development environment.

To support this change, new resources were deployed to Azure. The development environment consists of the following resources:

1. Azure Database Server
2. Azure Database
3. Azure App Service Plan
4. Azure App Service (x2)

The UAT environment replicates the same resources in parallel to prevent interference between environments. Additionally, Azure Monitor and Application Insights are deployed in both the development and UAT environments to facilitate application maintenance. These resources are linked to their respective environments for issue logging and reporting.

### c. Release Strategy & Environments Design

The release strategy and environment design follow a specific logic based on branch management. The 'main' branch of the frontend or backend contains the code intended for deployment to the UAT environment. GitHub Workflows are implemented to restrict certain jobs in the workflow from running, depending on which branch has code being pushed or has had a pull request approved. The logic for deployment is as follows:

1. If the main branch has code being pushed or a pull request approved, its code will be deployed to the UAT environment.
2. If any other branch, excluding main, has code pushed or a pull request approved, its code will be deployed to the Development environment.

## 4. Functional Requirements

As per the IT directors' instructions, the functional requirements include:

- The user must be able to access a home page when first accessing the application.
- The user must be able to view all of the accounts they have created.
- The user must be able to create a new account.
- When creating an account, the user must be able to specify its name, currency, and country.
- After creating an account, the user must see a success message in the account menu.
- The user must be able to delete an account.
- The user must be able to edit the name and country of an account.

## 5. Interface Requirements

The application includes two main user interfaces:

1. **Home Page**
   - This is the landing page for all users who enter the root path of the application. It includes a button that redirects the user to the Accounts Menu interface.

2. **Accounts Menu**
   - This menu allows the user to view, edit, create, and delete accounts. It features a table displaying the created accounts, with each row having edit and delete buttons. Additionally, there is a button outside the table for creating new accounts.

Regarding Application Programming Interfaces (API), the application includes Create, Remove, Update, and Delete (CRUD) APIs to allow user input to manipulate accounts in the application's database.

## 6. Non-functional Requirements

### a. System Maintenance and Support

For application maintenance, Azure Monitor and Azure Application Insights will be utilized to log potential errors and issues arising from the use of the application. An alert system will also be implemented to notify about possible DDoS attacks.

## 7. Software Quality Assurance (SQA) Requirements

The backend of the application incorporates unit and functional tests to ensure quality and reliability. The following functional tests are implemented:

- `test_get_accounts`: Tests the `/accounts` route of the Flask application, checking that the response status code is 200.

- `test_dummy_wrong_path`: Tests a non-existent route of the Flask application, checking that the response status code is 404.

- `test_create_account`: Tests the `/accounts` route by sending a POST request with JSON data and checking that the response status code is 200.

- `test_update_account`: Tests the `/accounts` route by sending a PUT request with JSON data and checking that the response status code is 200.

- `test_get_account`: Tests the `/accounts/<id>` route by sending a GET request and checking that the response status code is 200.

- `test_delete_account`: Tests the `/accounts/<id>` route by sending a DELETE request and checking that the response status code is 200.

- `test_root`: Tests the `/` route by sending a GET request and checking that the response status code is 200.

- `test_skull`: Tests the `/skull` route by sending a GET request and checking that the response status code is 200.

The unit tests include:

- `test_create_account`: Tests the Account model in the `iebank_api.models` module by creating a new Account object and verifying that its attributes are defined correctly.

### a. Test Plan

For UAT, the following test cases plan should be followed:

| Test Case | Module | Functionality | Description |
| --- | --- | --- | --- |
| T-001 | Home | View Home Page | Verify that the home page is displayed when the user enters the root path of the application, with a button labeled "Accounts." |
| T-002 | Home | View Accounts Menu | Verify that clicking the "Accounts" button redirects the user to the "Accounts" menu. |
| T-003 | Accounts | Create an account | Verify that clicking the "Create Account" button opens the "Create a new account" modal. |
| T-004 | Accounts | Create an account | Verify that all fields in the modal are editable. |
| T-005 | Accounts | Create an account | Verify that, when the user fills all fields and clicks "Submit," the modal closes, and the new account is visible in the "Accounts" menu. |
| T-006 | Accounts | Edit an account | Verify that clicking the "Edit" button of a row in the "Accounts" menu opens a modal with the "Name" and "Country" fields. |
| T-007 | Accounts | Edit an account | Verify that, when the user changes any field and clicks "Confirm," the changes are reflected in the Accounts menu. |
| T-008 | Accounts | Delete an account | Verify that clicking the "Delete" button on an account deletes the account and removes it from the table. |
