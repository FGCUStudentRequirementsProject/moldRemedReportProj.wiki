# Business Requirements Specification (BRS)
A Business Requirements Specification document outlines the specific requirements a business has for a given software product, both as deliverables and constraints, both from the business itself as well as regulations the business must follow. It includes the full scope of the planned project and how to go about changing the project plans as the project proceeds, as well as all other functional and non-functional (and business) requirements.

# Reading Notes
## Business or Mission Analysis - [Link](https://www.sebokwiki.org/wiki/Business_or_Mission_Analysis)
* Need to understand the business before attempting to make a product for them
* Not focused on specific functions, but rather more general operational actions (defines the problem, not a solution)
* Can be elicited using mock-ups, demos, and modeling or analysis techniques
* Operational concept/concept of operations (solution) typically drafted as a part of Mission Analysis (but is refined in a later stage - Stakeholder Needs and Requirements)
* Must identify gaps, issues, and future evolutions for selected strategy - includes technical, business, security, and more - part of the OpsCon or ConOps draft

## Business or mission analysis process - IEEE 29148-2018 6.2
* Purpose: define the business/mission problem/opportunity to then identify the solution space and select solution(s) to solve the problem/opportunity
* Provides full analysis of the problem and several potential solutions, a selected solution (or set of solutions), and traceability for why every part is designed the way it is.
* Preparation requires review of identified problems/opportunities and the business/mission objectives, and how the specific business organization can have gaps in capabilities. Additionally, need to prepare a strategy regarding what topics need to be collected and how to approach collecting them, as well as how the problem and solution space are identified.
* Identify support systems the business is currently using that will need to be integrated into the project, primarily for the final product (even services external to the business). Access needs to be obtained/acquired to these services for development.
* To determine the problem, need to analyze existing user/customer complaints in the context of the business, with a focus on relevant trade-space factors since they define the problem in the business's terms and provide technical parameters that the business uses to determine its own effectiveness. Then define in specific terms the problem to be focused on and solved.
* Determine the solution space by generating the OpsCon outline, Acquisition Concept, Deployment Concept, Support Concept, and Retirement Concept (full life cycle of a product) for different potential solutions, and identify each candidate solution individually from this list. Evaluate how the primary solution compares against the alternatives and determine which one is best to proceed with as well as the best alternative solution to proceed with if availability constraints prevent the primary solution from being viable.
* Traceability is a major focus that must be maintained through this process so that it can be documented how each feature is intended to meet the business's needs, as well as how they relate to the best alternative solution. The documents generated previously for the solutions should also be provided as a reference for future steps in refining these requirements.

## BRS example outline - IEEE 29148-2018 8.2.2 
1. Introduction

     1.1 Business Purpose

     1.2 Business Scope

     1.3 Business overview

     1.4 Definitions

     1.5 Major Stakeholders

2. References

3. Business Management Requirements

     3.1 Business Environment

     3.2 Mission, Goals, and Objectives

     3.3 Business Model

     3.4 Information Environment

4. Business Operational Requirements

     4.1 Business Processes

     4.2 Business Operational Policies and Rules

     4.3 Business Operational Constraints

     4.4 Business Operational Modes

     4.5 Business Operational Quality

     4.6 Business Structure

5. Preliminary Operational Concept of Proposed System

     5.1 Preliminary Operational Concept

     5.2 Preliminary Operational Scenarios

6. Other Preliminary Life-Cycle Concepts

     6.1 Preliminary Acquisition Concept

     6.2 Preliminary Deployment Concept

     6.3 Preliminary Support Concept

     6.4 Preliminary Retirement Concept

7. Project Constraints

8. Appendix

     8.1 Acronyms and Abbreviations

## Business requirements specification (BRS) content - IEEE 29148-2018 9.3
* BRS Overview - The structure of the document needs to match business partners and work being done and contains content relevant to the project and the business's requirements.
* Business Purpose - Why is the project being considered now by the business?
* Business Scope - Business domain and the range of activities done by the business, and the scope of the project being developed in relation to the domain.
* Business Overview - Major internal divisions/structure of the company and external relations to the company (diagram recommended).
* Major Stakeholders - Who are stakeholders (or major classes of) in the business and how do they influence business decisions and the project?
* Business Environment - Internal/external factors to consider while working with the business, particularly for the elicitation phase.
* Mission, Goals, and Objectives - The desired outcome.
* Business Model - How the business intends to achieve its mission, with a focus on parts that could be relevant to project development later.
* Information Environment - Overall strategy for information system organization (database configuration, long-term infrastructure plans/designs, and past and future project plans). The goal is to integrate the current project into existing business systems nicely and allow for planned future expansions.
* Business Processes - Procedures and system interfaces within procedures. The goal is to capture how the system supports the business's activities - diagram recommended).
* Business Operational Policies and Rules - Conditions that affect business activities (when something starts/stops/branches/etc.).
* Business Operational Constraints - Things that must be done or expectations that must be met while doing the business process.
* Business Operational Modes - How the business plans to respond to unusual circumstances like extremely high activity or a system fails.
* Business Operational Quality - What is the order of importance for different circumstances (quality vs speed, for example)
* Business Structure - Internal business structure (relevant to the project) including divisions/departments and roles, responsibilities, and geographic organization.
* High-level Operational Concept - Operational features (no design details). Should include operational policies and constraints, a description of the proposed system, modes of system operation, user classes/involved personnel, and the support environment.
* High-level Operational Scenarios - How users/operators/maintainers interact with the system in key usage contexts.
* Other High-level Life-cycle Concepts - How the system is acquired, deployed, supported, and retired.
* Project Constraints - Constraints relating to completing the project within the given cost and schedule.

## Business Analysis Process (Only first 4 steps) - [Link](https://www.bridging-the-gap.com/business-analysis-process/)
* Step 1: Must familiarize yourself with the business before diving into the project to avoid miscommunication and misunderstanding. Also need to make sure the business knows what to expect from you.
* Step 2: Determine the primary objectives for the business in relation to this project to prevent confusion later on (understand the scope the business cares about).
* Step 3: Clearly define the scope of the project such that everyone knows what they need to contribute.
* Step 4: Form a plan for Business Analysis to make the collection process smooth and successful. Determine what parts are the most relevant for the project and which things are most important to focus on.

## Research/Information Literacy - [Link](https://sites.google.com/site/profvanselow/success/research)
* To ensure the information collected is good, only use reliable sources, cross-reference facts between multiple sources, and ensure to only collect facts and not fiction or opinion.
     * Form a hypothesis while researching and keep evaluating the hypothesis throughout the research to collect accurate information.
* Different types of sources are better at providing different kinds of information, and many sources found online have little credibility.
     * Academic/scholarly articles are generally the most reliable sources. The school library provides access to academic databases and has many published papers in the library. Google Scholar is another reliable place to find academic articles.
     * Search engines now have advanced search features that can aid in the research process (both on the internet and in databases).

## Business Analyst - Software Requirements Textbook (Weigers) Chapter 4
* Business Analyst's Roles - Work with the client throughout the project to elicit, analyze, document, and validate their needs and acts as the primary method of interpretation between the development team and the client (communication may go around the analyst). Only a project role, not necessarily a job title (also has many synonymous names), but is distinctly different from a project manager (might be the same person). The role is not suited to everyone and does require special training, knowledge, skills, and resources.
* Business Analyst's Tasks - Define the business requirements for the project, then plan how to elicit, analyze, document, validate, and manage requirements, and identify the users and project stakeholders to ensure all relevant members are properly represented in the design and validation of the project. Then use the plans made to elicit (help users articulate), analyze (understand and compare, as well as find potential issues), document (keep everything organized for the rest of the project), and communicate (all involved parties (clients, stakeholders, users, developers, and more) need to stay up-to-date) the requirements of the project. Afterward, requirements validation should be led by the Business Analyst to ensure they contain all the correct information in unambiguous terms, as well as to facilitate prioritization of the requirements determined to make all stakeholders and developers happy and not alienate either party. Throughout the whole project the requirements must also be managed, ensuring everything is on track and that any changes requested are adequately defined and do not collide with existing plans.
* Essential Analyst Skills - The most important skills are listening, interviewing, questioning, analysis, and quick thinking to enable smooth elicitation and planning with clients, particularly difficult stakeholders, while also ensuring enough detail is gathered initially so that the development team knows what to do without having to bother the stakeholders repeatedly for more details as they are needed. Other key skills are systems, learning, facilitation, leadership, observation, communication, organization, modeling, interpersonal, and creativity so that all the roles of the Business Analyst can be completed succinctly and accurately without confusion and information can be conveyed accurately to every party involved and that everything is possible as well as presenting solutions that may not have been considered by others.
* Essential Analyst Knowledge - Need a wide array of technical knowledge since they are designing the high-level implementation of the system without specific details. They also need to know requirements well so that it can be spread throughout the entire project and the project can meet its goals. The Business Analyst is in the primary position to ensure a project runs smoothly and delivers what the customer needs and not just what they say they want.
* Making of a Business Analyst - Can come from many different places, typically from other industry roles, both development and business. They can also be experts on the subject at hand. Often projects lack Business Analysts and other project members are expected to fill the role, which can lead to failing projects. Some people start their careers (at least in this type of field) as Business Analysts, which has its own benefits and drawbacks. Every background has weaknesses and flaws, but all can be carefully balanced if the person has the right skill set to be a Business Analyst.
* Role of an Analyst in Agile Projects - The functions of a Business Analyst still need to be done in an agile project, but may not be done in the same order and may have a different name (typically product owner). The roles can also be somewhat split among some of the developers as well, although some projects still maintain a distinct Business Analyst role. The traditional roles of a Business Analyst must be done, but differently to embrace the spirit of an agile project, and may also have to be involved more in other elements of the agile project as well and needs to embrace that. Agile projects need to maintain a balance between no planning and fully planned to maintain flexibility while still delivering a good final product.
* Creating a Collaborative Team - Projects only succeed smoothly if all the parties work together and trust each other. Often the separate parties do not properly respect each other, which leads to conflicts.

## Establishing the business requirements - Software Requirements Textbook (Weigers) Chapter 5
* Defining Business Requirements - Business requirements are the business opportunities, business objectives, success metrics, and a vision statement that outlines the need for 1+ projects to deliver solutions and the ultimate outcome from them. They set the context for and measurement of the benefits the business intends from a project. The source can vary, and often the actual benefit can be hard to determine, but a project should only be done if it has a clear value to the business, and the intent can be hard to understand in order to make appropriate decisions. Accountability is another common cause of vagueness in projects, particularly in timelines. The Business Analyst is in charge of ensuring that this does not happen, and true business objectives (or requirements) have only one solution. Product vision describes succinctly how a product will achieve its intended business objectives (in part or in entirety) - make sure the vision actually solves the problem it intends to. The product scope outlines what the current project is focused on within the vision, particularly for each release (scopes should increase over time). Business requirements may also outright conflict with each other, which must be resolved before the project can be completed (or even started, ideally, since the developers should not have to resolve the conflicts) - focus must be on maximizing business value to the primary stakeholders, and avoiding superficial characteristics can help with this a lot since they don't tend to truly address business objectives. Managing project scope and avoiding scope creep is also critical to a successful project, particularly as more parties get involved (particularly more stakeholders).
* Vision and Scope Document - Condenses business requirements into a single deliverable that can lead to development work. The scope remains high-level and the details can be determined and refined throughout development as they each determine their own scopes within the scope determined above. The specific names can vary, and a lot of the details change whether it is a corporate project or a commercial project, but all need this in some form. Each part describes how the project will meet goals in that way, or how the project will be guided (all must be specific, obtainable goals that can be tested and verified). The vision statement should be a concise summary of the long-term purpose/intent of the project while still being realistic. A common keyword template for the vision statement is: *For* [target customer], *Who* [statement of the need/opportunity], *The* [product name], *Is* [product category], *That* [primary capabilities, benefits, compelling reason to buy/use], *Unlike* [primary competitive alternative/current system/current business process], *Our product* [statement of primary differentiation and advantages]. Risks should also be summarized, both with developing (such as competition, timing, user acceptance, and implementation issues) and not developing (such as less efficient practices). Assumptions and dependencies must also be mapped out in order to make clear unstated goals or restrictions, particularly since assumptions are rarely shared between parties natively. Part of defining the scope of the project is clearly delineating what the project will and will not do, which can also help avoid excessive scope creep. Keeping focus on the original goals can greatly help in managing scope, particularly if suggested scope increases cannot be linked back to the original product vision or business requirements (but keeping a note of them for future potential releases is still worthwhile). The initial release scope is one of the most critical and is the easiest to overinflate, causing many delays and unhappiness with everyone (but don't ignore nonfunctional requirements). Managing the scope of subsequent releases can be best done with a roadmap of upcoming releases. Listing limitations, particularly ones that a stakeholder may expect is also very important to avoid conflict, particularly when trying to manage scope. It can be helpful to split stakeholders into major categories, particularly when managing a lot of different stakeholders since they can be more easily managed in groups, even if just in the approach. Managing the priorities of requirements in the project is also critical and plays a huge role in determining the scope of each release. It is also critical to consider how the final project is going to be deployed since that can change development approaches significantly.
* Scope Representation Techniques - Different diagrams (such as a **context diagram** (visualizes the boundaries and connections between your system and everything else), **ecosystem map** (shows all related systems and how they interact with your system, even without direct interfaces), **feature tree** (shows all features and gives progressively more detail on each major feature, and can be very useful in selecting what to include and what not to in the scope of each project iteration), and **event list** (identifies all events (user, temporal, or signal) outside the system that could trigger a response from the system - the functional requirements would describe the responses)) can be used to help represent the project scope and to help keep the project scope manageable. Many of these diagrams complement each other, but they do not all have to be made for every project.
* Keeping Project Scope in Focus - Scope is only a definition or guidelines. Scope change can be beneficial, it just needs to be managed properly (often by a Business Analyst). There are 3 outcomes (out of scope, in-scope, or out of scope but should be included). If the scope is expanded, either something else must be dropped, or more funding and/or time must be given. That decision should be based on the value to the business objectives (best if quantifiable). Assessing the impact of scope changes tends to be the hardest part due to all the renegotiations and updates to plans, but it leads to a better product delivered with happy customers/clients, if managed correctly. 
* Vision and Scope in Agile Projects - Agile projects inherently handle scope differently, but it must still be closely managed in order to maintain a schedule. However agile can handle scope creep much more effectively, since it was built around the concept. Different approaches to agile development can put limits on different parts and let other elements adjust themselves, such as fixed delivery dates, but variable scope, or vice-versa. The contents of vision and scope documents may not be created in agile products explicitly, but they are still very relevant in agile projects (as well as the models listed above).
* Determining Completion from Business Objectives - Work completion can be determined when a sufficient value has been delivered on (regarding the business objectives). With more iterative development approaches, the endpoint can be vague, and the entirety of the backlog of work may not be completed before the project finishes. If a project has been preplanned with set iterations and has a clear vision for the final product, then once the iterations are completed the project is finished. Vague outlines can be frustrating for many in the business world since they cannot plan for these type of projects, however they tend to deliver better products overall, unless clear business objectives can be determined and refined. A big focus for any project is good, clear business objectives, otherwise, the project is just wandering aimlessly.


# My Business Analysis
[Business Analysis](https://github.com/FGCUStudentRequirementsProject/moldRemedReportProj/blob/main/Business%20Analysis.md)

I created my business analysis and business requirements specifications by carefully eliciting information from my sponsor company (Trade Secretes Inspections), then I refined my information by cross-referencing and researching the topics provided by my sponsor company to ensure accuracy and full comprehension before completing the first draft of my business analysis. Further research will be conducted to improve the quality of my analysis before the second draft is completed.