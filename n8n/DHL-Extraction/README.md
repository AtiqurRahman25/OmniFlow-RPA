
# 🤖Intelligent Invoice Information Extraction<br>Using Self-Hosted n8n

## 1. Email Trigger Configuration
> [!NOTE]
> 📝The workflow uses a **Gmail Trigger** to monitor incoming emails.

> It processes only emails that meet the predefined filtering conditions based on their subject and body content.

### 📧 Email Filtering Conditions

> [!WARNING]
> The email subject and body must meet the predefined filtering conditions to be considered for processing.
>
> **Example:** Emails containing **"DHL Challan/Invoice Information"** in the subject will be selected for processing.
>
> Emails that do not match the predefined conditions will be automatically ignored by the workflow.

## 2. PDF Attachment Processing

Once an email meets the filtering conditions:

1. The workflow will identify the PDF attachment.
2. The PDF file will be downloaded and stored in the designated local folder.
3. The stored PDF will be passed to the LLM for information extraction.

## 3. Information Extraction

The LLM will analyze the PDF document and extract the following four key information fields:

| # | Field Name | Description |
|---|---|---|
| 1 | Challan No | Unique challan/reference number |
| 2 | Date | Challan or invoice date |
| 3 | Total Challan Amount | Total amount mentioned in the challan |
| 4 | DHL TDS Amount | Total TDS amount applicable to DHL |

<img width="220" height="208" alt="fuzzy-challan-no" src="https://github.com/user-attachments/assets/a71f1e49-f891-4e43-9fa6-70ff43807f91" />
<img width="235" height="53" alt="fuzzy-date" src="https://github.com/user-attachments/assets/3900a5bb-feff-4e1d-bdf6-f4bef0960108" />
<img width="592" height="112" alt="fuzzy-total-amount" src="https://github.com/user-attachments/assets/713361cb-6222-441f-aa42-1321f199b761" />
<img width="248" height="38" alt="fuzzy-DHL-tds" src="https://github.com/user-attachments/assets/1e9b6e09-9d22-45ed-8733-80188d95ea55" />

## 4. Document Quality & Confidence Scoring

The PDF document may contain scanned images that are fuzzy, blurry, or unclear. This may affect the accuracy of information extraction.

To address this issue, the workflow will include an **LLM Confidence Score** for the extracted information.

### Confidence Score
- The LLM will evaluate how confident it is about the extracted information.
- A confidence score will indicate the reliability of the extracted data.
- Low-confidence results may indicate unclear images, poor document quality, or ambiguous information.
- Results with low confidence should be flagged for manual verification.

### Expected Output

The extraction process will produce the following information:

| Field | Extracted Value |
|---|---|
| Challan No | Extracted Challan Number |
| Date | Extracted Date |
| Total Challan Amount | Extracted Amount |
| DHL TDS Amount | Extracted TDS Amount |
| LLM Confidence Score | Confidence Score |

**Note:** Confidence scores represent the LLM's estimated certainty, not a guarantee of extraction accuracy.

TAD: https://atiqurrahman25.github.io/OmniFlow-RPA/n8n/DHL-Extraction/dhl-TAD.html

## 5. Process Flow

1. Gmail Trigger monitors incoming emails.
2. Email subject and body are checked against predefined conditions.
3. Non-matching emails are ignored.
4. Matching emails are checked for PDF attachments.
5. PDF attachments are downloaded and stored in the local folder.
6. The LLM analyzes the PDF document.
7. Four required information fields are extracted.
8. An LLM confidence score is generated.
9. Low-confidence results are flagged for manual verification.

<img width="872" height="449" alt="n8n-workflow" src="https://github.com/user-attachments/assets/eb7f3223-1621-4a14-a25a-fd5d642b474f" />
<img width="414" height="129" alt="ExecutionTime" src="https://github.com/user-attachments/assets/4af3f077-717c-400f-a73c-54a5bcbb6baf" />
<img width="368" height="157" alt="Output" src="https://github.com/user-attachments/assets/4760590b-881c-4a8e-a036-bc584d88859f" />


