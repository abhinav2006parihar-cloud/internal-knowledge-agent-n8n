# Internal Knowledge Agent

## Overview
An n8n-based Internal Knowledge Agent that helps employees ask questions about company information and receive concise answers from an internal knowledge source.

## Objective
Build a simple and secure AI-powered knowledge system for:
- Document processing
- Knowledge management
- Employee question answering
- Source referencing
- Unknown information handling
- Follow-up questions

## Architecture

### Workflow 1 — Document Upload & Knowledge Base
Manual Trigger
→ Read File from Disk
→ Extract from File
→ Information Extractor
→ Knowledge Base

### Workflow 2 — Knowledge Search & Q&A
Chat Message
→ AI Agent
→ Groq Chat Model
→ Simple Memory
→ Answer

## Technology
- n8n
- Groq Chat Model
- Local PDF documents
- n8n Data Table
- Simple Memory

## Features
- Natural-language questions
- Internal knowledge-based answers
- Source document reference
- Unknown-question handling
- Follow-up conversation
- Local document processing
- Low-cost/free implementation

## Sample Knowledge
Employee Handbook:
- Working hours: 9:00 AM–6:00 PM, Monday–Friday
- Paid leave: 18 days/year
- Work from home: Up to 2 days/week with manager approval
- Notice period: 30 days
- Business expenses: Submit within 30 days with valid receipts

## Example
Question:
"What is the work from home policy?"

Answer:
"Employees can work from home up to 2 days per week with manager approval.
Source: Employee Handbook."

## Unknown Information
If information is unavailable, the agent responds:
"I couldn't find this information in the available company documents."

## Security
The implementation uses local document processing and avoids unnecessary external storage services. API usage is kept minimal.

## Project Files
- WF-01_Document_Upload_Knowledge_Base.json
- WF-02_Knowledge_Search_QA.json
- Internal_Knowledge_Agent_Report.docx
- Employee Handbook.pdf

## Learning Outcome
This project demonstrates document processing, knowledge management, AI question answering, prompt engineering, context management, and the basic principles of retrieval-augmented knowledge systems.
