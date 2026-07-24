This document defines the core foundation and architecture of the system. It is not intended to cover every implementation detail, workflow, or edge case, which will be addressed in separate specifications.
 
General Notes

The frontend and backend should be maintained in two separate repositories. All communication between them should occur through API endpoints.
The backend should continue to use Laravel and PHP. There is no strong preference for the frontend technology stack, provided it integrates cleanly with the backend API.
Many of the existing components and patterns from Rhythm can likely be reused for this product.
This product has a more straightforward workflow than the previous direction:
The internal team onboards the customer.
The customer completes the required sections through an AI-powered chat experience.
The collected data is exported and shared with the attorney outside the platform.
Once the attorney’s work is complete, the final documents are generated and shared with the customer through the platform.

Onboarding of Customers

New customers will be onboarded by our internal team.

The onboarding flow should be managed through a dedicated interface in the existing admin portal. When creating a new customer, the team should provide the following information:
Company Name
Website of the company
Users to invite (one for now?)

Creating a new customer should trigger an automated research process that collects publicly available information about the company from online sources.
The research process should:
Gather relevant information about the company, including its website content and other publicly available data.
Identify and classify the company’s industry.
Find five existing Franchise Disclosure Documents (FDDs) from similar businesses operating in the same or a closely related industry.
The retrieved FDDs should be stored in a dedicated database table along with relevant metadata, such as the company name, industry, source, and retrieval date.

Before initiating a new search, the system should check whether suitable FDDs for the identified industry already exist in the database. Previously retrieved FDDs should be reused when appropriate to avoid unnecessary scraping and duplicate records.

As part of the preparation process, the scraper will also generate the customer-specific onboarding structure, including:
The list of sections that the customer will complete.
The Question Bank that will be used throughout the onboarding process.
The generation of both the sections and the Question Bank is described in more detail below.

Once all preparation steps have completed successfully and approved by our team, the system should send a welcome email to the invited user.

The welcome email should allow the user to create their password and access the customer portal. Upon their first login, they should be presented with a product walkthrough that explains the onboarding process and how to use the platform.

Sections management

The definition and management of customer sections is a core part of the product. The section structure should be standardized enough to provide a consistent experience across customers, while still allowing customer-specific customization when needed.

Suggestion : 
The system could support configurable section templates stored in the database. Each template should define the default list of sections, the content and fields associated with each section, any rules, conditions, or validation requirements that apply to the section.

When a template is assigned to a customer, its configuration should be copied into a separate customer-specific structure. This creates a snapshot of the sections, fields, content, and rules that apply to that customer at the time of onboarding. Once created, this customer-specific configuration should be independent from the original template.
As a result:
Adding a new section to a template should not automatically add it to existing customers.
Updating the fields, content, or rules of a template section should not automatically modify existing customers.
Changes may be manually applied to an existing customer when needed.
Additional sections or fields may be added for a specific customer without affecting the template or any other customer.
This approach allows the product to remain standardized while preserving flexibility and preventing future template changes from unexpectedly affecting customers who are already in progress.

The current list (subject to change) is available here in 'FDD Items - Optimal Knowledge Ingestion.md'

These sections are specific to the FDD. There will be other sections (related to the Ops manual) that will be customer specific and based on a dynamic list of questions. More details later.

Main Product Interface

The customer-facing product is intentionally simple and is centered around a single primary page.
The interface consists of two main areas:
A list of sections that the customer needs to complete.
A chat interface where the customer interacts with the AI.
Each section has its own independent conversation thread. When a customer selects a section, the chat displays only the conversation related to that section. Conversations are not shared across sections.
For example:
The customer opens Section 1 and answers several questions.
They switch to Section 2, where they begin a new conversation focused exclusively on that section.
Later, they return to Section 1 and continue the existing conversation exactly where they left off.
This separation allows each conversation to remain focused on a single topic and prevents unrelated discussions from becoming mixed together.
Although conversations are isolated by section, the structured data collected throughout the onboarding process belongs to the customer as a whole.
Information captured while completing one section should be available to the AI when assisting with other sections if it provides useful context. However, cross-section references should be used sparingly, as most sections are expected to be largely independent.
In other words:
Conversation history is scoped to an individual section.
Structured customer data is shared across all sections.

Custom Widgets in the chat

Although the primary interface is a traditional AI chat, the assistant must be able to render interactive widgets within the conversation whenever a structured interaction is required.

These widgets are embedded directly in the chat and behave as self-contained UI components.

For the initial version, a user must complete and explicitly save or confirm the widget before the AI continues the conversation. This ensures that the required information has been collected and validated before moving on.

The chat should treat a completed widget as part of the conversation history, just like a normal message. After a widget is completed, the user could use the general chat to request a change which would display a new widget with the previous data.

While the chat is literally just a chat like ChatGPT where the user messages back and forth with the AI, sometimes the AI will need to display a self contained dynamic widget in the chat. The user needs,(for this version) to confirm and save the content of the widget to continue that chat conversation aspect. We are starting with 3 different widgets:

Document Upload : 
Allows the user to upload one or more documents requested by the AI.
The widget should support:
Displaying clear instructions about which documents are required.
Uploading one or multiple files.
Confirming the upload before continuing the conversation.

Structured Form : 
Displays a predefined set of form fields that the user must complete.
Each field should support:
Appropriate input types (text, number, date, select, etc.).
Validation rules.
Inline validation feedback before submission.
Once all validation passes, the user confirms the form and the collected data becomes available to the AI.


Voice Conversation : 
Allows the user to answer a topic through a voice conversation instead of typing.
The widget should integrate with Vapi to initiate and manage the conversation.
Ideally, the widget should support two methods of participation:
Starting the conversation directly from the browser using the user's microphone.
Displaying a dedicated phone number that the user can call from their mobile device to complete the same conversation.
Regardless of how the conversation takes place, the resulting transcript and structured information should be stored identically and made available to the AI as if it had been collected through the browser experience.
The widget system should be designed to support additional widget types in the future without requiring changes to the core chat architecture. Widgets should share a common lifecycle (render → interact → validate → save → resume conversation), allowing new interaction types to be added as the product evolves.
Each widget may include its own contextual sub-chat to help the user understand and complete the requested information.
This sub-chat should be scoped exclusively to the widget and remain separate from the main section conversation. Its purpose is to clarify instructions, answer questions about the widget, and help populate the widget fields.
For example, if a widget asks the user to select the types of products they sell, the user could write: “I only sell beer.”. The widget-level AI could interpret this response and automatically select the corresponding checkbox. However, AI-assisted changes within the widget should not be considered final. The user must still review the populated values and explicitly click Submit or Confirm before the widget is completed and the main conversation can continue.
The widget-level sub-chat should not add messages directly to the main conversation history. Only the final submitted widget data should become part of the core conversation context.
Special Ops Manual sections
The Operations Manual onboarding follows the same high-level workflow as the FDD onboarding: the customer completes a series of sections, each focused on a specific topic.
The primary difference is that the Operations Manual content is highly customer-specific. Rather than relying on a mostly standardized set of sections, the system generates a tailored set of questions during the initial onboarding process.
Question Generation
For each customer, the system should generate multiple groups of questions based on:
The company's business and industry.
Information collected during the initial research process.
Existing Operations Manual templates and examples.
Previously generated questions available in the Question Bank.
Whenever appropriate, the system should reuse existing questions from the Question Bank rather than generating entirely new ones. Newly generated questions may also be added back to the Question Bank for future reuse and continuous improvement.
Answering Questions
Each question should be answered using one of two input methods:
Voice (preferred), using the voice conversation widget.
Text, through the standard chat interface.
Regardless of the input method, answers should be converted into structured data that can be referenced throughout the onboarding process.
Shared Context
Unlike the FDD workflow, Operations Manual questions are expected to have significant overlap and dependencies.
The AI should maintain a shared understanding of all information collected across Operations Manual sections. Answers provided in one section should be used proactively to:
Avoid asking duplicate questions.
Prefill or infer answers when appropriate.
Ask more specific follow-up questions based on previously collected information.
Maintain consistency across the final Operations Manual.
As a result, the Operations Manual experience should behave as a single continuous knowledge-gathering process, even though the questions are organized into separate sections for usability.

All these questions would be answered by voice (preferred) or text.
The main difference is that there will be a lot more shared info between the questions of different sections.
Post-Completion Workflow
Completing all onboarding sections does not immediately generate or expose a draft Franchise Disclosure Document (FDD) to the customer.
Instead, the collected information enters an internal review process before any final documents are produced.
Once the customer has completed every required section:
The customer's responses and structured data become available in the internal admin portal.
Our team reviews the collected information.
The data can be exported in a format suitable for sharing with the attorney.
For the initial version of the product, the attorney is not a platform user. All communication with the attorney will occur outside the platform (e.g., email). A future version may include a dedicated attorney portal where attorneys can review customer data directly.
Customer Follow-Up
During the attorney review process, additional information or clarification may be required.
For the initial version, our team will act as the intermediary between the attorney and the customer.
The workflow is as follows:
The customer completes all onboarding sections.
Our team exports the collected information and sends it to the attorney.
The attorney reviews the submission and requests any necessary clarifications.
Our team communicates those questions to the customer through the platform.
The customer responds within the platform.
Our team shares the customer's responses with the attorney using external communication channels.
The customer should not communicate directly with the attorney through the platform in this version.
Internal Messaging
The platform should include an internal messaging feature that allows conversations between our team and the customer during the review phase.
This conversation is separate from the AI-powered onboarding chats and is intended solely for human-to-human communication regarding clarifications, missing information, or requested revisions.
Final Documents
Once the attorney has completed their review and approved the final documents, they will be delivered to the customer outside of the platform for the initial release.
Future versions of the product may allow final documents to be generated, managed, and delivered directly through the customer portal.• Legal entity name: [Sunrise Bowls LLC]
• Entity type: [Florida Limited Liability Company]
• State of incorporation: [-- Not Found –]
• Date of incorporation: [March 14, 2022]
• Principal address: [1180 Brickell Ave, Miami, FL 33131]

[Confirm Button]

Admin Interface
The internal admin interface is a critical part of the product. It should provide our team with complete visibility into each customer's progress and allow us to monitor onboarding in real time.
Customer Dashboard
The admin portal should display a list of all customers along with their current onboarding status, including:
Overall completion percentage.
Current section being worked on.
Last activity timestamp.
Assigned internal team member (if applicable).
Current stage of the workflow (Onboarding, Attorney Review, Completed, etc.).
Progress Tracking
For each customer, the admin should provide a detailed view of their progress.
This view should include:
Every section and its completion status.
Time spent on each section.
Whether a section is waiting for customer input, under review, or completed.
Any outstanding tasks or follow-up requests.
Progress should update in real time as the customer interacts with the platform.
Responses and Conversation History
The admin interface should allow internal users to inspect everything the customer has submitted, including:
The complete conversation history for each section.
All completed widgets and their submitted values.
Uploaded documents.
Voice conversation transcripts.
Structured data extracted from each interaction.
This information should be updated in real time so the team can monitor customer activity without requiring page refreshes.
Internal Actions
From the customer view, the team should be able to:
View and edit customer information.
Export all collected data for attorney review.
Send follow-up questions to the customer.
Review responses to follow-up requests.
Upload or manage the final generated documents.
View an audit trail of significant events throughout the onboarding process.
The admin interface should serve as the operational hub for the entire onboarding process, giving the internal team complete visibility into customer progress from initial invitation through final document delivery.

