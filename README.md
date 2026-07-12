AI-Powered Manufacturing Defect Reporting Workflow
#Project Overview

This project implements an end-to-end AI-powered workflow using n8n, OpenAI, JavaScript, and Gmail to automate manufacturing defect reporting.

The workflow reads production defect data from an Excel file, updates a Data Table, calculates key manufacturing KPIs, generates AI-powered management reports, sends HTML emails, and provides operational alerts through the chat interface.

#Objective

The objective of this project is to automate the manufacturing defect reporting process by:

Reading production defect data from an Excel file
Updating the latest records into an n8n Data Table
Calculating production quality KPIs
Using AI to generate executive-quality reports
Sending automated HTML email reports
Providing concise operational alerts to users
Technologies Used
n8n – Workflow Automation
OpenAI GPT Model – AI Report Generation
JavaScript – KPI Calculation
Excel (.xlsx) – Source Data
n8n Data Tables – Data Storage
Gmail API – Email Notification
Google OAuth 2.0 – Gmail Authentication
Workflow Architecture

##The workflow performs the following steps:

User initiates the workflow through the Chat Trigger.
The workflow validates the user command.
It checks whether the required Excel file exists.
The Excel file is read from disk.
Manufacturing defect records are extracted.
Existing records in the Data Table are deleted.
Latest records are inserted into the Data Table.
JavaScript calculates manufacturing KPIs.
OpenAI generates a professional HTML management report.
Gmail sends the HTML report to the configured email address.
OpenAI generates a concise operational alert.
The alert is displayed back to the user in the chat.
Key Performance Indicators (KPIs)

##The workflow calculates the following KPIs:

Total Production
Total Defects
Overall Defect Percentage
Worst Performing Machine
Highest Defect Type
Worst Performing Shift
AI Capabilities

##The workflow uses OpenAI to:

Analyze manufacturing KPIs
Generate executive-ready HTML email reports
Produce concise operational alerts
Summarize production quality insights
Workflow Components
Component	Purpose
Chat Trigger	Starts the workflow
If Node	Validates user command
Code Node	Checks file availability
Read File	Reads Excel file from disk
Extract From File	Extracts manufacturing data
Delete Row(s)	Clears old records
Insert Row	Loads latest records
JavaScript Code	Calculates KPIs
OpenAI	Generates HTML report
Gmail	Sends automated email
OpenAI	Generates operational alert
Code Node	Returns chat response
Input

##Source File

Manufacturing Defect Tracking Excel Dataset (.xlsx)

The dataset contains production information including:

Date
Shift
Machine
Product
Defect Type
Quantity Produced
Defect Count
Operator
Production Line
Downtime Minutes
Output

##The workflow generates:

Updated Manufacturing Data Table
KPI Summary
AI-generated HTML Management Report
Automated Email Notification
AI-generated Operational Alert in Chat
Project Outcome

The workflow successfully automates the complete manufacturing defect reporting process by:

Processing production data from Excel
Refreshing operational data
Computing manufacturing KPIs
Generating AI-powered business insights
Sending automated management reports
Providing real-time operational alerts

This reduces manual effort, improves reporting efficiency, and enables faster decision-making through AI-assisted analytics.

## Workflow
Chat Trigger
      │
      ▼
Validate Command
      │
      ▼
Check File Exists
      │
      ▼
Read Excel File
      │
      ▼
Extract Manufacturing Data
      ├────────────► Delete Existing Records
      └────────────► Insert Latest Records
                            │
                            ▼
                     KPI Calculation
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
      AI HTML Report          AI Chat Alert
                 │                     │
                 ▼                     ▼
             Gmail Email        Chat Response
##Conclusion

This project demonstrates the practical integration of workflow automation, artificial intelligence, and manufacturing analytics. By combining n8n, JavaScript, OpenAI, and Gmail, the solution delivers an automated reporting pipeline that transforms raw production data into actionable insights with minimal manual intervention.

Developed By:
Kiran Kumar Karamala