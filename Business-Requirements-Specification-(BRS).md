# Business Requirements Specification (BRS)
Revision #33TSI23

Written by Sheryll Jacquet and Jordan Kooyman

CEN 3073 - Requirements Engineering and Analysis (CRN 10416)

March 3rd, 2023


# Table of Contents
1. Introduction …………………………………………………………………………………………………………………………………………………………3

	1.1. Business Purpose …………………………………………………………………………………………………………………………………………..3

	1.2. Business Scope ……………………………………………………………………………………………………………………………………………...3

	1.3. Business Overview …………………………………………………………………………………………………………………………………………3

	1.4. Major stakeholders ………………………………………………………………………………………………………………………………………..4

2. References ……………………………………………………………………………………………………………………………………………………………4

	2.1. Guidance References ……………………………………………………………………………………………………………………………………..4

3. Business management requirements ……………………………………………………………………………………………………………………4

	3.1. Business Environment …………………………………………………………………………………………………………………………………….4

	3.2. Mission, Goals, and Objectives ……………………………………………………………………………………………………………………….4

	3.3. Business Model ……………………………………………………………………………………………………………………………………………….4

	3.4. Information Environment ………………………………………………………………………………………………………………………………..4

4. Business Operational Requirements ………………………………………………………………………………………………………………………5

	4.1 Business Processes …………………………………………………………………………………………………………………………………………..5

	4.2 Business Operational Policies And Rules ………………………………………………………………………………………………………….5

	4.3 Business Operational Constraints ……………………………………………………………………………………………………………………..5

	4.4 Business Operational Modes …………………………………………………………………………………………………………………………….5

	4.5 Business Structure …………………………………………………………………………………………………………………………………………….6

5. Preliminary Operational Concept Of Proposed System ………………………………………………………………………………………….6

	5.1. Preliminary Operational Concept ……………………………………………………………………………………………………………………..6
	
		5.1.1. Operational Policies And Constraints …………………………………………………………………………………………………………………………………………………………6

		5.1.2. Description of the Proposed System ………………………………………………………………………………………………………………………………………………………………6

		5.1.3. Modes of System Operation ………………………………………………………………………………………………………………………………………………………………………………………6

		5.1.4. User Classes and Other Involved Personnel ……………………………………………………………………………………………………………………………………………6
		
		5.1.5. Support Environment ………………………………………………………………………………………………………………………………………………………………………………………………………6

	5.2. Preliminary Operational Scenarios …………………………………………………………………………………………………………………..6

		5.2.1. Entering Information During Assessment ……………………………………………………………………………………………………………………………………………………6

		5.2.2. Entering Information After Assessment ………………………………………………………………………………………………………………………………………………………7

		5.2.3. Editing a New or Existing Report ……………………………………………………………………………………………………………………………………………………………………7

		5.2.4. Creating a New Template from a Blank Document …………………………………………………………………………………………………………………………………7

		5.2.5. Creating a New Template from an Existing Template ………………………………………………………………………………………………………………………7

		5.2.6. Editing an Existing Template ………………………………………………………………………………………………………………………………………………………………………………7

		5.2.7. Deleting an Existing Template ……………………………………………………………………………………………………………………………………………………………………………7

		5.2.8. Exporting Report for Customer ……………………………………………………………………………………………………………………………………………………………………………7

		5.2.9. Exporting an Exisiting Template ………………………………………………………………………………………………………………………………………………………………………7

		5.2.10. Importing an Existing Template ………………………………………………………………………………………………………………………………………………………………………7

		5.2.11. Exporting a Report to move between Computers …………………………………………………………………………………………………………………………………7

		5.2.12. Importing an Existing Report ……………………………………………………………………………………………………………………………………………………………………………7

		5.2.13. Automatic Caching of Changes ……………………………………………………………………………………………………………………………………………………………………………8

6. Other Preliminary Life-Cycle Concept ……………………………………………………………………………………………………………………..8

	6.1. Preliminary Development Concept …………………………………………………………………………………………………………………..8

	6.2. Preliminary Acquisition Concept ……………………………………………………………………………………………………………………...8

	6.3. Preliminary Deployment Concept …………………………………………………………………………………………………………………….8

	6.4. Preliminary Support Concept ……………………………………………………………………………………………………………………………8

	6.5. Preliminary Retirement Concept ……………………………………………………………………………………………………………………….8

7. Project Constraints …………………………………………………………………………………………………………………………………………………..8

8. Appendix ………………………………………………………………………………………………………………………………………………………………….9

	8.1. Acronyms and Abbreviations …………………………………………………………………………………………………………………………….9
	
	8.2. Definitions ………………………………………………………………………………………………………………………………………………………….9
	
	8.3. List of Figures ……………………………………………………………………………………………………………………………………………………..9


# 1. Introduction

## 1.1. Business Purpose
The purpose of Trade Secretes Inspections, LLC (TSI) in pursuing mold assessments is to add an additional layer of service to TSI’s service-based platform. The proposed system will aid in writing the new style of mold assessment report.

## 1.2. Business Scope
The business domain of TSI is residential home inspections as a service. Services include:
*	Structural Integrity of the building(s) and structures
*	Environmental
*	Mold assessments

Additionally, TSI works to provide standardized reports to customers for insurance companies, buying and selling, and mold remediation.

The proposed system will focus exclusively on mold remediation reports, specifically the layout and creation of them, up through to the point of the finished report.

## 1.3. Business Overview
TSI has two major divisions:
*	Trade Secrets Inspections (home inspections)
*	Florida Mold Assessment (mold inspections)
Both divisions are owned and operated by Rick Kooyman. The reports written by TSI are delivered to a private customer, typically for their knowledge, a potential buyer's knowledge, insurance purposes, or for the basis of other construction or renovation work to be done.

## 1.4. Major Stakeholders 
* Rick Kooyman – Business Owner and Operator, Licensed Inspector
* Hollie Kooyman – Website management, digital marketing, and financial management
* Hired software development team


# 2. References

## 2.1. Guidance References
* Company webpage - https://collierhomeinspector.com/
* 29148-2018 - IEEE, 2018
* SWEBOKv3 - IEEE, 2014


# 3. Business Management Requirements

## 3.1. Business Environment
TSI is targeting current and prospective home buyers in the Southwest Florida region.
Factors regarding the business environment that may affect the software requirements include:
*	Current and upcoming weather
*	Insurance laws and regulations
*	Current home-buying market
*	Technology integration during and after inspections
     *	Well-formatted digital reports
     * 	Integration with analog and digital testing equipment
     *	Timely writing and delivery of reports

## 3.2. Mission, Goals, And Objectives
TSI needs the proposed system to enhance the mold report writing process by compiling pictures and notes into a templated document that allows for easy content reordering and incorporating external lab test results to speed up the delivery of reports while maintaining or increasing the report formatting and content quality.
When under extremely busy conditions, customers will be scheduled farther into the future, however, TSI would like to avoid such actions as well as accelerate the report writing process is targeted. 
Additionally, TSI has several methods for conducting any type of offered inspection, depending on conditions and available tools, and the desired system should be flexible enough to support all of it in the domain of mold assessments.

## 3.3. Business Model
The business mission should be achieved through the creation of software that can integrate the import process of pictures, text, and PDF documents into a text-editing application in a predefined format that allows for the reordering of existing content elements.

## 3.4. Information Environment
The proposed system will need to keep basic customer data and photos stored securely on a computer and should not interact with any online systems directly at this time.

<!--The project portfolio for this proposed project includes only this project. Long-term plans include future integration into existing home inspection report software (HomeGauge). Data should be stored independently for each customer and each report, sorted by month and year in a tree file structure on duplicated internal and external PC hard drives.-->


# 4. Business Operational Requirements

## 4.1. Business Processes
4.1.1.	Lead Generation and Qualification

     4.1.1.1.	Social Media Outreach

     4.1.1.2.	Educational Resources

4.1.2.	Service Performed 

     4.1.2.1.	Inspection/Assessment

     4.1.2.2.	Report Creation

     4.1.2.3.	Report Delivery

4.1.3.	Maintain Business Relations with Clients

	4.1.3.1.    Educational Resources
	
	4.1.3.2.    Customer Support

## 4.2. Business Operational Policies and Rules
4.2.1.	Health and Safety

4.2.2.	Quality 

4.2.3.	Code of Conducts

4.2.4.	Customer Services

## 4.3. Business Operational Constraints
*	Provide a completed report within 48 hours.
*	Client Data privacy

## 4.4. Business Operational Modes
Operational: Inspections scheduled within one week of call, inspections performed promptly as scheduled, and reports delivered within 24 hours of inspection, meeting high-quality standards.
Degraded: Inspections scheduled within one month of call, or inspections delayed or rescheduled by the inspector, or reports delivered within 48 hours of inspection, meeting minimum quality standards.
Failed: No availability to schedule an inspection in the needed customer time frame, inspection canceled by the inspector, or report delivered over 48 hours after the inspection, failing to meet some target quality standards.

## 4.5. Business Structure
Due to the size of TSI, there is no management structure. Responsibilities within the company are split by the capability and availability of the two employees.


# 5. Preliminary Operational Concept of Proposed System

## 5.1. Preliminary Operational Concept

### 5.1.1. Operational Policies and Constraints
The main operational policies and constraints for the proposed system is client data security. Additionally, all files should be stored locally, secured using protocols as defined by TSI, and grouped by year, month, then customer.

### 5.1.2. Description of the Proposed System
The proposed system will allow the user to input photos and associated captions as well as other text inputs for specific remediation instructions. Input photos can also be cropped and enlarged as needed. The system will have support to compile a report during the inspection using a laptop computer, or after the inspection using any computer, with the ability to transfer reports between computers in a compressed file format. The system will be designed to automatically cache all changes until they are saved. The system will also allow blocks of content to be reordered and will automatically update formatting according to the selected template. PDF documents can be inserted into the generated report, and the whole document can be exported as a PDF to be sent to the customer using the existing HomeGauge system. Additionally, the system will have an interface for creating and editing the templates used, as well as exporting and importing templates between computers.

### 5.1.3. Modes of System Operation
The two modes of operation for the proposed system will be during the mold assessment and after the mold assessment has been completed.

### 5.1.4. User Classes and Other Involved Personnel
The Mold Assessor is the primary user class, and customer service also needs to be involved.

### 5.1.5. Support Environment
The proposed system will support Windows 10 and Windows 11 computers.

## 5.2. Preliminary Operational Scenarios

### 5.2.1. Entering Information During Assessment
The Mold Assessor will use the input subsystem to add pictures and comments throughout the assessment.

### 5.2.2. Entering Information After Assessment
The Mold Assessor will use the input subsystem to add pictures and comments after the assessment.

### 5.2.3. Editing a New or Existing Report
The Mold Assessor will use the document editing subsystem to modify and rearrange pictures and comments.

### 5.2.4. Creating a New Template from a Blank Document
An employee will create a new template using the template building subsystem starting from a blank document.

### 5.2.5. Creating a New Template from an Existing Template
An employee will create a new template using the template building subsystem starting from an existing template.

### 5.2.6. Editing an Existing Template
An employee will edit an existing template using the template-building subsystem.

### 5.2.7. Deleting an Existing Template
An employee will delete an existing template using the template building subsystem with a confirmation of deletion.

### 5.2.8. Exporting Report for Customer
Customer Service will compile and export written reports to digitally transmit to customers.

### 5.2.9. Exporting an Existing Template
An employee will use a menu option to create a transferable file that contains all template format information.

### 5.2.10. Importing an Existing Template
An employee will use a menu option to create a new template with a new name from a file containing previously exported template format information.

### 5.2.11. Exporting a Report to move between Computers
An employee will use a menu option to export a report into a compressed file to enable easy transfer between computers.

### 5.2.12. Importing an Existing Report
An employee will use a menu option to import an existing report from a previously created compressed report file.

### 5.2.13. Automatic Caching of Changes
As an employee makes changes, the system will store all changes automatically to a cache file until the changes can be saved. Once the changes are saved, the cache file will be cleared.

# 6. Other Preliminary Life-Cycle Concepts

## 6.1. Preliminary Development Concept
The preliminary development concept for the proposed system is to interview the Mold Assessor, Customer Service, and other employees that would need to work with the proposed system. A step-by-step process of the current workflow will also be surveyed. The solution will be determined in collaborative meetings with the user. The requirements definition will be written in collaborative meetings with the client. The solicitation and contracting will be determined by negotiated with Human Resources. The design will be prototyped based on client and user meetings and presented for feedback at client and user meetings.

## 6.2. Preliminary Acquisition Concept
The preliminary acquisition concept is to meet the needs and requirements set forth by TSI.

## 6.3. Preliminary Deployment Concept
During the testing phase, the system will use provided sample data and will be compared against manually written reports. It will then be installed by customer service, and the software will be introduced to the users by going through the key functions in a training seminar and providing additional guides and resources.

## 6.4. Preliminary Support Concept
When an error occurs in the proposed system, the user can report the issue by providing the Error Log to customer support and receive feedback through customer support regarding how to work around the issue until a permanent fix can be implemented in the next update.

When the user is unfamiliar with the User Interface, the proposed system will provide informational training resources online through customer support.

## 6.5. Preliminary Retirement Concept
To retire the proposed system, all associated installed applications will need to be uninstalled and all cache and log files will need to be deleted from the user's documents folder.


# 7. Project Constraints
To complete this project within the specified time and budget, only basic text-editing and image-formatting features will be fully implemented and an existing text-editing system will be employed as a starting point.


# 8. Appendix

## 8.1. Acronyms and Abbreviations
TSI - Trade Secrets Inspections, LLC

## 8.2. Definitions
* Assessment - State of current conditions in a residence based on conditions as observed and measured during an inspection.
* Report - A formal document describing all relevant findings to the requested inspection service.
* Mold Report/Mold Remediation Report - The findings after an air-quality and mold assessment inspection, including the process required to be followed by a mold remediation company to remove the mold from the residence.

## 8.3. List of Figures

![Workflow for General Software Use](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%201.1.png)

    Figure 1.1: Workflow for General Software Use


![Concept Wireframe for Startup Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%201.2.png)

    Figure 1.2: Concept Wireframe for Startup Window


![Concept Wireframe for Document Editing Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%201.3.png)

    Figure 1.3: Concept Wireframe for Document Editing Window


![Concept Wireframe for Template Editing Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%201.4.png)

    Figure 1.4: Concept Wireframe for Template Editing Window


![Concept Wireframe for Insert Image Popup Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%201.5.png)

    Figure 1.5: Concept Wireframe for Insert Image Popup Window


![Workflow for Template-Based Changes](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%202.1.png)

    Figure 2.1: Workflow for Template-Based Changes


![Concept Wireframe for Startup Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%202.2.png)

    Figure 2.2: Concept Wireframe for Startup Window


![Concept Wireframe for Document Editing Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%202.3.png)

    Figure 2.3: Concept Wireframe for Document Editing Window


![Concept Wireframe for Template Selection Menu Drop-down](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%202.4.png)

    Figure 2.4: Concept Wireframe for Template Selection Menu Drop-down

![Concept Wireframe for Template Editing Window](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Figures/Figure%202.5.png)

    Figure 2.5: Concept Wireframe for Template Editing Window