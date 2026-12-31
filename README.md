# AI-Based Customer Support Chatbot

## 1. Project Overview

This project is an AI-based customer support automation workflow built using **n8n, OpenAI GPT-4o-mini, Google Sheets, Gmail, and JavaScript**.

The main purpose of this project is to automate the initial customer support process by analyzing customer queries, generating AI-based responses, categorizing support requests, and notifying human support when a query is marked as urgent.

## 2. Problem Statement

Businesses often receive multiple customer support requests related to billing, technical issues, delivery problems, and general inquiries.

Manually reviewing every request, preparing responses, identifying urgent complaints, and maintaining support records can be time-consuming.

### Our Solution

To address this problem, I developed an AI-based customer support workflow using n8n and OpenAI.

The workflow receives customer queries through a webhook, analyzes them using AI, generates a response, classifies their priority, and stores the support ticket in Google Sheets.

If a query is classified as Urgent, the workflow sends an email notification to human support. For Normal queries, it sends the AI-generated response to the customer through Gmail.

The objective is to reduce repetitive manual work and make the initial customer support process more organized and efficient.

## 3. Technologies Used

- **n8n:** Workflow automation
- **OpenAI GPT-4o-mini:** AI-based query analysis and response generation
- **JavaScript:** Parsing AI-generated JSON responses
- **Google Sheets:** Storing customer support tickets
- **Gmail:** Sending customer replies and urgent support notifications
- **Webhook:** Receiving customer queries
- **Postman:** Testing webhook requests

## 4. Workflow Architecture

The workflow is designed with the following sequence:

Webhook → Edit Fields → OpenAI → Code (JavaScript) → Google Sheets → IF Condition

The IF Condition routes requests based on priority:

- **True (Urgent):** Notify Human Support through Gmail.
- **False (Normal):** Send Customer Support Reply through Gmail.

## Workflow Screenshot

The following screenshot shows the n8n workflow structure and connected automation nodes.

Add your workflow screenshot here:

`customersupport.png`

### Workflow Explanation

1. **Customer Query Webhook:** Receives customer details such as name, email, and query.
2. **Normalize Customer Query:** Organizes incoming customer information into structured fields.
3. **AI Customer Support Assistant:** Analyzes the customer's query and generates a response with priority and category.
4. **Parse AI Response:** Uses JavaScript to parse the AI-generated JSON response.
5. **Save Customer Support Ticket:** Stores customer details, AI response, priority, and category in Google Sheets.
6. **Check Query Priority:** Checks whether the query is classified as Urgent or Normal.
7. **Notify Human Support:** Sends an email notification to the support team for urgent queries.
8. **Send Customer Support Reply:** Sends the AI-generated response to the customer for normal queries.

## 5. Query Classification

The AI model classifies customer support requests into the following categories:

### Priority

- **Urgent:** Queries involving urgent issues or complaints that require human attention.
- **Normal:** General queries that can receive an initial AI-generated response.

### Query Categories

- **Billing:** Payment and billing-related questions.
- **Technical:** Technical issues or troubleshooting requests.
- **General:** General customer inquiries.
- **Other:** Queries that do not fit into the above categories.

The AI also generates a response to help address the customer's query.

## 6. Testing and Validation

The workflow was tested using sample customer queries through Postman and n8n Cloud.

The following components were configured and tested:

- Webhook-based customer query collection
- AI-based response generation
- Priority and category classification
- JavaScript JSON parsing
- Google Sheets ticket storage
- Gmail integration for support communication
- Conditional routing for urgent and normal queries

Sample requests were used to check the workflow execution.

## 7. Project Status

The workflow has been configured in n8n Cloud and tested using sample requests.

It is a practical portfolio project and has not been deployed as an active production customer support system.

## 8. Key Learning Outcomes

Through this project, I gained practical experience with:

- Building AI-powered automation workflows using n8n
- Integrating OpenAI models into customer support workflows
- Working with webhooks and structured JSON data
- Writing JavaScript in n8n Code Nodes
- Connecting Google Sheets and Gmail
- Implementing conditional logic and priority-based routing
- Testing webhook integrations using Postman

## Author

**AI-Based Customer Support Chatbot**

Built as a practical project to explore AI-powered customer support automation using n8n and OpenAI.
