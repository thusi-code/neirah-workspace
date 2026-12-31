02 – Functional Requirements
2.1 Authentication and Access Control
The Authentication and Access Control module shall provide secure access to Neirah Workspace and ensure that users can access only the functionalities, records and resources permitted by their assigned roles and access scopes.
Requirement ID	Requirement Name	Functional Requirement
FR-01.01	User Login	The system shall allow authorised users with active accounts to log in using valid credentials.
FR-01.02	User Logout	The system shall allow authenticated users to log out and terminate their current session.
FR-01.03	Password Reset	The system shall provide a secure password reset mechanism for users.
FR-01.04	Account Activation	The system shall allow authorised users to activate user accounts.
FR-01.05	Account Deactivation	The system shall allow authorised users to deactivate user accounts and prevent further system access.
FR-01.06	Role-Based Authorisation	The system shall restrict access to functionalities based on the permissions associated with the user's assigned roles.
FR-01.07	Scope-Based Authorisation	The system shall restrict access to records and resources according to the user's authorised access scopes.
FR-01.08	Multiple Role Support	The system shall support multiple role assignments for a user, with a defined access scope for each assignment.
FR-01.09	Protected Operations	The system shall enforce backend authorisation for every protected API request and operation.
FR-01.10	Multi-Factor Authentication	The system shall require multi-factor authentication (MFA) for privileged accounts.
FR-01.11	Session Revocation	The system shall support session revocation to prevent continued access through revoked sessions.
FR-01.12	Sensitive Information Access	The system shall restrict access to HR-only personal information and sensitive internship records to explicitly authorised users.
FR-01.13	Historical Record Preservation	The system shall retain historical business records and references associated with deactivated users.

## 2.2 User and Organisation Management

The User and Organisation Management module shall support the management of users, employment profiles, departments, teams, reporting relationships and role assignments while maintaining the department-first organisational structure of Neirah Tech Solution (Pvt) Ltd.

| Requirement ID | Requirement Name | Functional Requirement |
|---|---|---|
| FR-02.01 | User Creation | The system shall allow authorised administrators to create user accounts. |
| FR-02.02 | User Profile Management | The system shall allow authorised users to view and update user profiles within their permitted access scopes. |
| FR-02.03 | Employment Profile Management | The system shall allow authorised users to assign employment types and maintain employment profiles containing employee codes, employment types and joining dates. |
| FR-02.04 | Department Management | The system shall allow authorised users to manage departments. |
| FR-02.05 | Department Head Assignment | The system shall support the assignment of a Department Head to a department. |
| FR-02.06 | Primary Department Assignment | The system shall ensure that each user belongs to one primary department at a given point in time. |
| FR-02.07 | Team Management | The system shall allow authorised users to manage teams within departments. |
| FR-02.08 | Team Lead Assignment | The system shall support the assignment of a Team Lead to a team. |
| FR-02.09 | Team Membership Management | The system shall allow authorised users to manage team memberships. |
| FR-02.10 | Reporting Manager Assignment | The system shall support the assignment of one direct reporting manager to each user at a given point in time. |
| FR-02.11 | Reporting Relationship History | The system shall maintain effective-dated reporting relationships to preserve historical reporting information when reporting managers change. |
| FR-02.12 | User Role Assignment | The system shall allow authorised users to assign roles with defined access scopes to user accounts. |
| FR-02.13 | Independent Membership Management | The system shall maintain department membership separately from project membership to support cross-department project participation. |
| FR-02.14 | Department Member Management | The system shall allow Department Heads to view and manage authorised department members without accessing restricted HR information. |
| FR-02.15 | Duplicate Membership Prevention | The system shall prevent duplicate active department and team memberships where such duplication is not permitted. |

## 2.3 Project Management

The Project Management module shall support the creation, planning, organisation and monitoring of projects, including project ownership, member allocation, cross-department participation, milestones, delivery dates and project health.

| Requirement ID | Requirement Name | Functional Requirement |
|---|---|---|
| FR-03.01 | Project Creation | The system shall allow authorised Project Managers to create projects with a project code, name, description, business objective and scope. |
| FR-03.02 | Project Details Management | The system shall allow authorised users to view and update project details, including the project code, name, description, business objective and scope, within their permitted access scopes. |
| FR-03.03 | Project Ownership | The system shall support the assignment of a project owner to each project. |
| FR-03.04 | Project Status Management | The system shall allow authorised users to manage project statuses. |
| FR-03.05 | Project Priority Management | The system shall allow authorised users to assign and update project priorities. |
| FR-03.06 | Project Date Management | The system shall support the definition and management of project start dates and target delivery dates. |
| FR-03.07 | Project Delivery Date Revision | The system shall retain the original project due date and any approved revised due dates, including the approver and reason for each change. |
| FR-03.08 | Project Membership Management | The system shall allow authorised users to assign and manage project members, including members from multiple departments. |
| FR-03.09 | Department Participation Management | The system shall support the assignment and management of departments participating in a project. |
| FR-03.10 | Milestone Management | The system shall allow authorised users to define and manage project milestones. |
| FR-03.11 | Project Acceptance Criteria | The system shall support the definition of acceptance criteria during project planning. |
| FR-03.12 | Project Progress and Health Monitoring | The system shall allow authorised users to monitor project progress, milestone status, delivery status, overdue work, blockers and milestones at risk. |