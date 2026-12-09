# Controls Gap Analysis - Hammersmith & Fulham Council 🛡️
> An independent audit and assurance exercise assessing how a real London borough manages its cybersecurity, measured against the NCSC Cyber Assessment Framework and ISO 27001, using publicly available information only.

---

## 📋 Overview
This project carries out a **gap analysis** of the London Borough of Hammersmith & Fulham Council against two frameworks:
- 🇬🇧 **NCSC Cyber Assessment Framework (CAF)**: the UK government's framework for assessing how well organisations manage cyber risk to essential services
- 🌍 **ISO 27001**: the international standard for information security management, including its Annex A controls

It simulates a real-world assurance task, producing an auditor-style report, a control matrix and supporting notes. As the council's internal systems were out of reach, the assessment is based on what can be observed from public documentation and online services. Findings that couldn't be verified are clearly separated from those that could.

---

## 🎯 Aims & Objectives
- Apply NCSC CAF and ISO 27001 controls to a real-world organisation
- Define a clear audit scope covering the systems and assets being assessed
- Build a control matrix comparing observed practice against framework requirements
- Rate each gap by risk and document prioritised recommendations in an auditor-style report
- Request further information from the council to verify controls not visible publicly

---

## 🔍 Key Findings
- Assessed **10 controls** across **5 control areas**: data protection, access control, data management, surveillance and organisational procedures
- Mapped **6 categories of sensitive data** held by the council, from contact details and credentials to biometric, health and bank data
- Rated each finding by risk: **1 High**, **4 Medium**, **5 Low**
- Flagged authentication weaknesses on resident-facing services, including **single-factor login** (High) and a **40-minute session timeout** (Medium)
- Produced a structured gap-analysis matrix with **prioritised remediation recommendations**
- **2 organisational procedure controls** are marked pending, after a request for information was sent to the council's press office

---

## 📁 File & Folder Structure
```
├── README.md                              # Introduction, scope and key findings of the project
├── /report
│   ├── gap-analysis.docx                  # Editable Word version of the report
│   └── gap-analysis-final.pdf             # Final report: scope, control analysis, findings and recommendations
├── /matrix
│   └── gap-analysis-matrix.xlsx           # Control matrix mapping H&F practices to CAF and ISO 27001 requirements
└── /notes
    ├── ISO_27001_notes.md                 # Key notes on the ISO 27001 framework
    ├── NCSC_CAF_notes.md                  # Key notes on the NCSC Cyber Assessment Framework
    └── Individual_Report_on_Project.docx  # Reflection on the process and lessons learned
```

---

## 🧰 Frameworks Used
![NCSC CAF](https://img.shields.io/badge/NCSC%20CAF-005A9C?style=flat)
![ISO 27001](https://img.shields.io/badge/ISO%2027001-0072C6?style=flat)
![GDPR](https://img.shields.io/badge/GDPR-003087?style=flat)

---

## 🎓 Context
- **Type:** Independent project
- **Year:** 2025

---

## ⚠️ Disclaimer
All information used in this project was sourced from **publicly available documentation** and public-facing online services only. No internal council systems were accessed, no testing was carried out against council infrastructure, and no private data was used. This project is for educational purposes only.
