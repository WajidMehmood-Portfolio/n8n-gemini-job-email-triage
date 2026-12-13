
Automated Job Application & Interview Email Triage (n8n + Gemini)


Overview

This project is an automated email classification and response workflow built using n8n and Google Gemini. It monitors incoming Gmail messages, categorizes them based on recruitment intent, automatically clears routine application confirmations, and drafts AI-assisted replies for high-priority interview or assessment requests.

The Problem

Managing a high volume of job-search emails manually creates several bottlenecks:
• Inbox Clutter: Automated "Thank you for applying" receipts crowd the inbox, burying critical messages.
• Delayed Responses: Important interview invitations or technical test requests can easily get missed or delayed while sorting through routine updates.
• Repetitive Drafting: Writing initial responses to recruiters and scheduling coordinators takes unnecessary time and mental energy.

What I Developed

I built an intelligent, event-driven workflow in n8n powered by the Google Gemini Chat Model to automatically triage and act on incoming emails.

How the Workflow Works

1. Email Ingestion (Gmail Trigger): Listens for new incoming emails in real time and passes the message data into the workflow.
2. AI Classification (Text Classifier + Google Gemini Chat Model): Analyzes the email content and routes it into one of three distinct categories:
	• Interview_or_Te... (Interviews & Assessments): High-priority emails requiring action.
	• Job_Applicatio... (Application Confirmations): Standard automated acknowledgments.
	• Other_or_G... (General/Other): Unrelated emails left untouched for normal inbox review.
3. Automated Action Routing:
	• For Interviews/Tests: Sends the email context to a Gemini AI Model (Message a model) to generate a tailored response, then saves it directly in Gmail via the Create a draft node—ready for human review before sending.
	• For Standard Applications: Automatically triggers the Mark a message as read node in Gmail to keep the inbox clean without losing the record.

Tech Stack

• Workflow Automation: n8n
• AI / LLM: Google Gemini Chat Model
• Email Integration: Gmail API (Trigger, Drafts, Message Management)

Key Benefits

• Zero Missed Opportunities: Interview and test invitations are immediately flagged with a ready-to-review draft.
• Inbox Zero Maintenance: Routine application receipts are automatically marked as read.
• Human-in-the-Loop Safety: Replies are saved as drafts rather than sent automatically, ensuring full control over outgoing communication.
