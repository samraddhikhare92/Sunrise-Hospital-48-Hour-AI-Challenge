
# 🏥 The 48-Hour AI Challenge at Sunrise Hospital

### Prompt Engineering | AI Risk Audit | Healthcare Management

An evidence-based **Prompt Engineering & AI Risk Audit** conducted from the perspective of a Management Trainee at **Sunrise Multispeciality Hospital (250 beds, Ludhiana)** for **CEO Dr. Kavita Bedi**.

This project evaluates where Generative AI tools — **ChatGPT, Gemini and Claude** — add operational value in healthcare management and where unchecked AI outputs create clinical, compliance or financial risks.

---

## 📂 Repository Contents

| File Name | Description |
| :--- | :--- |
| 📊 [AI Diary & Financial Analysis](./AI_Diary_Sunrise_Hospital.xlsx) | Complete 7-column Prompt & Audit Diary covering Missions 1–4, financial feasibility model, occupancy sensitivity chart and complaint classification audit. |
| 📄 [Executive Briefing Note](./Note_to_Dr_Kavita_Bedi.docx) | One-page executive briefing summarising AI achievements, identified errors and the final dialysis unit investment verdict. |

---

## 🎯 Project Objectives

- Evaluate the reliability of Generative AI in healthcare management.
- Compare different prompt engineering techniques.
- Identify AI-generated clinical and financial errors.
- Verify AI outputs using reliable sources and Excel.
- Support evidence-based hospital management decisions.

---

## 🔍 Mission 1: The Trust Test

### LLM Citation Verification

**Objective:** Test ChatGPT, Gemini and Claude on published Indian dialysis outcome studies and verify citations using Google Scholar and PubMed.

| AI Tool | Score | Key Observation |
| :--- | :---: | :--- |
| Gemini | 5/5 | Provided recent Indian cohort studies with valid DOIs and sample sizes. |
| ChatGPT | 4/5 | Provided real studies but included broken link text and publication-year inconsistencies. |
| Claude | 3/5 | Demonstrated transparency but relied on older research. |

**Key Learning:** AI-generated research citations should always be independently verified before being used in healthcare decisions.

---

## 📝 Mission 2: The Patient Letter

### Zero-Shot vs. R-T-C-F-C Prompting

**Objective:** Create clear pre-surgery fasting instructions in English and Punjabi (Gurmukhi).

| Prompting Technique | Score |
| :--- | :---: |
| Basic Zero-Shot Prompt | 3/5 |
| Structured R-T-C-F-C Prompt | 5/5 |

### R-T-C-F-C Framework

- **R — Role:** Define the AI's professional role.
- **T — Task:** Specify the required task.
- **C — Context:** Provide relevant hospital information.
- **F — Format:** Define the output structure.
- **C — Constraints:** Establish safety and quality requirements.

### Key Findings

- Improved clarity of fasting instructions.
- Included precautions for diabetes and blood pressure medicines.
- Maintained simple, patient-friendly language.
- Kept each language version under 165 words.

**Safety Note:** All patient-facing instructions require clinical approval and must follow individual anaesthesiologist instructions before distribution.

---

## 🗂️ Mission 3: The Complaint Pile

### Zero-Shot vs. Few-Shot Prompting

**Objective:** Classify 10 patient complaints into five categories:

- Billing
- Waiting time
- Staff behaviour
- Cleanliness
- Clinical care

| Prompting Technique | Correct Answers | Accuracy |
| :--- | :---: | :---: |
| Zero-Shot | 9/10 | 90% |
| Few-Shot | 10/10 | 100% |

### The Trap Caught — Complaint #9

> The receptionist was very polite but the cashless approval took 7 hours, so discharge was delayed.

- **Zero-Shot Classification:** Waiting time ❌
- **Few-Shot Classification:** Billing ✅

The underlying issue was delayed insurance approval rather than general waiting time.

**Key Learning:** Providing solved examples improves AI's ability to understand the root cause of patient complaints.

---

## 💰 Mission 4: The Dialysis Decision + The Twist

### Step-by-Step Financial Reasoning & Excel Audit

**Objective:** Evaluate the financial feasibility of establishing a 10-machine dialysis unit at Sunrise Hospital.

### Project Assumptions

| Parameter | Value |
| :--- | :--- |
| Capital Investment | ₹1,50,00,000 |
| Dialysis Machines | 10 |
| Sessions per Machine per Day | 3 |
| Working Days per Month | 26 |
| Maximum Monthly Capacity | 780 Sessions |
| Revenue per Session | ₹2,500 |
| Variable Cost | 45% |
| Monthly Fixed Cost | ₹6,00,000 |

### Financial Comparison

| Metric | Base Case (70%) | Twist Case (55%) |
| :--- | :---: | :---: |
| Monthly Sessions | 546 | 429 |
| Monthly Revenue | ₹13,65,000 | ₹10,72,500 |
| Variable Cost | ₹6,14,250 | ₹4,82,625 |
| Contribution Margin | ₹7,50,750 | ₹5,89,875 |
| Fixed Cost | ₹6,00,000 | ₹6,00,000 |
| Monthly Profit / Loss | **+₹1,50,750** ✅ | **-₹10,125** ❌ |
| Break-Even Sessions | 437 | Below Break-Even |
| Break-Even Occupancy | 55.94% (theoretical) | Below Break-Even |
| Investment Payback | 8.29 Years | Not Recoverable |

### Critical AI Math Errors Identified

#### 1. Payback Calculation Error

- Incorrect AI calculation: 995.02 months (82.92 years).
- Correct Excel calculation: 99.50 months (8.29 years).

#### 2. Contribution Margin Error

Under the assumed PM-JAY package rate of ₹1,500:

- Revenue per session: ₹1,500
- Variable cost per session: ₹1,125
- Incorrect AI contribution: ₹825
- Correct contribution: ₹375

These findings demonstrate the importance of independently verifying AI-generated financial calculations.

### The Twist

The case scenario introduces additional challenges:

- Free PMNDP dialysis services at a district hospital 3 km away.
- Lower assumed AB PM-JAY reimbursement rates.
- Potential reduction in patient occupancy from 70% to 55%.
- Increased financial sustainability risks.

---

## 🩺 Final Executive Verdict

### ⚠️ GO WITH CONDITIONS

The dialysis unit generates an operating profit at 70% occupancy but becomes loss-making at 55% occupancy.

Sunrise Hospital should proceed only under the following conditions:

1. Verify Punjab SHA AB PM-JAY package rates and financial viability.
2. Establish corporate, TPA and institutional partnerships.
3. Maintain occupancy above 60%.
4. Consider phased investment with 6–8 machines initially.
5. Expand capacity after patient demand and utilisation stabilise.
6. Recalculate financial feasibility before approving phased investment.

The financial model uses simplified operating assumptions and does not separately account for taxation, financing costs, depreciation or equipment replacement.

---

## 🛠️ Frameworks & Tools Used

| Category | Tools |
| :--- | :--- |
| Generative AI | ChatGPT, Gemini, Claude |
| Prompt Engineering | Zero-Shot, Few-Shot, R-T-C-F-C, Step-by-Step Reasoning |
| Financial Analysis | Microsoft Excel, Google Sheets |
| Research Verification | PubMed, Google Scholar |
| Healthcare References | MoHFW, PMNDP, NHA, AB PM-JAY |

---

## 🔗 Reference Platforms

- [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [Google Scholar](https://scholar.google.com/)
- [Ministry of Health and Family Welfare](https://mohfw.gov.in/)
- [National Health Authority](https://nha.gov.in/)
- [Pradhan Mantri National Dialysis Programme](https://pmndp.mohfw.gov.in/)

---

## 📚 Key Learnings

- Structured prompts improve AI output quality.
- Few-shot prompting improves contextual understanding.
- AI-generated citations require independent verification.
- Financial calculations must be validated using spreadsheets.
- Clinical content requires professional approval.
- AI should support hospital management decisions rather than replace human judgement.

---

## 🎓 Academic Project

**Programme:** MBA Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Course:** Prompt Engineering, Artificial Intelligence & Machine Learning  
**Project:** The 48-Hour AI Challenge at Sunrise Hospital

---

## ⚠️ Disclaimer

This repository is an academic healthcare management case study. Financial projections are based on the provided case assumptions and are intended for educational purposes.

AI outputs require independent verification before real-world clinical, financial or operational implementation.

---

## 🌟 Conclusion

Artificial Intelligence can significantly improve hospital operations, patient communication and managerial decision-making when combined with structured prompting, evidence verification and human oversight.

**AI is a decision-support tool, not a replacement for professional judgement.**
