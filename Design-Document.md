
## Introduction

### Product Description
The IE Bank Corp’s bank account management system is undergoing an upgrade to introduce new features that enhance user experience and improve data management. 

### Why the Software is Being Developed
This upgrade's main objective is to enhance the bank's account management system by adding the "country" field to the account creation and administration procedure. This will improve data accuracy and organisation by enabling improved reporting and categorisation. The updated homepage will also act as a main point of entry for users, enhancing accessibility and navigation inside the program.

### Key Features and Capabilities

* New “Country” Field: The system will now collect and store country information for every bank account. 
* Homepage: A new homepage will be created for users, accessible via the root URL. This page will navigate the user to accounts page.

### Objectives

*  Enhanced Data Integrity: By adding the country field, the system will be better able to manage accounts by location, which will enable more precise data segmentation and reporting.
*  Improved User Interaction: The homepage will offer a user-friendly interface that simplifies navigation. 
* User Acceptance Testing (UAT): To ensure the new features meet business needs and function as intended, the system will be deployed to a UAT environment, mimicking the production environment. 


## Assumptions and Constrains

### Assumptions

1.	Availability of Hardware/Software Platform: Throughout the project, it is anticipated that the required software platforms (Flask for the backend, Vue.js for the frontend, PostgreSQL for the database, and cloud platforms like Azure) and hardware infrastructure  will be functional for different environments. 
2.	Developments in Technology: It is assumed that there will be no significant technological disruptions during the project’s timeline. Continued support for all libraries and services currently in use, including Flask and the PostgreSQL database, will be stable during the project’s lifecycle, as well as the versions of environments software for backend, frontend and database.
3.	Availability of Personnel: Assumption behind personnel, is that developers, testers, business analysts, and system administrators, will be available in project participation. Furthermore, all team members have the necessary technical skills including knowledge of Flask , Vue.js, PostgreSQL and App Services on Azure.
4.	Availability of Specific Equipment: It is assumed that teams have access to any specific hardware required. Additionally, all necessary tools for testing and different environment databases will always be accessible and properly configured..
* Additional: The project assumes that any necessary data migration or other historical data previous to country field will be performed smoothly.


### Constraints


1.	Standards (Hardware/Software) Imposed on the Solution:

The solution must adhere to industry standards such as RESTful API design, use of HTTPS for secure communication. The web application must be compatible with the following:
* OS: Linux-based servers running Ubuntu 22.04 LTS.
* DB: PostgreSQL Flexible Server on Azure, configured with 1 vCore, 2 GiB memory, and 640 max IOPS.
* Azure: Azure App Service Plan - B1.

2.	Schedule:

The project timeline is strictly defined:

* Analysis & Setup: September 1-5, 2024 - Finalize requirements, set up environments (local, cloud), and repositories. Configure CI/CD pipelines.

* Initial Development: September 6-12, 2024 - Develop core backend (API for CRUD operations) and frontend (account management interface). Begin unit testing.

* Integration & Feature Completion: September 13-19, 2024 - Complete backend and frontend features. Perform integration tests to ensure seamless interaction between components.

* UAT Deployment & Testing: September 20-26, 2024 - Deploy to UAT environment on Azure. Conduct functional tests and gather stakeholder feedback.

* Bug Fixes & Final Testing: September 27-30, 2024 - Address bugs, perform final testing, and optimize system performance.

* Production Deployment: October 1-7, 2024 - Finalise deployment to production environment, ensuring the system is stable and ready for use.


3.	Budget:

The approximate budget for this project will consist of Azure Services and employee salaries. In my case, the employees will be interns from IE university with a monthly pay of $400. These will include full-stack developer, DevOps engineer and QA engineer.
Combing the two components together, my total estimated cost would be 1200 + 134.32 - roughly $1400 allocated for budget.


| **Service**                          | **Details**                                                                 | **Estimated Cost/Month** |
|--------------------------------------|-----------------------------------------------------------------------------|--------------------------|
| **1. App Service Plan**              | Azure App Service (Linux)                                                   |                          |
|                                      | B1 (Basic) App Service Plan (suitable for development and UAT)              |                          |
|                                      | $54.75/month per instance for B1 (1 vCPU, 1.75 GB RAM, 10Gb)                |                          |
|                                      | Quantity: 2 (UAT, Development)                                              | $109.50                  |
|--------------------------------------|-----------------------------------------------------------------------------|--------------------------|
| **2. Azure Database for PostgreSQL** | Flexible Server – PostgreSQL, Burstable B1ms (1 vCPU, 2 GB RAM)              |                          |
|                                      | Approx. $12.41/month per instance                                           |                          |
|                                      | Quantity: 2 (UAT, Development)                                              | $24.82                   |
|--------------------------------------|-----------------------------------------------------------------------------|--------------------------|
| **Total Estimated Monthly Cost**     |                                                                             | $134.32                  |

4.	Preferred Software Programming Language(s):

* Backend: Python.
* Frontend: JavaScript.
* Infrastructure: Bicep, Yaml.
* Database: SQL, SQLite.


5.	Required Development Tools:

* Version control via GitHub with the GitHub flow model.
* Continuous Integration/Continuous Deployment (CI/CD) pipelines via Azure DevOps.
* Azure: Azure App Service, Azure PostgreSQL Flexible Server, Azure Application Insights.
* Development: VSCode with several extensions. (+ python 3.11.5)
* PostgreSQL - UAT and development and SQLite - local.


6.	Handling of Security Requirements (to be implemented):

* Authentication: Authentication methods such as multi-factor authentication (MFA) and OAuth 2.0 for verifying user identities.
* Encryption: Use protocols like TLS/SSL to encrypt data transmitted between the client and server.
* Input Validation: Validate user inputs to prevent attacks like SQL injection.

7.	Potential Risks:

* Delays: There could be numerous reasons for delays such as testing failure, database connection, deployment.
* Integration Failures: Issues integrating the new “country” field into the existing data model could lead to inconsistencies.
* Poor function implementation: Stakeholders or end-users may reject the new features during UAT.
* Low skill level from team: It is important to have highly skilled interns to deliver efficient code within timeline.
* Data Loss: Development code could be lost during process if not backed up properly.

8.	Policy and Regulation:
* Proper configuration of branch protection in Github, accurate code overview before pulling to main.
* Correct Resource Groups use in Azure, keeping credentials and secrets information private.

## General System Description

### System Context

Frontend 

* Function: The frontend serves as the interface between the user and the system, where users can perform actions like creating, updating, and deleting bank accounts.
* Interface: The frontend communicates with the backend API using HTTP requests (GET, POST, PUT, DELETE).
* Technology: Built using a JavaScript framework with Vue.js.

Backend 

* Function: Processes requests from the frontend, communicates with the database, returns responses and handles operations like creating, retrieving, updating, and deleting accounts.
* Interface: The backend exposes RESTful API endpoints for the frontend to interact with, and it communicates with the database using SQLAlchemy.
* Technology: The backend is built using Flask (Python), and communicates with the database using SQLAlchemy(local), PostgreSQL(UAT, DEV).

Database

* Function: The database stores all the data of the system, including account details (name, balance, currency, status, country). It is responsible for managing and retrieving this data.
* Interface: The backend communicates with the database using SQL queries.
* Technology: PostgreSQL, SQLAlchemy a relational database management system.

### Infrastructure Architecture Design

The infrastructure for this project will be hosted on Microsoft Azure.

Infrastructure Components:

1. GitHub Repositories:

* SWD_FE: contains the source code for the frontend of the application.
* SWD_BE: contains the backend code, including API logic and connection to databases.
* SWD_INF: manages the infrastructure-as-code , responsible for defining and provisioning the Azure resources using Bicep.
* Each repository has a secret key (AZURE_CREDENTIALS) that stores the Azure Service Principal (SP) credentials.

2. Azure Service Plan:

* (ashats-asp-dev / ashats-asp-uat)
*  For both UAT and development environments, the service plan will allocate the necessary CPU and memory resources.

3. App Service

* Frontend (ashats-fe-dev / ashats-fe-uat): Hosting a web application, App Service pulls code from the SWD_FE repository during deployments.
* Backend (ashats-be-dev / ashats-be-uat): Hosts the backend services that interact with the PostgreSQL databases. The backend service is configured with environment variables  for its connection to the database and is deployed from the SWD_BE repository.

4. PostgreSQL Flexible Server 

* ashats-dbsrv-dev / ashats-dbsrv-uat databases store the application data for the development and UAT environments, respectively.

5. Azure Subscription 

* Development (BCSAI2024-DEVOPS-STUDENTS-A-DEV) and another for UAT (BCSAI2024-DEVOPS-STUDENTS-A-UAT).
* Crucial for testing in UAT before deploying changes to production 


Infrastructure Architecture Diagram:

<img width="853" alt="Screenshot 2024-10-14 at 19 04 16" src="https://github.com/user-attachments/assets/05c1d524-4671-4154-b1d2-f00ce7809ceb">


### Environments Design

1. Local Development Environment

Purpose: Used for developing and testing features locally, especially new country attribute before deploying to the cloud. 
Components:
* Local database. (local.db, SQLAlchemy)
* Flask running locally in development mode ("ENV": "local",).
* Vue.js development server.
* Local environment configuration. (NODE_ENV= local)

2. Development Environment 

Purpose: A shared environment for development and testing in the cloud.
Components:
* Azure App Service (Frontend & Backend).
* Azure Database for PostgreSQL. (Just for development).
* Application Insights for monitoring and debugging.

3. User Acceptance Test Environment

Purpose: Similar to production environment, but isolated for testing purposes, verifying that the system works as expected before releasing to production.
Components:
* Azure App Service (Frontend & Backend).
* Azure Database for PostgreSQL (Just for UAT).
* Application Insights for monitoring and testing.
* Configured with stricter policies (e.g., no debug mode) 


### Release Strategy

The release strategy includes promoting code and infrastructure across environments from development to UAT and finally to production.

Deployment Process:

1. Local Development:
* Developers work on features locally.
* Test locally.
* Once ready, code is pushed to GitHub.

2. Development Stage:
* Developers commit code to repositories.
* A merge to the development branch triggers the GitHub Actions workflow, automatically deploying to dev environment.
* Testing is primarily focused on functionality.

3. UAT Stage:
* Once the code is stable, a pull request is made to the main branches of repositories.
* After Pull request or manually triggered via GitHub Actions (workflow_dispatch), the UAT environment is updated for UAT.
* UAT testing focuses on validation by users and final check before production.

Infrastructure:
* Bicep Files: Used to define and deploy the infrastructure (App Service, PostgreSQL) for each environment.
* Environment-Specific Parameters: Configuration such as API environment, environment-specific variables are provided through parameter files (dev.parameters.json, uat.parameters.json).


## Functional requirements


| Requirement ID | Description                                                   | Engineering Algorithms/Business Rules                                      | Source of Inputs                          | Range of Validity/Validation                 | Processing Requirements                                      | Outputs Required                  | Status             |
|----------------|---------------------------------------------------------------|----------------------------------------------------------------------------|-------------------------------------------|------------------------------------------------|---------------------------------------------------------------|-----------------------------------|--------------------|
| FR-01          | Allow users to create a new bank account                       | Generates unique account number, sets balance to 0.0                        | Manual data entry (name, currency, country)| Name must be non-empty; currency must be a valid code (€ or $)| Validate required fields, ensure currency is valid, log action | New account details in JSON format| Implemented        |
| FR-02          | Allow users to retrieve all existing accounts                  | None                                                                       | None (GET request)                        | None                                           | Fetch all accounts from database, handle errors                | List of accounts in JSON format   | Implemented        |
| FR-03          | Retrieve a single account by ID                                | None                                                                       | Account ID (URL parameter)                | Account ID must exist, return 404 if not found| Fetch account by ID, log errors if not found                   | Account details in JSON format    | Implemented        |
| FR-04          | Update existing account details                                | Updates specific fields (name)                                    | Manual data entry (name)         | Name  must be non-empty             | Validate inputs, ensure account exists, handle database errors | Updated account details in JSON   | Implemented        |
| FR-05          | Delete an account by ID                                        | Deletes the account if it exists                                           | Account ID (URL parameter)                | Account ID must exist, return 404 if not found| Verify account existence, handle database errors               | Deletion confirmation message     | Implemented        |
| FR-06          | Ensure unique account numbers                                  | Randomly generates 20-digit account number                                | Automatically generated                   | Must not duplicate existing account numbers   | Check for uniqueness in database, retry if collision occurs    | Unique account number             | Implemented        |
| FR-07          | Display account balance                                        | None                                                                       | None (GET request)                        | Account ID must exist, balance must be non-negative | Fetch balance from database, handle errors if account not found| Account balance in JSON format    | Implemented        |
| FR-08          | Provide error messages for missing fields                      | Checks for missing required fields                                         | Manual data entry (incomplete form)       | Fields must not be empty                      | Validate required fields, return 400 Bad Request on errors     | Error message in JSON format      | Implemented  |
| FR-09          | Store account creation timestamps automatically                | Captures the time of account creation in the database                       | Automatically set on account creation     | The timestamp must reflect the correct creation time | Save timestamps as UTC format in the `created_at` field      | Account creation time in JSON     | Implemented        |
| FR-10          | Display list of accounts in the accounts page                  | Fetch all accounts and display in table format                             | GET request to API (/accounts)            | All accounts must be fetched from backend API                  | Display accounts in a table format with details                 | Display accounts in a table format      | Implemented
| FR-11          | Ensure account balance starts at 0.0                           | Automatically sets balance to 0.0 during account creation                  | Automatically generated (on account creation) | Balance must be zero initially                | Set balance to 0.0 during creation                              | Account balance initialized to 0.0| Implemented        |
| FR-12          | Format account details for consistent API responses            | Structures the account data (ID, name, account number, balance, etc.) for API responses | Account data from the database            | All fields must be correctly populated before sending the response | Ensure all account fields (ID, name, balance, currency, etc.) are formatted before response | JSON response with structured account data | Implemented        |
| FR-13          | Return 404 for non-existent account deletions                  | Ensures account exists before deletion                                     | Account ID (URL parameter)                | Account must exist, return 404 if not found   | Check existence, handle errors, rollback on failure            | 404 error message                 | Implemented        |
| FR-14          | Support account creation through POST API                      | Validates input, saves new account to database                             | JSON payload (name, currency, country)    | Name and country must be non-empty; currency must be valid     | Validate fields, log action, store in database                 | Created account details in JSON   | Implemented        |
| FR-15          | Display homepage when users access the root URL                | Load homepage with welcome message                                         | URL Access ("/")                          | None                                           | Serve the homepage component from frontend                      | Display welcome message and navigation to accounts page        | Implemented        |
| FR-16          | Return appropriate HTTP status codes                           | Sends appropriate status codes (200, 400, 404) based on success or failure | API requests (POST, GET, PUT, DELETE)     | Must return correct status codes based on operation outcome   | Validate operation success, return status codes accordingly    | HTTP status codes (200, 404, etc.)| Implemented        |
| FR-17          | Display confirmation on account deletion                       | Sends confirmation message to frontend after account is deleted            | Account deletion                          | None                                           | Verify deletion success, log action                             | Confirmation message              | Implemented        |
| FR-18          | Automatically set account status to "Active" when created      | Sets the account status to "Active" by default when a new account is created | Automatically set during account creation | Status must always be set to "Active" upon account creation   | Ensure the status is initialized to "Active" during creation | Status field set to "Active"      | Implemented        |
| FR-19          | Log database connection info in `/skull` route                 | Returns the current database connection information                         | None (GET request to `/skull`)            | Database info must be valid and accessible       | Return connection details like host, port, username              | Display database connection info  | Implemented        |
| FR-20          | Allow users to navigate to accounts page from homepage         | Provide a navigation button from homepage                                  | Button click on homepage                  | Button click must be valid and linked to accounts page         | Redirect to accounts page upon button click                     | Navigate to accounts page         | Implemented        |

 
## Non-functional requirements

 
#### 1. **Security**

| Security Requirement ID | Description                                                                                  | Status        | Environment            |
|-------------------------|----------------------------------------------------------------------------------------------|---------------|------------------------|
| **SEC-01**             | Ensure that all communication between the frontend and backend is using TLS (HTTPS).| Implemented   | Development, UAT |
| **SEC-02**             | Ensure that database credentials and secrets are stored securely using Github secrets.        | Implemented   | Development, UAT|
| **SEC-03**               | Logs should be stored securely and include access logs for tracking failed/successful login attempts. | In Progress   | Development, UAT, Production |
| **SEC-04**               | Database connections should be secured, and only the backend server should have access to the database. | Implemented   | UAT |
| **SEC-05**               | Sensitive environment variables should not be hardcoded and should be managed securely.       | Implemented   | Development, UAT |

#### 2. **Availability and Reliability**

| Requirement ID | Description                                                                                               | Status        | Environment            |
|----------------|-----------------------------------------------------------------------------------------------------------|---------------|------------------------|
| **AR-01**      | The system must maintain 99.9% availability during working hours                                           | In Progress   | Production             |
| **AR-02**      | The system should support automatic backup server in case of a failure                                     | In Progress   | Production             |
| **AR-03**      | Schedule maintenance windows for updates outside business hours                                            | Planned       | Production             |
| **AR-04**      | Ensure the backend services (Flask API) auto-restart on failure                                      | Implemented   | Development, UAT       |
| **AR-05**      | The system should handle at least 1000 users  |  In progress | Production

#### 3. **Recoverability**

| Requirement ID | Description                                                                                           | Status          | Environment |
|----------------|-------------------------------------------------------------------------------------------------------|-----------------|-------------|
| **RC-01**      | The system should support automatic database backups                    | In Progress     | Development, UAT, Production |
| **RC-02**      | The system should be able to restore the latest database backup within 15 minutes of a disaster.        | In Progress     | UAT, Production |
| **RC-03**      | Application recovery should occur within 10 minutes of failure.                                        | In progress    | Development, UAT, Production |
| **RC-04**      | Database backup integrity must be verified automatically        | In Progress   | UAT, Production |
| **RC-05**      | The system should go back to the last stable state within 30 minutes in case of critical failures. | Planned         | UAT, Production |

#### 4. **Business Continuity**

| Requirement ID | Description                                                                                                 | Status          | Environment        |
|----------------|-------------------------------------------------------------------------------------------------------------|-----------------|--------------------|
| **BC-01**      | The system must support business continuity by switching to a failover environment.        | Planned    | Production          |
| **BC-02**      | The system must ensure zero data loss for critical transactions in case of system failure.                    | Planned         | UAT, Production     |
| **BC-03**      | Ensure critical business processes continue without disruption during a disaster.          | Planned   | Production          |
| **BC-04**      | Test with real-time failover scenarios to ensure the system performs as expected.         | Planned         | UAT, Production     |
| **BC-05**      | Maintain communication with users during a disaster to keep them informed about service status.               | Planned         | UAT, Production     |

#### 5. **Cost Management**

| Requirement ID | Description                                                                                      | Status          | Environment        |
|----------------|--------------------------------------------------------------------------------------------------|-----------------|--------------------|
| **CM-01**      | Optimise database size                                               | Implemented     | UAT    |
| **CM-02**      | Limit the number of environments running concurrently                          | Implemented   | UAT, Development     |
| **CM-03**      | Track and review cloud expenses monthly to ensure costs are under control.                         | Implemented     | UAT, Development    |
| **CM-04**      | Implement budgets and alerts for monthly cloud expenses.                                           | In Progress        | UAT, Production     |
| **CM-05**      | Use free-tier resources where applicable.          | Implemented     | Development        |


#### 6. **System Maintenance and Support**

| Requirement ID | Description                                                                                       | Status           | Environment        |
|----------------|---------------------------------------------------------------------------------------------------|------------------|--------------------|
| **MS-01**      | Application logs must be continuously monitored for errors and anomalies.                          | Implemented      | UAT    |
| **MS-02**      | The system must have alerts configured for downtime or critical failures.                          | In Progress      | UAT, Production     |
| **MS-03**      | Users can report issues directly through a support page linked to the system. | Planned          | UAT, Production     |
| **MS-04**      | Ensure all development environments are synced with production configurations for testing purposes. | In Progress      | Development, UAT    |
| **MS-05**      | Regular backups should be scheduled to ensure minimal data loss in case of a system failure.       | Implemented      | UAT    |


## Software modelling

### Use Cases and Sequential models

Create Account:

| **Use case**       | **Create Account**                                         |
|--------------------|------------------------------------------------------------|
| **Summary**        | A user can create a new bank account (name, currency, country) |
| **Basic Flow**     | 1. The user accesses the "Create Account" form on the frontend.<br> 2. The system requests the name, currency, and country details.<br> 3. The user provides the required details.<br> 4. The frontend sends the information to the backend API (POST /accounts).<br> 5. The backend validates the data and creates the account in the database.<br> 6. The backend responds with the newly created account details.<br> 7. The frontend displays a confirmation message and updates the accounts list with the new account. |
| **Alternative Flows** | In step 5, if the required fields (name) are missing, the backend returns a 400 Bad Request error. |
| **Preconditions**  | The user must have access to the account creation. |
| **Postconditions** | The account is created in the system, and the user can now view it in the accounts list. |
<img width="584" alt="Screenshot 2024-10-10 at 17 46 20" src="https://github.com/user-attachments/assets/99cca4e4-e79c-4ac8-8494-4aa2fcf2e662">



Delete Account:

| **Use case**       | **Delete Account**                                         |
|--------------------|------------------------------------------------------------|
| **Summary**        | A user can delete a bank account, removing it from the database. |
| **Basic Flow**     | 1. The user selects an account to delete from the accounts list.<br> 2. The frontend sends a request to the backend API (DELETE /accounts/{id}).<br> 3. The backend verifies the account ID and deletes the account from the database.<br> 4. The backend responds with a success message.<br> 5. The frontend displays and removes the account from the list. |
| **Alternative Flows** | None. |
| **Preconditions**  | The user must have access to delete the account. |
| **Postconditions** | The account is removed from the system. |

<img width="568" alt="Screenshot 2024-10-10 at 17 53 48" src="https://github.com/user-attachments/assets/0965a9ed-f551-48fd-9008-c7ad46d284b8">

Update Account:

| **Use case**       | **Update Account**                                         |
|--------------------|------------------------------------------------------------|
| **Summary**        | A user can update an existing bank account by modifying the account’s name. |
| **Basic Flow**     | 1. The user selects an existing account from the list.<br> 2. The system displays the current account name to edit.<br> 3. The user modifies the account's name and/or country.<br> 4. The frontend sends the updated information to the backend API (PUT /accounts/{id}).<br> 5. The backend validates the data and updates the account in the database.<br> 6. The backend responds with the updated account details.<br> 7. The frontend displays a confirmation message and updates the accounts list. |
| **Alternative Flows** | In step 5, if the required fields (name) are missing, the backend returns a 400 Bad Request error. |
| **Preconditions**  | The user must have access to modify the account. |
| **Postconditions** | The account details are updated in the system. |

<img width="550" alt="Screenshot 2024-10-10 at 17 50 27" src="https://github.com/user-attachments/assets/bac9d9d0-ac75-4f8a-9dd7-b910e907a0b8">


### Entity relationship diagram


Relationships:

* User ↔ Account: A User can have many accounts (1-to-many relationship).
* In this project, we do not account for the User entity, further development would need to be done, nut the diagram below describes the possible use of variables and keys.
<img width="693" alt="Screenshot 2024-10-14 at 10 48 48" src="https://github.com/user-attachments/assets/374e1765-8e7c-4869-bcb6-2e11c0fa91d0">



### Data flow diagram

External Entities:
User: interacts with the API to perform actions such as creating or managing accounts.

Processes:
Account Management:
* Create Account (POST /accounts): Handles the creation of a new account with attributes such as name, currency, and country.
* Retrieve All Accounts (GET /accounts): Fetches all accounts from the database.
* Retrieve a Specific Account (GET /accounts/<id>): Retrieves a specific account using its ID.
* Update Account (PUT /accounts/<id>): Updates the details of an account.
* Delete Account (DELETE /accounts/<id>): Deletes a specific account from the system.

Data Stores:
PostgreSQL Database: Stores information related to accounts (e.g., name, balance, country, etc.).

<img width="497" alt="Screenshot 2024-10-10 at 13 56 13" src="https://github.com/user-attachments/assets/030020c4-3adc-4d98-991c-d5c40f75669c">


## Software Quality Assurance (SQA) requirements

### Test plan
1. Testing Approach

The overall strategy for testing the Bank Account Management System involves validating the functionality of both the backend and frontend components. This will ensure that key features such as account creation, updates, deletions, and retrievals are operating as expected. Additionally, the testing will focus on the security aspects, error handling, and performance of the system.

The Testing Approach includes:

* Unit Testing: This tests individual components of the backend (e.g., database models, API routes).
* Functional Testing: This ensures the backend APIs function correctly when receiving various inputs.
* Integration Testing: This tests the integration between the frontend and backend, ensuring the communication flows smoothly.
* User Acceptance Testing (UAT): This will mimic the production environment, ensuring that the features meet the business requirements as defined by the stakeholders.


2. Tools to be used:

* Pytest for backend testing.
* Postman for testing API endpoints.
* GitHub Actions (CI/CD) for continuous testing and integration.
* Azure Application Insights for monitoring performance and error logs.

3. Tests to be Performed

Backend Tests:

Unit Tests:
 Test Models:
* Validate the creation of the Account model and ensure that attributes such as name, balance, currency, country, and status are correctly set.
* Ensure that default values such as balance = 0.0 and status = Active are assigned appropriately.
 Test Routes:
* POST /accounts: Verify that an account can be successfully created.
* GET /accounts: Validate that all accounts are correctly retrieved from the database.
* PUT /accounts/<id>: Ensure that updates to the account name successful.
* DELETE /accounts/<id>: Ensure accounts are correctly deleted and that trying to retrieve a deleted account returns a 404 error.


Frontend Tests:

Functional Tests:
 Create Account:
* Ensure that the form correctly captures name, currency, and country fields.
* Verify that the new account is correctly displayed after creation.
 View Accounts:
* Ensure that all accounts are displayed properly in the frontend table.
 Update Account:
* Test that the “Edit” correctly updates account details.
 Delete Account:
* Verify that deleting an account removes it from the UI and that the user receives a success notification.
 Validation Tests:
* Test frontend error messages when missing data is provided.

Integration Tests:

Verify that the frontend and backend interact correctly:
* Frontend Simulation: Postman simulates how the frontend would interact with the backend by sending requests (like GET, POST, PUT, and DELETE).
* Backend and Database Interaction: With Postman, interacting with the database (creating or retrieving accounts), and returning the expected responses.


User Acceptance Testing (UAT):

Conduct UAT in the UAT environment.
verify the following features:
* Account creation includes the new country field.
* HomePage at root URL, navigates to Accounts.
* All operations with connections to database perform correctly.


Current coverage insights:

<img width="507" alt="Screenshot 2024-10-09 at 16 24 46" src="https://github.com/user-attachments/assets/ab6c88c6-c4c2-4d34-9de1-e35c9c610cd6">

## Branch Management 
### **GitHub Branch Protection Rules**

1. **Require Pull Request Before Merging**
* Purpose: Prevent direct commits to protected branches. 
* Reason: Ensures all changes go through review process.

2. **Require Approvals (2 reviewers)**
* Purpose: Two approvals before merging.
* Reason: Adds more reliability to reduce the risk of errors.

3. **Require Status Checks to Pass**
* Status Check: Deploy-UAT
* Purpose: Ensure all tests and pipelines pass before merging.
* Reason: Prevent merging code for Production that hasn’t passed UAT deployment.

4. **Require Signed Commits**
* Purpose: Authenticity.
* Reason: Ensure all commits come from trusted contributors.

5. **Require Deployments to Succeed**
* Environments: UAT
* Purpose: Merging unless the UAT deployment succeeds.
* Reason: Ensure code work in UAT environment before Production.
