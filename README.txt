Email Triage Automation with LLM Integration
Overview

This project demonstrates how to transform a manual email classification process into an intelligent automation using UiPath and a Large Language Model (LLM).
The workflow reads customer emails from Outlook, saves their attachments, and uses an LLM to classify and suggest actions based on the content.
It simulates an agentic automation by letting the LLM decide the category and next action dynamically, with special handling for customer complaints that require urgent follow-up.

Business Context

The fictional company Pacífico Seguros (based in Costa Rica) receives dozens of customer emails daily regarding policy renewals, complaints, and change requests.
Currently, staff manually review and categorize each email, which causes delays and bottlenecks.

This automation eliminates most manual intervention, allowing the system to adapt to different email contents and suggest appropriate next steps.
If the detected category contains the word "complaint" (case-insensitive), the bot sends an urgent email instructing to call the customer within 24 hours.
For all other categories, it sends a standard email instructing to call the customer when possible.

Architecture
Dispatcher

Reads emails from the Outlook folder defined in the FusionHit_MailFolder asset.

Saves attachments to the path from FusionHit_AttachmentsPath.

Pushes each email as a Queue Item in Orchestrator (FusionHit_QueueName) with From, Subject, Body, and attachment paths.

Performer

Retrieves items from the queue.

Sends email content to the LLM via UiPath Integration Service using the OpenAI Connector.

Receives a JSON response with:

category (Renewal, Complaint, Change Request, Other)

action (next step suggestion)

confidence (model confidence score)

response_text (human-readable explanation)

Executes follow-up action:

If category contains "complaint" → Send an urgent follow-up email including the original email’s subject, instructing to call the customer within 24 hours.

Else → Send a standard follow-up email including the original email’s subject, instructing to call the customer when possible.

Moves emails to FusionHit_MailFolderProcessed or FusionHit_MailFolderErrors as appropriate.

Setup Instructions
Prerequisites

UiPath Studio (Modern Design).

Outlook Desktop (classic, not “New Outlook”) installed and connected to the mailbox.

Access to UiPath Orchestrator.

OpenAI API Key (or Azure OpenAI Key) stored securely in UiPath Orchestrator or via Integration Service.

Assets in Orchestrator
Asset Name	Type	Description
FusionHit_QueueName	Text	Name of the queue to store email items.
FusionHit_AttachmentsPath	Text	Local or network path for saving email attachments.
FusionHit_MailFolder	Text	Outlook folder to read emails from (e.g., Inbox\Tech9Demo).
FusionHit_MailFolderErrors	Text	Folder for moving emails that failed processing.
FusionHit_MailFolderProcessed	Text	Folder for moving successfully processed emails.
FusionHit_OutlookAccount	Text	Email account to use in Outlook. Leave blank for default.
Integration Service Configuration

Go to UiPath Automation Cloud → Integration Service.

Search for and configure the OpenAI connector.

Provide:

API Key from OpenAI or Azure OpenAI.

Optional: Organization ID (for OpenAI).

Save the connection and ensure its status is Connected.

The connection will now be available in UiPath Studio under Integration Service activities.

Configuration Steps

Clone the repository.

Create all listed assets in Orchestrator.

Configure and connect the OpenAI Connector in Integration Service.

Ensure the Outlook folder structure matches the asset values.

Place sample attachments in the TestData\Attachments folder for testing.

Run Dispatcher to populate the queue.

Run Performer to process and classify the emails.

Design Decisions
REFramework

Chosen for scalability, transaction-based processing, and easy error handling.

LLM Integration via Integration Service

Uses UiPath’s OpenAI Connector instead of manual HTTP requests.
This makes it easy to swap models or providers without code changes.

Agent Simulation

The LLM not only classifies but also suggests an action plan in structured JSON, acting like an autonomous decision agent.
We added rule-based post-processing so that all complaints trigger a predefined urgent follow-up workflow.

Dispatcher/Performer Separation

Dispatcher → Data ingestion.

Performer → Decision-making and execution.

Use of Assets

All configuration is stored in Orchestrator Assets for flexibility without modifying workflows.

Test Data

Includes 5 sample emails and attachments for safe testing under email account: 
gilbertomoraquiros@outlook.com
Gilbertoyklari!

Orchestrator and assets are set under https://cloud.uipath.com/testioxiashj/DefaultTenant/orchestrator_/?tid=2238849&fid=7013035 with login
gilbertomoraquiros@outlook.com
Gilbertoyklari!1 

Orchestrator include a Service Integration with a working API Key from OpenAI. Will be deleted after the testing.
