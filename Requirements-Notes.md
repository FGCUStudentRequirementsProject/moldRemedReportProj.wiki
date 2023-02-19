# General Requirement Statement Notes
<!--*Add notes related to requirement statements in general.*-->

Requirements come from business rules (typically constraints or necessary features), or are describe the desired product in detail (in terms of result, not process to implement unless absolutely necessary).

## Product and Process Requirements
<!--*Differentiate between a product requirement and a process requirement. (SWEBOK 1.2)*-->

As described in SWEBOK section 1.2, a product requirement is either something the software needs to do or cannot do as a product. While a process requirement is a constraint on how the software is made (such as which systems must be used for a certain task like user authentication).

## Functional and Nonfunctional Requirements
<!--*Differentiate between a functional requirement and a nonfunctional requirement. (SWEBOK 1.3)*-->

As described in SWEBOK section 1.3, a functional requirement describes a specific action or task the software does, and has a finite set of test steps for validation. A nonfunctional requirement constrains the solution, often setting a minimum quality regarding performance, maintainability, safety, reliability, security, interoperability, and more.

## Requirements Construct
<!--*Summarize and cite 29148-2018 5.2.4*-->

As described in 29148-2018 section 5.2.4, a requirement is a statement that expresses the client's needs, conditions, and applied constraints.
A well-informed requirement requires one or more of the following:
- The product shall meet current standards or the product within the system should solve a problem, achieve an objective, or address the client's concern
- It's qualified by measurable conditions
- It's bounded by constraints (achievable tasks)
- The product should perform the given tasks provided by the stakeholder or functionality of the system (not in terms of the capability of the user, client, nor operators)
- It can be verified (how the product function within the system )

In writing a requirement, it needs:
- Condition
- Subject (System software etc) 
- Action (What shall be done)
- Object (How does the action impact the object)
- Constraint on the system
	
Constraints can be generalized to these factors:
- Existing system compatibility needs (interfaces and platforms)
- Physical size
- Laws and regulations of operating region
- Time and budget
- Maintenance needs
- User/Operator capabilities

## Characteristics of individual requirements
<!--*Summarize and cite 29148-2018 5.2.5*-->

As described in 29148-2018 section 5.2.5, characteristics of individual attributes are:
- Necessary: Defines an essential characteristic, capability, or quality factor.
- Appropriate: The specific intent and amount of detail of the requirement are appropriate to the "level of the entity" (referring to the scope). 
- Unambiguous: The requirement is stated so that it can be interpreted in one way and is easy to understand.
- Complete: The requirement of the necessary capability, characteristics, quality, and constraints to meet the client's need without needing additional information to understand the requirements.
- Singular: The requirement states a single capability, characteristic, constraints/ quality factor.
- Feasible: The requirements can be realized within constraints(cost, technical, schedule) with acceptable risks.
- Verifiable: The requirement is structured and worded such that it satisfied the client's requirements.
- Correct: The product meets the requirements or is accurate.
- Conforming: Each item fits within a standard approved template format.

## Requirements language criteria
<!--*Summarize and cite 29148-2018 5.2.7*-->

As described in 29148-2018 section 5.2.7, requirements language criteria should state 'what' rather than 'how'. Focus on what is needed only, do not include design decisions. Additionally, avoid vague terms that can have multiple interpretations or cannot be clearly tested and verified as completed. 

## Requirements attributes
<!--*Summarize and cite 29148-2018 5.2.8*-->

As described in 29148-2018 section 5.2.8, requirements attributes are descriptive attributes that should be defined to assist in identifying relevance and aid in understanding as well as management. Some key attributes to define include: identification (unique tag or number so it can be easily referenced), version number (to track changes), owner (who maintains the requirement and is involved in changing it), stakeholder priority (how important it is to get done), risk value (based on dependencies as well as other general risks), rationale (the reason why this should be included), difficulty (how hard to implement), and type (categorical type based on other attributes). Some specific examples of type include: functional/performance (tasks of the system), interface (interactions between systems), process (rule compliance and implementation process restrictions), quality (nonfunctional, 'ilities'), usability (user performance needs), and human factors (how to interface with humans).

# Sample Requirement Statement
<!--***Write one good original requirement for any software project.***-->

In order to promote data integrity <!--[condition]-->, the system <!--[subject]--> shall cache <!--[action]--> all unsaved data <!--[object]--> in a dedicated file on the system host <!--within 5 seconds of it being entered into the system--> <!--[constraint]-->.

## Characteristics of this individual requirement
<!--*List each characteristic of individual requirements from 5.2.5 and justify how your requirement possesses that characteristic.*

***For example:*** 
*Conforming: This requirement uses a syntax templates from 29148-2018 5.2.4 Figure 1 — Examples of functional requirements syntax.*-->

- Necessary: This requirement defines a unique and essential aspect of the system not covered by other requirements.
- Appropriate: This requirement does not specify unnecessary constraints and is written at the appropriate level for where the requirement applies.
- Unambiguous: This requirement has enough detail to outline the intent clearly.
- Complete: This requirement includes enough information to fully explain what is needed without outside information.
- Singular: This requirement refers to only one capability of the system and has only one constraint that can apply to it.
- Feasible: This requirement can be met within other system constraints and does not add unnecessary risk.
- Verifiable: This requirement has clearly defined completion conditions that can be tested and verified.
- Correct: This requirement accurately defines what is desired from the system.
- Conforming: This requirement uses the first syntax template from 29148-2018 5.2.4 Figure 1 - Examples of functional requirements syntax.

## Requirements language criteria
<!--*Justify how your requirement meets all of the criteria from 5.2.7.*-->

This requirement has clear descriptions and focuses exclusively on what needs to be done while also avoiding any vague terminology, therefore it meets all the criteria as given in 29148-2018 5.2.7.

## Requirements attributes
<!--*Include at least the following attributes from 2.5.8:*-->

- Identification: Data-Save-1
- Stakeholder Priority: Medium
- Rationale: This requirement is intended to improve the ease of software use and enable quicker recovery from unexpected errors.
- Difficulty: Nominal
- Type: Product (the requirement is something the system needs to do), Functional (the requirement is something the system does rather than a quality of the system)

<!--**Identification**: *It must be uniquely identified so that it can be subjected to software configuration management over the entire life cycle of the feature and of the software. (If the requirement is related to making a payment on an order for example, the unique identifier could be words, like Order.Pay, or numbers, like 1., or a combination, like Order-1.)*-->
<!--**Stakeholder Priority**: *It must have a priority rating to enable tradeoffs in the face of finite resources and a status value to enable project progress to be monitored. (You could just write "Priority: Highest" or High, Medium, Low, Lowest, or use 1-5 with 1 being highest) See factors that influence the prioritization of requirements*-->
<!--**Type**: *Identify and justify whether your requirement is a product requirement or process requirement. Identify and justify if your requirement is a functional requirement or nonfunctional requirement.*-->