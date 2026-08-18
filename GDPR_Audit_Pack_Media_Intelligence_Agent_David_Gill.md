# GDPR Peer Audit: Media Intelligence Agent

**Auditor:** David Gill  
**System owner and builder:** Ioanna Renta  
**Audit basis:** Data-processing brief supplied by Ioanna Renta  
**Date:** August 2026  
**Status:** Independent peer audit, pending debrief

## Personal Data and Role Map

### Personal Data Summary

| Data category | Source | Purpose(s) | Crosses EU border? | Special category? |
|---|---|---|---|---|
| Users’ email addresses | Submitted through the web interface | Deliver requested reports by email | Yes, processed through Gmail or Google Workspace infrastructure | No |
| Names, job titles and professional information about identifiable people | Tavily, NewsAPI, Guardian API, Wikipedia, Wayback Machine, RSS feeds and GDELT | Provide evidence for competitive analysis of media organisations | Yes, where content is processed by OpenAI or stored in Notion | Normally no, but context may reveal sensitive information |
| Statements and quotations attributed to identifiable people | Public web and news sources | Support and explain report findings | Yes, where processed by OpenAI or stored through US-based services | Potentially, if they reveal political opinions or other Article 9 data |
| Personal information contained in generated reports | Retrieved source material and AI-generated analysis | Present the evidence and conclusions to the user | Yes, where reports are stored in Notion or delivered through Gmail | Potentially, if sensitive information is reproduced or inferred |
| Workflow and delivery logs | n8n, Render and connected services | Operate, monitor and troubleshoot the workflow | Cannot determine from the brief | Potentially, depending on the information retained |

### Role Map

| Entity | Role | Processing activity | DPA needed? |
|---|---|---|---|
| Client | No separate client identified | The prototype appears to be operated by its builder rather than for a separate client | N/A |
| Ioanna Renta | Controller and system builder | Determines the purposes and means of processing personal data | N/A |
| OpenAI | Processor, subject to contractual confirmation | Processes queries, retrieved content and generated report text | Yes |
| n8n | Processor | Orchestrates the workflow and may retain execution data | Yes |
| Gmail or Google Workspace | Processor | Processes email addresses and delivers reports | Yes |
| Notion | Processor | Stores generated reports that may contain personal data | Yes |
| Render | Processor | Hosts the FastAPI backend and may process server logs | Yes |
| Tavily, NewsAPI and Guardian API | Processors or independent controllers, to be confirmed | Retrieve public web and news content | Confirm from contractual terms |
| Pinecone | Potential processor | Stores and retrieves the RAG corpus; relevant only if personal data enters the corpus | Yes, if personal data is processed |

### International Transfers

| Transfer | Required mechanism | Evidence in brief |
|---|---|---|
| Personal data processed by OpenAI in the US | EU-US Data Privacy Framework adequacy decision, if applicable to the service, or Standard Contractual Clauses with a Transfer Impact Assessment | Not confirmed |
| Reports stored in Notion’s US-based infrastructure | Applicable adequacy arrangement or Standard Contractual Clauses | Not confirmed |
| Email addresses and reports processed through Gmail or Google Workspace | Applicable adequacy arrangement or Standard Contractual Clauses | Not confirmed |
| Personal data processed through n8n | Depends on whether the deployment is EU-hosted or uses non-EU infrastructure | Hosting configuration not confirmed |
| Data processed by Tavily and NewsAPI | Depends on processing location and vendor role | Location and safeguards not confirmed |
| FastAPI processing through Render | No international mechanism indicated if processing remains in Frankfurt | Brief identifies Frankfurt hosting |

## Clarifying Questions Log

| Question | Why it matters | Provisional assumption |
|---|---|---|
| What retention periods and deletion processes apply to email addresses, retrieved content, generated reports and workflow logs? | GDPR storage limitation requires personal data to be retained only as long as necessary. | No documented retention schedule or automated deletion process is currently in place. |
| Can reports contain or infer political opinions or other Article 9 data about identifiable people, and are any controls used to detect or minimise it? | Special-category processing requires both an Article 6 lawful basis and an applicable Article 9 condition. | Sensitive information may appear unexpectedly, and no specific detection control or Article 9 condition has been confirmed. |
| Where is the n8n instance hosted, and what personal data is retained in its execution history? | This affects international-transfer compliance, data minimisation, retention and data-subject rights. | The hosting location and execution-log settings are unconfirmed. |
| Have DPAs and international-transfer safeguards been established with every vendor processing personal data? | Controllers must have appropriate processor contracts and lawful safeguards for transfers outside the EU/EEA. | Vendor roles, DPAs, adequacy coverage, SCCs and any Transfer Impact Assessments remain unconfirmed. |
| Does the web interface use analytics cookies, tracking pixels or other non-essential tracking? | Non-essential tracking may require prior consent under ePrivacy rules. | No tracking is assumed, but this must be verified before deployment. |

## Audit Report

### 1. System Summary

The Media Intelligence Agent is an educational prototype that compares media outlets and produces competitive-intelligence reports. A user submits an outlet and email address; the workflow retrieves public information, analyses the outlet and competitors, and emails the report. It processes email addresses plus names, professional information and attributed statements from public sources. Political opinions or other Article 9 data may also appear or be inferred.

### 2. Data and Role Map

Ioanna is the controller. OpenAI, n8n, Gmail or Google Workspace, Notion and Render appear to be processors, while the content APIs’ roles require confirmation. Personal data may cross the EU/EEA border through US-based services, but the applicable safeguards are not evidenced.

### 3. Compliance Findings

**Finding 1: Lawful basis and special-category data**  
**Severity:** Significant  
**Description:** Contract is a plausible lawful basis for using an email address to deliver a requested report. Legitimate interests may support analysing and reporting limited professional information from public sources, but no documented Legitimate Interests Assessment is confirmed. Political opinions or other Article 9 data may also appear or be inferred, and no applicable Article 9 condition has been established.  
**Recommended action:** Document the lawful basis for each purpose, complete a Legitimate Interests Assessment, and introduce controls to detect and minimise special-category data. Obtain legal advice if Article 9 processing cannot be reliably excluded.  
**Escalation needed:** Yes, to a privacy professional or legal counsel before wider deployment.

**Finding 2: Retention, transparency and data-subject rights**  
**Severity:** Significant  
**Description:** Retention and deletion rules are not confirmed for email addresses, reports or workflow logs. The brief also does not demonstrate that users receive a GDPR privacy notice or that personal data can be located, corrected and erased across connected services within required deadlines.  
**Recommended action:** Define and enforce a retention schedule, provide an AI-aware privacy notice, and test procedures for access, rectification, erasure and objection across every service.  
**Escalation needed:** No. Legal review of the privacy notice is advisable.

**Finding 3: Vendor agreements and international transfers**  
**Severity:** Significant  
**Description:** Several vendors appear to process personal data, but their legal roles, DPAs, processing locations and transfer safeguards are not confirmed. This includes US-based processing through OpenAI, Notion and Gmail or Google Workspace, with other vendor locations still unclear.  
**Recommended action:** Confirm every vendor’s role and location, establish Article 28 DPAs with processors, and document an applicable adequacy arrangement or Standard Contractual Clauses and Transfer Impact Assessment for each relevant non-EU transfer.  
**Escalation needed:** Yes, to a privacy or legal reviewer before wider deployment.

**Finding 4: DPIA not confirmed**  
**Severity:** Significant  
**Description:** The system combines multiple datasets and uses innovative autonomous AI processing, meeting at least two EDPB screening criteria. Special-category data may also appear or be inferred, while the processing scale remains unknown. The available information does not confirm that a DPIA has been completed.  
**Recommended action:** Complete and document a DPIA before wider deployment, covering dataset combination, autonomous analysis, potentially sensitive information, inaccurate conclusions, vendor sharing and data-subject rights. If Ioanna concludes that a DPIA is unnecessary, she should document the screening and justification.  
**Escalation needed:** Yes, to a qualified privacy professional or DPO.

### 4. Specific GDPR Obligations Checklist

| Obligation | Assessment | Note |
|---|---|---|
| Lawful basis identified for each processing purpose | Gap identified | No documented assessment or LIA is confirmed. |
| Purpose limitation respected | Cannot determine from brief | Controls against incompatible reuse are not described. |
| Data minimisation | Gap identified | No confirmed controls minimise personal or Article 9 data. |
| Controller and processor roles mapped and DPAs in place | Cannot determine from brief | Roles and contracts are not evidenced. |
| International-transfer mechanism documented | Cannot determine from brief | Adequacy coverage, SCCs and TIAs are unconfirmed. |
| DPIA conducted if required | Cannot determine from brief | No DPIA or documented screening decision is provided. |
| Article 22 safeguard in place if automated decisions affect people | Appears met | No legally significant decisions about individuals are made. |
| Privacy notice covers AI processing | Cannot determine from brief | No privacy notice is provided. |
| Data-subject rights can be operationalised within deadlines | Cannot determine from brief | No tested rights-handling procedure is described. |

### 5. Overall Recommendation

**Proceed with conditions.** Controlled educational testing may continue, but the system should not move to wider deployment until Ioanna has documented the lawful basis for each processing purpose, completed a Legitimate Interests Assessment, screened for the need for a DPIA, confirmed vendor roles and DPAs, and established lawful international-transfer safeguards. She should also define retention periods, minimise unexpected special-category data, provide an AI-aware privacy notice and implement a practical data-subject rights procedure. If special-category processing cannot be excluded or supported by an applicable Article 9 condition, the relevant processing must not proceed without legal review and additional controls.

### 6. What This Report Is Not

This report is an educational peer audit based on the information available to the auditor. It is not a legal opinion, a formal Data Protection Impact Assessment or a certification of GDPR compliance. Ioanna should obtain appropriate legal or professional privacy review before relying on this assessment for wider deployment.

## Debrief Record

**Status:** A debrief was proposed but could not be completed within the submission period.

### Lawful Basis Comparison

Not completed. The auditors’ conclusions were not directly compared.

### DPIA Conclusion Comparison

Not completed. Any agreement or disagreement remains unconfirmed.

### Gap Comparison

The two audits’ findings were not jointly compared.

### Joint Closing Note

A joint closing note could not be produced without the debrief. This limitation is recorded rather than presenting conclusions as jointly agreed.