# Enterprise Month-End Accrual Management & Journal Entry Automation Platform

## Overview

Designed and implemented a centralized accrual management platform to standardize month-end accrual intake, validation, approvals, and journal entry preparation across a global multi-entity organization.

The solution replaced manual email- and spreadsheet-based processes with a governed workflow that improved visibility, auditability, data quality, and close efficiency while supporting NetSuite journal entry generation.

---

## Role

Consultant – Accounting & Finance Systems

## Industry

Hospitality | Corporate Finance | Accounting Operations

## Technology Stack

* Power Apps
* Power Automate
* SharePoint
* NetSuite

---

## Business Challenge

Month-end accrual requests were submitted through emails, spreadsheets, and supporting documents across multiple departments and cost centers.

This created several operational and control challenges:

* High volume of accrual submissions during month-end close
* Incomplete requests and missing accounting dimensions
* Manual consolidation of accrual information
* Lack of standardized approval workflows
* Limited audit visibility
* Security and permissions constraints
* Manual preparation of NetSuite journal entries

The process supported multiple entities, departments, and stakeholders and regularly involved 80–100 accrual line submissions per close cycle, with peak periods exceeding 150–200 accrual lines.

---

## Solution

Designed and implemented a centralized Accrual Platform that provided:

* Standardized accrual submission workflows
* Automated validation and coding checks
* Approval and review workflows
* Document management and audit tracking
* NetSuite-ready journal entry export generation
* Governance and security controls

---

## Solution Architecture

Department Requestor

↓

Power Apps Accrual Submission Portal

↓

Power Automate Workflow Engine

↓

SharePoint Header & Line Item Repository

↓

AP Review & Approval Queue

↓

Validation & Coding Controls

↓

NetSuite Journal Entry Export

↓

Audit Trail & Submission Tracking

---

## Key Features

### Accrual Submission Portal

Built a Power Apps solution allowing business users to submit accrual requests through a standardized interface.

Features included:

* Multi-line accrual support
* Required field validation
* Coding dimension capture
* Supporting documentation management

### Workflow Automation

Developed Power Automate workflows to:

* Process submissions
* Route approvals
* Update statuses
* Manage review workflows
* Generate export-ready outputs

### NetSuite Journal Entry Automation

Designed export structures that transformed approved accrual requests into NetSuite-ready journal entry files.

Capabilities included:

* Dimension mapping
* Validation checks
* Export batch tracking
* Duplicate export prevention

### Financial Controls & Governance

Implemented controls including:

* Submission completeness validation
* Missing coding detection
* Accounting dimension validation
* Approval status controls
* Duplicate export prevention
* Audit-ready record retention

### Security Architecture

Partnered with IT to redesign platform security and permissions.

Implemented:

* Service-account workflow execution
* Role-based security architecture
* Controlled SharePoint access
* Secure document management
* Segregation-of-duties support

### Testing & Deployment

Led platform testing and deployment activities including:

* UAT planning
* Workflow validation
* NetSuite export testing
* Defect remediation
* Go-live support
* User training and documentation

---

## Data Architecture

### Accrual Header

* Submission ID
* Department
* Accrual Month
* Requestor
* Status
* Header Memo

### Accrual Line

* Submission ID
* Expense Account
* Vendor
* Amount
* Stakeholder
* Line Memo

### AP Review

* Approval Status
* Export Status
* Export Batch ID
* Journal Entry Tracking

---

## Business Impact

* Standardized accrual management across a global multi-entity environment
* Streamlined processing of 80–100 accrual lines during a typical close cycle and 150–200+ lines during peak close periods
* Reduced incomplete submissions through automated validation controls
* Reduced journal entry preparation effort through NetSuite-ready exports
* Eliminated manual consolidation of accrual requests from multiple departments
* Improved visibility into submission status, approvals, and exceptions
* Strengthened audit readiness through centralized documentation and workflow tracking
* Improved governance through structured controls, security, and approval workflows

---

## Skills Demonstrated

* Finance Systems
* Solution Architecture
* Process Automation
* Workflow Design
* Power Apps
* Power Automate
* SharePoint
* NetSuite
* Financial Controls
* Data Governance
* Audit Readiness
* Role-Based Security
* Access Controls
* Requirements Gathering
* UAT & Testing
* Documentation & Training
* Change Management
* Cross-Functional Collaboration
* System Implementation

---

## Repository Contents

This repository contains:

* Solution architecture documentation
* Business requirements
* Process maps
* Data model examples
* Workflow diagrams
* Governance controls
* Sample exports
* Sanitized screenshots

All examples and screenshots have been anonymized for portfolio purposes.

---

## Confidentiality Notice

This repository contains a portfolio representation of the project using sanitized and anonymized information. No proprietary company data, employee information, vendor information, accounting records, NetSuite data, or internal documentation are included.
