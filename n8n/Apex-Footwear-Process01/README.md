# Email Trigger Configuration

## Process 1: Responsible Personnel

**Assigned Personnel:**
- Mr. Nafiz Imtiaz
- Mr. Salauddin Kader Shourav

## Current Configuration

The workflow currently uses a **Gmail Trigger** to monitor and detect incoming emails. This trigger can be replaced with a **Microsoft Outlook Trigger** to enable email monitoring through Microsoft Outlook.

## Planned Configuration

The existing Gmail Trigger will be replaced with a **Microsoft Outlook Trigger** to align the workflow with **Apex's email integration requirements**, as Microsoft Outlook is the designated email platform.

### Required Outlook Email Configuration

The following credentials and configuration details are required to establish the Outlook email integration:

| Parameter | Description |
|---|---|
| **Email Address** | Outlook email account address |
| **Email Password** | Email account password or app-specific password, if applicable |
| **Port Number** | SMTP port number |
| **Connection Type** | SSL/TLS or STARTTLS |
| **Host** | Outlook SMTP server hostname |

> **Security Note:** Email credentials and configuration details must be stored securely using environment variables or a credential management system. Do not commit sensitive information to the GitHub repository.

## Email Filtering Logic
Incoming emails will be filtered based on the sender's email domain. Only emails originating from the following four bank domains will be processed:

- `@citybankplc.com`
- `@ebl-bd.com`
- `@bankasia-bd.com`
- `@uttarabank-bd.com`

### Filtering Rules
- Emails from the four specified bank domains will be accepted and processed.
- Emails from all other domains will be ignored.

## N8N Workflow 
<img width="618" height="305" alt="Gmail-Attachment" src="https://github.com/user-attachments/assets/3c5d4d9d-087d-4090-9c48-8739cece1819" />

## Excel Population info Extracted from Attachments

<img width="667" height="69" alt="Excel-Update" src="https://github.com/user-attachments/assets/c1144da9-979b-4272-afb4-4c2d3b5acdd7" />
