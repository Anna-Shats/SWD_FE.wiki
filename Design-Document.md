
## Introduction

### Product Description
The IE Bank Corp’s bank account management system is undergoing an upgrade to introduce new features that enhance user experience and improve data management. 

### Why the Software is Being Developed
The primary goal of this upgrade is to improve the bank’s account management system by introducing the “country” field as part of the account creation and management process. This will allow for better categorization and reporting, enhancing data accuracy and organization. Additionally, the new homepage will serve as a central entry point for users, improving navigation and accessibility within the application.

### Key Features and Capabilities

* New “Country” Field: The system will now collect and store country information for every bank account. This feature will be integrated into both account creation and update workflows.
* Homepage: A new homepage will be created for users, accessible via the root URL. This page will provide key navigation options, making it easier for users to access different features of the system.

### Objectives

*  Enhanced Data Integrity: The addition of the country field will improve the system’s ability to manage accounts by geographical location, allowing for more accurate data segmentation and reporting.
*  Improved User Interaction: The homepage will offer a user-friendly interface that simplifies navigation, reducing friction for users when accessing various features of the application.
* User Acceptance Testing (UAT): To ensure the new features meet business needs and function as intended, the system will be deployed to a UAT environment. This will mimic the production environment, allowing for thorough testing and validation before final release.


This software upgrade is built as a web-based application, using a RESTful API architecture for the backend to ensure scalability, easy integration, and flexible management of account data. Given the nature of this system, a web application is ideal, as it provides accessibility across devices and platforms, making it easier for both end users and administrative personnel to interact with the system remotely.
Certain sections, such as hardware requirements, may not be applicable in this case since the focus is entirely on software enhancements and improvements.

## Assumptions and Constrains

### Assumptions

1.	Availability of Hardware/Software Platform: It is assumed that the necessary hardware infrastructure (servers, network equipment, etc.) and software platforms (web server, database management systems, and development tools) will be available and operational throughout the project. This includes support for both the User Acceptance Testing (UAT) and production environments.
2.	Developments in Technology: It is assumed that there will be no significant technological disruptions or incompatibilities in the platforms being used (e.g., programming languages, frameworks like Node.js, or cloud services like Azure) during the project’s timeline. The upgrade assumes stable and continued support for current technologies.
3.	Availability of Personnel: The success of the project assumes that key personnel, including developers, testers, business analysts, and system administrators, will be available as per the project schedule. This also assumes that these personnel have the required skills and experience to handle the design, implementation, testing, and deployment processes.
4.	Availability of Specific Equipment: It is assumed that the development and testing teams will have access to any specific hardware required for testing, such as development machines and servers configured for UAT and production environments. Additionally, it’s assumed that adequate testing devices (e.g., for cross-browser compatibility) will be available for validation.
5.	Data Migration/Integration: The project assumes that any necessary data migration (for adding the new “country” field) or integration with existing systems will be smooth and that no unforeseen issues will arise in the handling of historical data.
6.	External Dependencies: Assumes that any third-party services or APIs (e.g., for geolocation services or validation for the “country” field) will remain operational and stable without significant changes that could impact the functionality.
7.	User Participation in UAT: It is assumed that end users or business analysts will be available and actively involved during the UAT phase to thoroughly test the new functionality and provide timely feedback.
8.	Regulatory Compliance: Assumes that there are no sudden changes in regulatory requirements that could affect the system’s compliance, especially in terms of collecting and storing country-specific data for user accounts.


### Constraints

Constraints are conditions outside the control of the project that limit the design alternatives. Describe any high level items that limit the developer's options for designing the software such as:

1.	Standards (Hardware/Software) Imposed on the Solution:
The solution must adhere to industry standards such as RESTful API design, use of HTTPS for secure communication, and must comply with internal IE Bank standards for software architecture and database management. Additionally, it is required that the system integrates seamlessly with existing infrastructure, including Azure cloud services.
2.	Schedule:
The project timeline is strictly defined, with a hard deadline for deployment. The key constraint is that all development, testing, and deployment to the UAT environment must be completed within a six-week window. This will impact the time available for testing and iterations.
3.	Budget:
The project has a limited budget, restricting the ability to hire additional developers or allocate more resources. Any third-party tools or additional infrastructure requirements must be justified and kept within this budget.
4.	Preferred Software Programming Language(s):
The backend is required to be developed using Node.js, with Express.js as the web framework, and the frontend may use either React or Vue.js based on existing development standards. Deviation from these technologies is not allowed to maintain consistency with the existing codebase.
5.	Required Development Tools:
The project must use tools that align with IE Bank’s current development workflow, including: 
* Version control via GitHub with the GitHub flow model.
* Continuous Integration/Continuous Deployment (CI/CD) pipelines via Azure DevOps.
* Monitoring tools like Azure Application Insights.
These constraints ensure that the development integrates smoothly with the organisation’s current processes and toolchains.
6.	Handling of Security Requirements:
The system must comply with all security requirements, including handling sensitive user information (such as account data) in compliance with GDPR and other relevant regulations. All data must be encrypted both in transit (via HTTPS) and at rest. Additionally, user authentication and authorization must be strictly enforced through industry-standard protocols, such as OAuth.
7.	Potential Risks:
* Time Overruns: Delays in development or testing may risk missing the UAT or production deadlines.
* Integration Failures: Issues integrating the new “country” field into the existing data model could lead to inconsistencies or database errors.
* User Resistance: Stakeholders or end-users may reject the new features during UAT, requiring revisions and impacting the timeline.
8.	Policy and Regulation:
The system must comply with internal policies, including data protection and user privacy laws. Additionally, the introduction of the “country” field means ensuring that any geolocation data complies with region-specific regulations, especially for international customers. Policies may also limit what data can be stored or how it must be handled.

## General System Description

### System Context

Frontend 

* Function: The frontend serves as the interface between the user and the system. Users interact with the system through a web-based interface where they can perform actions like creating, updating, and deleting bank accounts.
* Interface: The frontend communicates with the backend API using HTTP requests (GET, POST, PUT, DELETE).
* Technology: Built using a JavaScript framework with Vue.js.

Backend 

* Function: It processes requests from the frontend, communicates with the database, returns responses and handles operations like creating, retrieving, updating, and deleting accounts.
* Interface: The backend exposes RESTful API endpoints for the frontend to interact with, and it communicates with the database using SQLAlchemy.
* Technology: The backend is built using Flask (Python), and communicates with the database using SQLAlchemy.

Database (PostgreSQL)

* Function: The database stores all the data of the system, including account details (name, balance, currency, status, country). It is responsible for managing and retrieving this data.
* Interface: The backend communicates with the database using SQL queries (SQLAlchemy), executing operations like inserting, updating, and deleting records.
* Technology: PostgreSQL, a relational database management system.

### Infrastructure Architecture Design

The infrastructure for this project will be hosted on Microsoft Azure. The architecture can vary across different environments (development, UAT, production), but the general setup remains the same.

Infrastructure Components:

	1.	Azure App Service (Frontend):
	•	Hosts the frontend of the application (likely a Vue.js-based single-page application). This is where users will access the system via their browsers.
	•	Scalable and can be configured to auto-scale based on traffic.
	2.	Azure App Service (Backend):
	•	Hosts the Flask-based backend API. This handles all the incoming API requests from the frontend and performs CRUD operations on the database.
	•	Integrated with Azure Application Insights for monitoring performance and debugging errors.
	3.	Azure Database for PostgreSQL:
	•	Serves as the database backend for the application. This stores all user accounts and related data. The database can scale vertically for higher performance and can be geo-redundant for higher availability.
	4.	Azure Application Insights:
	•	Used for monitoring the backend services (API). Provides telemetry, logging, and performance metrics to track how the application is performing.

Infrastructure Architecture Diagram:

<img width="787" alt="Screenshot 2024-10-14 at 09 20 30" src="https://github.com/user-attachments/assets/be8a520f-1428-47fb-9a26-6ad8e94f69e9">


### Environments Design

1. Local Development Environment

Purpose: Used for developing and testing features locally (specifically new country attribute) before deploying to the cloud. Running the frontend (Vue.js) and backend (Flask) locally.
Components:
* Local PostgreSQL database. (local.db)
* Flask running locally in development mode (FLASK_DEBUG=1, "ENV": "local",).
* Vue.js development server.
* Local environment configuration. (NODE_ENV= local)

2. Cloud Development Environment 

Purpose: A shared environment for development and testing in the cloud.
Components:
* Azure App Service (Frontend & Backend).
* Azure Database for PostgreSQL.
* Application Insights for monitoring and debugging.

3. User Acceptance Test Environment

Purpose: Similar to production environment, but isolated for testing purposes, verifying that the system works as expected before releasing to production.
Components:
* Azure App Service (Frontend & Backend).
* Azure Database for PostgreSQL (Separate from prod).
* Application Insights for monitoring and testing.
* Configured with stricter policies (e.g., no debug mode) ?????


### Release Strategy

The release strategy includes promoting code and infrastructure across environments from development to UAT and finally to production.

Deployment Process:

	1.	Local Development:
	•	Developers work on features and test locally.
	•	Once ready, code is pushed to a version control system (e.g., GitHub).
	2.	CI/CD Pipeline:
	•	Use Azure DevOps or GitHub Actions to automatically deploy code changes to the development environment after successful unit and integration tests.
	3.	User Acceptance Testing (UAT):
	•	Once the development environment is stable, changes are promoted to the UAT environment.
	•	UAT testers validate that all features work as expected.
	4.	Production Release:
	•	Once UAT is approved, the final code is promoted to the production environment.
	•	Infrastructure as code (using Bicep) ensures consistent and automated provisioning of resources across environments.

Infrastructure Deployment:

	•	Bicep Files: Used to define and deploy the infrastructure (App Service, PostgreSQL) for each environment.
	•	Environment-Specific Parameters: Configuration such as database credentials, API environment (ENV=prod or ENV=dev), and other environment-specific variables are provided through parameter files (dev.parameters.json, uat.parameters.json, prod.parameters.json).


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

| Security Requirement ID | Description                                                                 | Engineering Control Applied              | Environment |
|-------------------------|-----------------------------------------------------------------------------|------------------------------------------|-------------|
| **SEC-01**               | All sensitive data (e.g., passwords, database credentials) must be encrypted in transit and at rest. | TLS 1.2/1.3 encryption for in-transit data; data encryption at rest via Azure-managed keys. | Development, UAT, Production |
| **SEC-02**               | The application should implement role-based access control (RBAC) to manage different user privileges. | Use Azure Active Directory (AAD) for authentication and RBAC. | Development, UAT, Production |
| **SEC-03**               | Logs should be stored securely and include access logs for tracking failed/successful login attempts. | Use Azure Monitor and Application Insights for logging and monitoring. | Development, UAT, Production |
| **SEC-04**               | Database connections should be secured, and only the backend server should have access to the database. | Restrict database access using IP whitelisting or Azure Private Link. | UAT, Production |
| **SEC-05**               | Sensitive environment variables should not be hardcoded and should be managed securely. | Use Azure Key Vault for secret management (API keys, database passwords). | Development, UAT, Production |

#### 2. **Availability and Reliability**

| Requirement ID | Description                                                                                               | Control Applied                            | Environment |
|----------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------|-------------|
| **AR-01**      | The system must maintain 99.9% availability during business hours (9 am - 6 pm).                            | Use Azure App Service with SLA of 99.95%. | Production |
| **AR-02**      | The system should support automatic failover to a backup server in case of a failure in the primary system.  | Enable Azure App Service high-availability and Azure Database for PostgreSQL replication. | Production |
| **AR-03**      | Schedule maintenance windows for updates outside business hours (e.g., midnight to 6 am).                   | Define maintenance windows in Azure settings. | Production |
| **AR-04**      | Ensure the database has an SLA of 99.95% uptime with geo-replication.                                       | Use Azure Database for PostgreSQL with geo-redundancy enabled. | UAT, Production |
| **AR-05**      | The system should handle at least 500 concurrent users with minimal downtime.                               | Use Azure App Service scaling and load balancing. | UAT, Production |

#### 3. **Recoverability**

| Requirement ID | Description                                                                                           | Control Applied                                   | Environment |
|----------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------|-------------|
| **RC-01**      | The system should support automatic database backups with at least 7-day retention.                     | Use Azure PostgreSQL automatic backups with 7-day retention. | UAT, Production |
| **RC-02**      | The system should be able to restore the latest database backup within 15 minutes of a disaster.        | Enable point-in-time restore for Azure Database for PostgreSQL. | UAT, Production |
| **RC-03**      | Application recovery should occur within 10 minutes of failure.                                         | Use Azure App Service with automatic restart and failover configuration. | UAT, Production |
| **RC-04**      | Ensure the system can be fully recovered after a disaster with minimal data loss.                       | Regularly test disaster recovery processes.       | UAT, Production |
| **RC-05**      | All logs should be retained for at least 30 days to facilitate recovery efforts in case of failure.     | Use Azure Monitor and Log Analytics for logging.  | UAT, Production |

#### 4. **Business Continuity**

| Requirement ID | Description                                                                                                 | Control Applied                                | Environment |
|----------------|-------------------------------------------------------------------------------------------------------------|------------------------------------------------|-------------|
| **BC-01**      | The system must support business continuity by switching to a failover environment within 10 minutes.        | Use Azure Availability Zones and backup servers. | Production |
| **BC-02**      | Regular business continuity drills should be conducted to ensure failover processes work correctly.           | Conduct quarterly disaster recovery drills.    | UAT, Production |
| **BC-03**      | The system must ensure zero data loss for critical transactions in case of system failure.                    | Implement database transaction logs and replication. | UAT, Production |
| **BC-04**      | The application should support seamless switching between environments in case of emergencies.                | Utilize Azure Traffic Manager for routing between environments. | UAT, Production |
| **BC-05**      | Ensure critical business processes continue without disruption for up to 72 hours during a disaster.          | Design for failover and redundancy at every level. | Production |

#### 5. **Cost Management**

| Requirement ID | Description                                                                                      | Control Applied                                       | Environment |
|----------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------|-------------|
| **CM-01**      | Optimize database size to avoid over-provisioning.                                                | Use Azure PostgreSQL with right-sizing based on traffic | UAT, Production |
| **CM-02**      | Use auto-scaling to ensure the system only consumes resources when needed.                         | Enable Azure App Service auto-scaling policies.        | UAT, Production |
| **CM-03**      | Track and review cloud expenses monthly to ensure costs are under control.                         | Use Azure Cost Management and Azure Advisor.           | All Environments |
| **CM-04**      | Implement budgets and alerts for monthly cloud expenses.                                           | Use Azure budgets and cost alerts to monitor usage.    | UAT, Production |
| **CM-05**      | Use free-tier resources where applicable for the development environment to reduce costs.          | Leverage Azure free-tier for development environments. | Development |

#### 6. **System Maintenance and Support**

| Requirement ID | Description                                                                                       | Control Applied                                          | Environment |
|----------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------|-------------|
| **MS-01**      | Application logs must be continuously monitored for errors and anomalies.                          | Use Azure Monitor and Application Insights for logging and monitoring. | UAT, Production |
| **MS-02**      | The system must have alerts configured for downtime or critical failures.                          | Set up Azure Alerts for downtime, database failures, etc. | UAT, Production |
| **MS-03**      | The system must be patched for security vulnerabilities within 24 hours of a patch being released. | Enable automatic updates in Azure App Service.            | UAT, Production |
| **MS-04**      | Application performance should be regularly analyzed, with adjustments made as necessary.          | Use Azure Application Insights for performance monitoring and recommendations. | UAT, Production |
| **MS-05**      | Maintenance windows should be scheduled outside business hours to minimize impact on users.        | Define maintenance windows for non-peak times.            | Production |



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
User: The external entity (e.g., an admin or a customer) that interacts with the API to perform actions such as creating or managing accounts.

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

Backend Tests (Flask API):

Unit Tests:
 Test Models:
* Validate the creation of the Account model and ensure that attributes such as name, balance, currency, country, and status are correctly set.
* Ensure that default values such as balance = 0.0 and status = Active are assigned appropriately.
 Test Routes:
* POST /accounts: Verify that an account can be successfully created with valid data (including the new country field).
* GET /accounts: Validate that all accounts are correctly retrieved from the database.
* PUT /accounts/<id>: Ensure that updates to the account name, currency, and other fields are successful.
* DELETE /accounts/<id>: Ensure accounts are correctly deleted and that trying to retrieve a deleted account returns a 404 error.

Error Handling Tests:
* To be implemented in the future : missing fields, invalid data types, invalid HTTP methods.

Frontend Tests (Vue.js):

Functional Tests:
 Create Account:
* Ensure that the form correctly captures name, currency, and country fields.
* Verify that the new account is correctly displayed after creation.
 View Accounts:
* Ensure that all accounts are displayed properly in the frontend table.
 Update Account:
* Test that the “Edit Account” modal correctly updates account details.
 Delete Account:
* Verify that deleting an account removes it from the UI and that the user receives a success notification.
 Validation Tests:
* Ensure that required fields in forms (e.g., name, currency, country) are validated before submission.
* Test frontend error messages when invalid or missing data is provided.

Integration Tests:

Verify that the frontend and backend interact correctly:
* Frontend Simulation: Postman simulates how the frontend would interact with the backend by sending requests (like GET, POST, PUT, and DELETE) to your Flask API endpoints.
* Backend and Database Interaction: With Postman, you can verify if the backend is correctly processing these requests, interacting with the database (e.g., creating or retrieving accounts), and returning the expected responses.


User Acceptance Testing (UAT):

Conduct UAT in the UAT environment (set up similarly to production).
verify the following features:
* Account creation includes the new country field.
* All CRUD operations work as expected.
* Error handling and security meet the business requirements.

Current coverage insights:

<img width="507" alt="Screenshot 2024-10-09 at 16 24 46" src="https://github.com/user-attachments/assets/ab6c88c6-c4c2-4d34-9de1-e35c9c610cd6">

