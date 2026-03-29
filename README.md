# SOP Navigator Copilot
*A Microsoft 365 + Copilot Studio operational knowledge assistant*

SOP Navigator Copilot is a public portfolio project demonstrating how to design, structure, and deploy a lightweight, professional operational assistant using **Microsoft 365**, **Copilot Studio**, and structured **Knowledge base** content.  
It provides fast access to Standard Operating Procedures (SOPs), job aids, troubleshooting guides, and general team best practices using grounded, rule‑based responses.

This repo includes all supporting documentation, system instructions, guardrails, sample content, and architecture materials needed to understand or reproduce the project.

---

## 🔗 Quick Links

- 📄 **Case Study (PDF):**  
  /case-study/sop_navigator_case_study.pdf

- 🧠 **System Instructions (Agent Prompt):**  
  /system-instructions/sop-navigator-instructions.txt

- 🗂️ **Knowledge Base Documents (SOPs, Job Aids, Troubleshooting):**  
  /docs/

- 🖼️ **Architecture Diagram:**  
  /diagrams/architecture.png

---

## 🌟 Project Goals

- Demonstrate how to build a clear, controlled Copilot that supports frontline operations.  
- Show clean document structure and prompt engineering for Knowledge‑grounded agents.  
- Provide safe, realistic SOP and job aid content for public demonstration.  
- Offer a polished portfolio artifact for recruiters, hiring managers, and technical reviewers.

---

## 📂 Repository Structure
sop-navigator-copilot/
│
├── docs/
│   ├── SOP-001_New_Employee_Equipment_Setup.docx
│   ├── SOP-002_Customer_Inquiry_Triage.docx
│   ├── SOP-003_Incident_Reporting_and_Escalation.docx
│   ├── Job_Aid_Resetting_Your_Password.docx
│   ├── Job_Aid_Submitting_a_Support_Ticket.docx
│   ├── Job_Aid_Daily_Opening_Checklist.docx
│   ├── Troubleshooting_Common_Access_Issues.docx
│   ├── Team_Tips_and_Best_Practices.docx
│   ├── SOP_Navigator_Copilot_Guardrails.docx
│
├── system-instructions/
│   ├── sop-navigator-instructions.txt
│
├── diagrams/
│   ├── architecture.png
│
├── case-study/
│   ├── sop-navigator-case-study.pdf
│
└── README.md

---

## 🤖 What the Copilot Does

SOP Navigator Copilot helps users:

- Look up SOPs and job aids  
- Retrieve concise step‑by‑step procedures  
- Troubleshoot common access and system issues  
- Understand escalation paths  
- Navigate operational tasks with consistency  
- Follow internal team best practices  

The agent uses **grounded responses only**, meaning everything it says must be supported by documents in the Knowledge base.

---

## 🛡️ Guardrails

The full guardrails specification is included in:

📄 `docs/SOP_Navigator_Copilot_Guardrails.docx`

Guardrails cover:

- Scope and acceptable sources  
- Safe refusal patterns  
- Safety and PII boundaries  
- Ambiguity handling  
- No‑hallucination policies  
- Escalation rules  
- Version conflict handling  
- Optional safety responses for Copilot Studio  

---

## 🧠 System Instructions (Overview)

The Copilot’s system instructions enforce:

- Professional, concise tone  
- Document‑grounded responses  
- One clarifying question for ambiguous queries  
- No invented steps, links, or policies  
- Clear routing when content is out of scope  
- Consistent procedure formatting  

Full instructions can be found in:

📄 `system-instructions/sop-navigator-instructions.txt`  
(Or inside the Guardrails document.)

---

## 🏗️ Architecture

The Copilot uses:

1. **Microsoft Copilot Studio Agent**  
2. **Knowledge base ingestion** of SOPs, job aids, and supporting docs  
3. **Instruction layer** enforcing guardrails and safe behavior  
4. **Optional safety responses** configured in Copilot Studio  
5. **User interface** via Teams, web chat, or channel publishing  
6. **Optional extensibility** through connectors or topics (future enhancement)

Diagram:  
🖼️ `diagrams/architecture.png`

---

## 🔍 Example Queries

Try asking the Copilot:

- “How do I reset my password?”  
- “Where do I report an incident?”  
- “I can’t access the shared drive — what should I check?”  
- “What are the daily opening steps?”  
- “How should I route a customer inquiry?”  
- “What’s the difference between high‑severity and medium‑severity incidents?”

---

## 🧪 Acceptance Tests

Documented in Guardrails, these tests confirm the Copilot:

- Responds only from documents  
- Avoids inventing policies  
- Handles ambiguity properly  
- Routes out‑of‑scope requests appropriately  
- Correctly surfaces steps from SOP‑003, SOP‑001, etc.  
- Identifies missing forms and references without hallucinating

---

## 🚀 Future Enhancements

- Add sample topics for onboarding flows  
- Add a small embedded Q&A or demo video  
- Add a Notion‑based presentation page  
- Add sample forms referenced in SOPs  
- Provide a JSON export of the Copilot Studio agent

---

## 👤 Author

This project was designed and structured by **Michelle Fritzsching** as part of a public portfolio demonstrating modern M365 + Copilot Studio capabilities.

---

## 📜 License

A license may be added later if you want to allow reuse of the sample content. For now, this project is for portfolio and demonstration purposes only.

---

## 📫 Contact

If you’d like to discuss AI, workflow design, process automation, or copilot solutions, feel free to reach out via:

- LinkedIn: https://www.linkedin.com/in/michellefritzsching/  
- GitHub: https://github.com/fritzsching-web/sop-navigator-copilot  
