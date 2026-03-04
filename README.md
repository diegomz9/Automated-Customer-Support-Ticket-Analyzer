# Automated-Customer-Support-Ticket-Analyzer
### Built with SAP Generative AI Hub · Prompt Engineering · Orchestration
Enterprise AI workflow that automatically classifies, prioritizes, and routes customer support emails returning structured JSON ready for any CRM or ticketing system.



## Project Overview

**XYZCompany** receives thousands of support emails daily. Manual triage causes delays, inconsistent prioritization, and high agent workload.

This project solves that with a governed, reusable AI workflow built entirely inside **SAP Generative AI Hub**.



## Features

| Feature | Details |
|---|---|
| **Urgency Classification** | low , medium , high |
| **Sentiment Classification** | positive , neutral , negative |
| **Category** | 10 business categories (see below) |
| **Recommended Action** | 5 routing actions for automated workflow |
| **Data Masking** | Pseudonymizes personal info before sending to LLM |
| **Content Filtering** | Input / Output safety with Azure Content Safety |
| **Model Agnostic** | Works with any model available in SAP AI Core |
| **Prompt Versioning** | Template registered in SAP Prompt Registry |


## Output Schema

Every email returns a clean, consistent JSON object. See Test Cases & Results. 


### Category Options
`order_tracking` · `return_request` · `payment_issue` · `product_inquiry` · `delivery_delay` · `refund_request` · `technical_issue` · `billing_dispute` · `general_inquiry` · `escalation_needed`

### Recommended Action Options
`auto_reply_info` · `route_to_agent` · `escalate_to_supervisor` · `trigger_refund` · `schedule_callback`



## Test Cases & Results

### Test 1 — Billing Dispute (High Urgency)

<img width="588" height="681" alt="image" src="https://github.com/user-attachments/assets/1e1a6a4f-07cd-45ed-9afe-86d6e276d43e" />

```json
{
  "urgency": "high",
  "sentiment": "negative",
  "categories": ["billing_dispute", "escalation_needed"],
  "recommended_action": "escalate_to_supervisor"
}
```

---

### Test 2 — Product Defect (Medium Urgency)
<img width="577" height="627" alt="image" src="https://github.com/user-attachments/assets/6ba797f7-75a8-480c-807a-dd6d025b4474" />


```json
{
  "urgency": "medium",
  "sentiment": "negative",
  "categories": ["technical_issue", "product_inquiry"],
  "recommended_action": "route_to_agent"
}
```

---

### Test 3 — Positive Feedback with Upsell Opportunity (Low Urgency)
<img width="578" height="717" alt="image" src="https://github.com/user-attachments/assets/f101087d-8db6-4a10-b26e-28c1de41bff3" />


```json
{
  "urgency": "low",
  "sentiment": "positive",
  "categories": ["product_inquiry", "general_inquiry"],
  "recommended_action": "auto_reply_info"
}
```

---

### Test 4 — Vague / Ambiguous Message (Edge Case)
<img width="600" height="588" alt="image" src="https://github.com/user-attachments/assets/2d1591fa-7f03-4b76-8228-ed503b91c976" />


```json
{
  "urgency": "medium",
  "sentiment": "negative",
  "categories": ["product_inquiry", "technical_issue"],
  "recommended_action": "route_to_agent"
}
```

The model correctly handles ambiguity . Route_to_agent when context is insufficient.

---

## Implementation Steps

### Phase 1 - Prompt Engineering 
- Using SAP AI Launchpad - Generative AI Hub - Prompt Editor
- Defined a structured system prompt with strict output constraints (User-System Roles):
  - Fixed classification labels per field
  - Mandatory JSON responses (no extra text)
- Tested with a realistic customer email scenario
- Saved as XYZCompany-ticket-analyzer

  <img width="975" height="794" alt="image" src="https://github.com/user-attachments/assets/fe3de738-5720-4e5b-84d3-1447f0d9e341" />
  <img width="975" height="407" alt="image" src="https://github.com/user-attachments/assets/a8d10987-6144-4794-9cae-e1a7aac2cdfd" />
  <img width="975" height="174" alt="image" src="https://github.com/user-attachments/assets/adbd283d-f031-4b42-af85-d490f3e796f6" />




### Phase 2 - Reusable Prompt Template
- Converted prompt into a reusable Prompt Template with a dynamic variable (user_email_placeholder):
- Registered in SAP Prompt Registry under scenario: orchestration
  
<img width="975" height="377" alt="image" src="https://github.com/user-attachments/assets/5419e386-3ed3-4724-9236-a8f633fbb00f" />

  

### Phase 3 - Orchestration Workflow (Production)
- Created a named workflow in Generative AI Hub - Orchestration
- Configured modules:
  - **Data Masking** — Pseudonymize Personal Info
  - **Input Filtering** — Azure Content Safety (Hate category enabled)
  - **Prompt Template** — linked to Prompt Registry template
  - **Output Filtering** — Azure Content Safety (Hate category enabled)
- Tested with all 4 test cases → consistent JSON output
- Saved configuration as production ready workflow


## Competencies

This project covers core competencies of Generative AI Hub, Prompt Engineering, Prompt Registry, Orchestration Service, and responsible AI / data governance patterns.

Tools/Platforms: SAP AI Launchpad, SAP Generative AI Hub, SAP Orchestration Service, Azure Content Safety


## Built by Diego Martinez Zubillaga
