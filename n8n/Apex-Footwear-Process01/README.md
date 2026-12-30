# Email Trigger Configuration

## 1. Responsible Personnel

**Assigned Personnel:**
- Mr. Nafiz Imtiaz
- Mr. Salauddin Kader Shourav

## 2. Current Configuration

The workflow currently uses a **Gmail Trigger** to monitor and detect incoming emails. This trigger can be replaced with a **Microsoft Outlook Trigger** to enable email monitoring through Microsoft Outlook.

> [!INFO]
> The current implementation uses Gmail for email monitoring. The trigger configuration is designed to accommodate Microsoft Outlook integration.

## 3. Planned Configuration

The existing Gmail Trigger will be replaced with a **Microsoft Outlook Trigger** to align the workflow with **Apex's email integration requirements**, as Microsoft Outlook is the designated email platform.

### 3.1 Required Outlook Email Configuration

The following credentials and configuration details are required to establish the Outlook email integration:

| Parameter | Description |
|---|---|
| **Email Address** | Outlook email account address |
| **Email Password** | Email account password or app-specific password, if applicable |
| **Port Number** | SMTP port number |
| **Connection Type** | SSL/TLS or STARTTLS |
| **Host** | Outlook SMTP server hostname |

> [!IMPORTANT]
> Ensure that all required email configuration details are collected and verified before implementing the Outlook integration.

> [!WARNING]
> Email credentials and other sensitive configuration details must never be committed to the GitHub repository. Store them securely using environment variables or a dedicated credential management system.

## 4. Email Filtering Logic

Incoming emails will be filtered based on the sender's email domain. Only emails originating from the following four designated bank domains will be processed:

- `@citybankplc.com`
- `@ebl-bd.com`
- `@bankasia-bd.com`
- `@uttarabank-bd.com`

### 4.1 Filtering Rules

- Emails originating from the four specified bank domains will be **accepted and processed**.
- Emails originating from all other domains will be **rejected or ignored**.
- The sender's email domain will be validated before an email proceeds to the subsequent workflow steps.

> [!NOTE]
> Domain validation should be performed against the sender's actual email address to ensure that only authorized bank domains are accepted.

> [!IMPORTANT]
> Any changes to the approved bank domain list must be reviewed and authorized before updating the email filtering configuration.

## 5. Expected Workflow Behavior

1. Monitor incoming emails through the configured email trigger.
2. Retrieve the sender's email address.
3. Validate the sender's domain against the approved bank domain list.
4. Process emails that match the approved domains.
5. Ignore emails that do not match the approved domains.
6. Pass accepted emails to the subsequent workflow processes.

## N8N Workflow 
<img width="618" height="305" alt="Gmail-Attachment" src="https://github.com/user-attachments/assets/3c5d4d9d-087d-4090-9c48-8739cece1819" />

## Excel Population info Extracted from Attachments

<img width="667" height="69" alt="Excel-Update" src="https://github.com/user-attachments/assets/c1144da9-979b-4272-afb4-4c2d3b5acdd7" />
