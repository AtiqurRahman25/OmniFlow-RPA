
# 🤖 Intelligent Invoice Information Extraction<br>Using Self-Hosted n8n

## 1. Email Trigger Configuration

> [!NOTE]
> The workflow uses a **Gmail** Trigger to monitor incoming emails, which can alternatively be replaced with a **Microsoft Outlook** Trigger for integration with Outlook.

The Gmail Trigger processes only emails that meet the predefined filtering conditions based on their subject and body content.

### 📧 Email Filtering Conditions

> [!WARNING]
> Only emails that match the predefined filtering conditions will be considered for processing.
>
> **Example:** Emails containing **"DHL Challan/Invoice Information"** in the subject will be selected for processing.
>
> Emails that do not match the predefined conditions will be automatically ignored by the workflow.

## 2. PDF Attachment Processing

Once an email meets the filtering conditions, the workflow performs the following steps:

1. Identifies the PDF attachment in the email.
2. Downloads the PDF file and stores it in the designated local folder.
3. Passes the stored PDF to the LLM for information extraction.

> [!IMPORTANT]
> The workflow requires a valid PDF attachment to proceed with the information extraction process.

## 3. Information Extraction

The LLM analyzes the PDF document and extracts the following four key information fields:

| # | Field Name | Description |
|---|---|---|
| 1 | Challan No | Unique challan/reference number |
| 2 | Date | Challan or invoice date |
| 3 | Total Challan Amount | Total amount mentioned in the challan |
| 4 | DHL TDS Amount | Total TDS amount applicable to DHL |

### Extracted Information Reference

The following images illustrate the information fields that the LLM is expected to identify and extract from the PDF document.

<img width="220" height="208" alt="Challan Number" src="https://github.com/user-attachments/assets/a71f1e49-f891-4e43-9fa6-70ff43807f91" />
<img width="235" height="53" alt="Date" src="https://github.com/user-attachments/assets/3900a5bb-feff-4e1d-bdf6-f4bef0960108" />
<img width="592" height="112" alt="Total Challan Amount" src="https://github.com/user-attachments/assets/713361cb-6222-441f-aa42-1321f199b761" />
<img width="248" height="38" alt="DHL TDS Amount" src="https://github.com/user-attachments/assets/1e9b6e09-9d22-45ed-8733-80188d95ea55" />

## 4. Document Quality & Confidence Scoring

PDF documents may contain scanned images that are fuzzy, blurry, or unclear, potentially affecting the accuracy of information extraction.

To address this challenge, the workflow incorporates an **LLM Confidence Score** to indicate the model's estimated certainty regarding the extracted information.

### Confidence Score Evaluation

- The LLM evaluates its confidence in the extracted information.
- A confidence score indicates the model's estimated reliability for the extracted data.
- Low-confidence results may indicate unclear images, poor document quality, or ambiguous information.
- Results with low confidence should be flagged for manual verification.

### Expected Output

The extraction process produces the following information:

| Field | Extracted Value |
|---|---|
| Challan No | Extracted Challan Number |
| Date | Extracted Date |
| Total Challan Amount | Extracted Amount |
| DHL TDS Amount | Extracted TDS Amount |
| LLM Confidence Score | Estimated Confidence Score |

> [!CAUTION]
> The confidence score represents the LLM's estimated certainty, not a guarantee of extraction accuracy. Extracted information should be manually verified when necessary, particularly when confidence is low.

### Technical Architecture Document (TAD)

For more details about the technical architecture and workflow design, refer to the Technical Architecture Document:

**TAD:** [View Technical Architecture Document](https://atiqurrahman25.github.io/OmniFlow-RPA/n8n/DHL-Extraction/dhl-TAD.html)

## 5. Process Flow

The complete workflow follows these steps:

1. **Email Monitoring:** Gmail Trigger monitors incoming emails.
2. **Email Filtering:** Email subjects and body content are checked against predefined conditions.
3. **Email Validation:** Non-matching emails are automatically ignored.
4. **Attachment Detection:** Matching emails are checked for PDF attachments.
5. **PDF Download:** PDF attachments are downloaded and stored in the designated local folder.
6. **Document Analysis:** The LLM analyzes the PDF document.
7. **Information Extraction:** Four required information fields are extracted.
8. **Confidence Scoring:** An LLM confidence score is generated for the extracted information.
9. **Manual Verification:** Low-confidence results are flagged for manual verification.

### Workflow Overview

<img width="872" height="449" alt="n8n Workflow" src="https://github.com/user-attachments/assets/eb7f3223-1621-4a14-a25a-fd5d642b474f" />

### Execution Time

<img width="414" height="129" alt="Workflow Execution Time" src="https://github.com/user-attachments/assets/4af3f077-717c-400f-a73c-54a5bcbb6baf" />

### Extraction Output

<img width="368" height="157" alt="Information Extraction Output" src="https://github.com/user-attachments/assets/4760590b-881c-4a8e-a036-bc584d88859f" />

## 6. Automation Efficiency & Time Savings

The automated workflow significantly reduces the time required for invoice information extraction compared to the previous manual process.

- **Automated Processing Time:** The workflow successfully completes execution within **1 minute 13 seconds to 1 minute 50 seconds**.
- **Previous Manual Process:** The responsible person had to manually review the PDF documents and extract the required information, which took considerably more time.
- **Improved Efficiency:** Automating the extraction process reduces manual effort, minimizes repetitive tasks, and improves overall processing efficiency.

> [!IMPORTANT]
> The automated workflow completes the extraction process in approximately **1–2 minutes**, significantly reducing the manual workload and processing time.
