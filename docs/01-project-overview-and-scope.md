# 01 – Project Overview and Scope

## 1.1 Project Introduction

Neirah Workspace is a proposed internal web application for Neirah Tech Solution (Pvt) Ltd., designed to centralise internal operations, project delivery, workforce management and internship development within a unified platform.

The system aims to improve operational efficiency, task accountability, team collaboration and management visibility.

### Project Profile

- **Project Name:** Neirah Workspace
- **Organisation:** Neirah Tech Solution (Pvt) Ltd.
- **System Type:** Internal Project and Workforce Management System
- **Application Type:** Responsive Web Application
- **Target Users:** Internal company members
- **Initial User Base:** 40+ users
- **Development Duration:** 8 weeks
- **Release Type:** Minimum Viable Product (MVP)
- **Architecture:** API-first Modular Monolith

## 1.2 Business Background

Neirah Tech Solution operates with more than 30 interns and approximately 10 permanent employees across multiple functional departments.

These departments include:

- Software Engineering
- UI/UX Design
- Quality Assurance (QA)
- Business Analysis
- Artificial Intelligence / Machine Learning (AI/ML)
- Digital Marketing

The organisation follows a department-first organisational structure while supporting cross-department project collaboration.

Each employee or intern belongs to a primary department and has a designated reporting manager. However, individuals may also participate in projects involving members from different departments.

**Key Business Requirement:** Department membership and project membership must be managed independently to support organisational reporting and cross-department collaboration.

## 1.3 Problem Statement

Neirah Tech Solution currently faces challenges related to fragmented task tracking, unclear ownership, delayed project delivery, inconsistent reporting and scattered project resources.

Neirah Workspace aims to address these challenges through a centralised internal management platform while improving management visibility and supporting structured internship development.

| Identified Problem / Business Need | Proposed Solution |
|---|---|
| Fragmented task tracking | Centralised task management |
| Unclear task ownership | Defined task owners and reviewers |
| Delayed project delivery | Milestones, deadlines, reminders and blocker escalation |
| Inconsistent reporting | Structured reporting workflows |
| Scattered project resources | Centralised, permission-controlled resource centre |
| Need for improved management visibility | Role-based dashboards and operational reports |
| Need for structured internship development | Mentor allocation, learning goals, progress tracking and reviews |

## 1.4 Project Objectives

The primary objective of Neirah Workspace is to improve internal operations and project delivery through a centralised, structured and accountable management platform.

### OBJ-01 – On-Time Delivery

Support timely project and task delivery through:

- Project milestones and task deadlines.
- Task dependencies.
- Automated reminders.
- Blocker escalation.
- Delivery acceptance.

### OBJ-02 – Clear Accountability

Establish clear ownership and responsibilities through:

- A designated owner for every project.
- An accountable owner for every task.
- An assigned reviewer for submitted work.

### OBJ-03 – Management Visibility

Provide management with visibility into organisational and project activities through:

- Role-specific dashboards.
- Department reports.
- Project health monitoring.
- Overdue work summaries.

### OBJ-04 – Intern Development

Support structured internship development through:

- Mentor allocation.
- Learning goals.
- Feedback and review history.
- Final internship evaluations.

### OBJ-05 – Resource Sharing

Provide a centralised file and knowledge library with controlled access at the following levels:

- Project level.
- Department level.
- Team level.
- Private access.

### OBJ-06 – Traceability

Maintain accountability and operational traceability through:

- Status history.
- Approval records.
- Audit logs.
- Retained project history.

## 1.5 Target Users

Neirah Workspace is designed exclusively for internal users of Neirah Tech Solution (Pvt) Ltd. The system supports nine user roles with defined responsibilities and access scopes.

### ROLE-01 – Founder

- Provides strategic oversight, company-wide visibility and critical approvals.
- Has company-wide access.

### ROLE-02 – Operations Manager

- Oversees operations, monitors project delivery and manages escalations.
- Has access to company-wide operational data.

### ROLE-03 – Department Head

- Manages department performance, team allocation and department reporting.
- Has access to their own department and assigned cross-department projects.

### ROLE-04 – Project Manager

- Manages project planning, task ownership, milestones and project delivery.
- Has access to assigned projects.

### ROLE-05 – Team Lead

- Coordinates daily tasks, reviews work submissions and manages blockers.
- Has access to assigned teams and projects.

### ROLE-06 – Mentor

- Provides technical guidance, monitors intern development and conducts reviews.
- Has access to assigned interns and their relevant work.

### ROLE-07 – Permanent Employee

- Executes assigned tasks and contributes to project activities.
- Has access to personal records, authorised projects and resources.

### ROLE-08 – Intern

- Executes assigned tasks, submits work and tracks learning goals.
- Has access to personal records, authorised projects and resources.

### ROLE-09 – HR/Admin

- Manages workforce records and internship administration.
- Has access to workforce records according to explicit HR permissions.

### User Access Principles

- Each user belongs to one primary department.
- Each user has one direct reporting manager at a given point in time.
- Users may participate in cross-department projects.
- Users may hold multiple roles with defined access scopes.
- Department membership and project membership must be managed independently.
- HR-only personal information must not be accessible to project managers by default.

## 1.6 Project Scope

Neirah Workspace will provide a centralised internal platform for managing project execution, workforce coordination, internship development and organisational knowledge sharing within Neirah Tech Solution (Pvt) Ltd.

The initial release will focus on the following business areas:

- **Project and Task Management:** Manage projects, milestones, task assignments, deadlines, dependencies and delivery progress.
- **Organisation and Workforce Management:** Manage users, departments, teams, reporting relationships and role assignments.
- **Review and Approval Management:** Support structured work submissions, reviews, feedback, rework and approvals.
- **Management Visibility and Reporting:** Provide role-specific dashboards, operational reports and project progress monitoring.
- **Internship Development:** Manage mentor assignments, learning goals, progress tracking and evaluations.
- **Resource and Knowledge Sharing:** Provide a centralised resource centre with controlled access.
- **Notifications and Accountability:** Support assignment notifications, deadline reminders, blocker escalation and audit records.

### Release Boundaries

- The initial release will be delivered as a Minimum Viable Product (MVP) within an eight-week development period following scope approval, team allocation and infrastructure access.
- The primary platform will be a responsive web application.
- The system will be intended exclusively for authorised internal company users.
- Development will follow an agreed design system.
- Critical components will remain under permanent technical ownership.
- The system will be delivered in working increments, followed by a pilot before company-wide rollout.
- Advanced and non-essential features will be deferred beyond the initial MVP scope.

## 1.7 In-Scope Features (MVP)

The initial eight-week MVP will include the following modules and functionalities.

### MOD-01 – Authentication and Access

- User login and logout.
- Password reset.
- User account activation and deactivation.
- Role-based authorisation.
- Scope-based authorisation.

### MOD-02 – Organisation Management

- User profile management.
- Employment type management.
- Department management.
- Team management.
- Reporting manager assignment.
- User role assignment.

### MOD-03 – Project Management

- Project creation and management.
- Project owner assignment.
- Project status and priority management.
- Project start and delivery dates.
- Project member management.
- Cross-department participation.
- Milestone management.

### MOD-04 – Task Management

- Task and subtask creation.
- Task assignment.
- Task priority and due date management.
- Task dependency management.
- Task status history.
- Task comments and attachments.

### MOD-05 – Review and Approval Workflow

- Work submission summaries.
- Supporting evidence links.
- Reviewer assignment.
- Work approval.
- Rejection and rework.
- Review feedback records.

### MOD-06 – Dashboards

- Management dashboards.
- Department Head dashboards.
- Project Manager and Team Lead dashboards.
- Individual member dashboards.

### MOD-07 – Reporting

- Weekly progress updates.
- Project status summaries.
- Overdue task lists.
- Blocked task lists.
- Basic department reports.

### MOD-08 – Internship Tracking

- Internship start and end dates.
- Mentor assignment.
- Learning goal management.
- Internship progress notes.
- Periodic internship reviews.
- Final internship evaluation records.

### MOD-09 – Resource Centre

- File uploading.
- Resource categorisation.
- Resource searching.
- Resource tagging.
- File sharing.
- Controlled resource access.

### MOD-10 – Notifications

- In-app notifications.
- Email notifications.
- Task assignment alerts.
- Review notifications.
- Due date reminders.
- Escalation notifications.

### MOD-11 – Audit and Administration

- Audit logs for key system actions.
- Configurable system settings.
- Basic administrative tools.

## 1.8 Out-of-Scope Features

The following features are excluded from the initial eight-week MVP and may be considered for future releases.

### OOS-01 – Native Mobile Applications

- Native Android applications.
- Native iOS applications.

### OOS-02 – Advanced Workforce Management

- Full attendance management.
- Timesheet management.
- Payroll management.
- Leave management.

### OOS-03 – Artificial Intelligence

- AI-based performance scoring.
- Predictive project risk models.

### OOS-04 – Advanced Project Planning

- Advanced resource planning.
- Financial project costing.

### OOS-05 – Real-Time Communication

- Full real-time chat.
- Microsoft Teams replacement.

### OOS-06 – Advanced Workflow Automation

- Complex workflow designer.
- Custom automation builder.

### OOS-07 – Advanced GitHub Analytics

- Advanced GitHub analytics beyond basic repository, pull request and commit linking.

### OOS-08 – External and Multi-Company Access

- Multi-company SaaS tenancy.
- Customer-facing external portals.

These features are deferred to protect the MVP scope and support delivery within the agreed development timeframe.

## 1.9 Assumptions and Dependencies

The development and delivery of Neirah Workspace depend on the following assumptions and dependencies.

### Assumptions

- A Product Owner from Neirah management will be available to make decisions and approve requirements within one business day, where possible.
- Department Heads and Team Leads will be nominated before the end of Week 1.
- A permanent Technical Lead will be accountable for architecture, code quality, security and production release.

### Dependencies

- Access to a GitHub organisation, deployment environment and required credentials.
- Availability of initial employee, intern, department and active project data in an agreed import template.
- Approval of the project scope.
- Allocation of the development team.
- Access to the required infrastructure.

The eight-week development period will begin after scope approval, team allocation and access to the required infrastructure.

## 1.10 Project Constraints

The development and delivery of Neirah Workspace must comply with the following project constraints.

### CON-01 – Time Constraint

- The initial MVP must be delivered within eight weeks from the approved project start date.

### CON-02 – Scope Constraint

- Development must remain within the approved MVP scope.
- Advanced analytics, non-essential integrations and cosmetic enhancements must be deferred when they threaten the delivery timeframe.
- Scope changes must be approved by the Product Owner.
- Permissions, data integrity, task approval and project closure controls must not be compromised to meet the delivery deadline.

### CON-03 – Platform Constraint

- The primary platform must be a responsive web application.
- Native iOS and Android applications are outside the committed MVP scope.

### CON-04 – Architectural Constraint

- The initial release must follow a modular monolith architecture with an API-first backend.
- Business domains must remain within a single backend codebase and a single primary relational database.
- Microservices must not be introduced during the MVP unless required by a demonstrated technical constraint.

### CON-05 – Design Constraint

- Development must follow an agreed design system.

### CON-06 – Technical Ownership Constraint

- Permanent engineers must retain ownership of production-critical design and approvals.
- Every module must have one named technical owner and one business stakeholder.
- Every pull request must be reviewed by an authorised engineer.
- Database migrations must be reviewed and tested before merging.
- Production access must be limited to designated maintainers.
- Interns must not be the sole maintainers of authentication, authorisation, data migrations, backup or production deployment.

### CON-07 – Security and Privacy Constraint

- System access must follow role-based and scope-based authorisation.
- HR and sensitive internship information must be restricted to explicitly authorised users.
- Development, staging and production environments must remain separate.
- Real employee data must not be used in development without approval and appropriate safeguards.
- Deployment and data flows must be reviewed against GDPR and applicable local requirements.

### CON-08 – Delivery and Governance Constraint

- The project must be delivered in working increments.
- Each weekly iteration must conclude with a demonstrable build, review and acceptance checkpoint.
- Scope, deadline and acceptance criteria changes must be recorded with the approver and reason.
- The Product Owner must accept or reject weekly milestones based on demonstrable criteria.
- A pilot must be conducted before the company-wide rollout.

## 1.11 Success Criteria

The success of Neirah Workspace will be evaluated against the following criteria.

### SC-01 – Project Ownership and Planning

- All active projects in the pilot must have an assigned project owner, delivery date and defined milestones.

### SC-02 – Task Accountability

- All active tasks must have an accountable owner, priority, due date and acceptance criteria.

### SC-03 – Work Submission and Approval

- Task submissions and approvals must be recorded in the system rather than only in chat messages.

### SC-04 – Management Visibility

- Managers must be able to view overdue tasks, blocked tasks and pending reviews without manually collecting updates.

### SC-05 – Resource Accessibility

- Pilot users must be able to locate approved project resources through the central resource centre.

### SC-06 – Controlled Project Closure

- A project can only be closed after mandatory deliverables and approvals are complete.

## 1.12 Requirements Clarification

The following items have been identified for further clarification during requirements analysis. They represent open implementation decisions rather than additional approved requirements.

### CL-01 – HR and Admin Roles

- Confirm whether HR/Admin will remain a combined role or be implemented as separate roles.
- Confirm the detailed permissions associated with workforce and internship administration.

### CL-02 – User Account Management

- Confirm which roles are authorised to create, activate and deactivate user accounts.
- Confirm the initial account activation and credential delivery process.

### CL-03 – Multiple Role Management

- Confirm how dashboards and navigation will behave for users with multiple roles.
- Confirm how permissions will be evaluated when multiple role assignments apply.

### CL-04 – Reviewer Assignment

- Confirm which roles are eligible to review task submissions.
- Confirm who can assign or change reviewers.
- Confirm whether task owners are permitted to approve their own submissions.

### CL-05 – Performance Evaluation

- Confirm the extent of performance evaluation functionality included in the MVP.
- Confirm who can configure evaluation weights, conduct evaluations and access evaluation results.

### CL-06 – Resource Management

- Confirm supported file types and maximum upload sizes.
- Confirm file retention and storage policies.

### CL-07 – Notifications and Escalation

- Confirm reminder schedules and escalation intervals.
- Confirm notification recipients and email delivery rules.

### CL-08 – Infrastructure and External Services

- Confirm the hosting provider and deployment region.
- Confirm the transactional email service provider.
- Confirm the S3-compatible object storage provider.

### CL-09 – Data Privacy and Retention

- Confirm data retention periods.
- Confirm personal data deletion and export procedures.
- Confirm applicable cross-border data transfer safeguards.

### CL-10 – Backup and Recovery

- Confirm database and file backup retention periods.
- Confirm the Recovery Point Objective (RPO) and Recovery Time Objective (RTO) before launch.

All unresolved clarification items must remain pending until confirmed by the Product Owner, management or Technical Lead, as appropriate.

Confirmed decisions must be documented and incorporated into the relevant requirements before implementation.

**Reference:** Neirah Workspace – Technical Architecture & Implementation Report

**Document Status:** Draft – Pending Review and Approval.