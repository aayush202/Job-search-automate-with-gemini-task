# Job-search-automate-with-gemini-task
AI-powered job search automation using Google Gemini, Google Drive, and Gmail. Analyzes resumes, discovers relevant job opportunities, ranks matches based on skills and preferences, identifies skill gaps, and delivers daily job recommendations through automated email reports.

---
> **Important:** Gemini Spark is the execution environment described by the supplied prompt documents. This repository documents the workflow; it does not itself contain a verified, runnable automation backend or guarantee that Gemini can access Drive/Gmail. Connector access, permissions, and each phase must be configured and tested in your own Google account.

---

## Table of contents

- [Overview](#overview)
- [How the workflow works](#how-the-workflow-works)
- [Personalized job-search configuration](#personalized-job-search-configuration)
- [Google Drive setup](#google-drive-setup)
- [Gemini and Gmail setup](#gemini-and-gmail-setup)
- [Run the phases in order](#run-the-phases-in-order)
- [Expected outputs](#expected-outputs)
- [Privacy and safety](#privacy-and-safety)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)


---

## Overview

The workflow is designed to:

1. Read the active resume from a designated Google Drive folder.
2. Build a structured profile without inventing skills or experience.
3. Convert that profile into a configurable job-search target.
4. Search job platforms for matching vacancies.
5. Score and rank the discovered jobs.
6. Produce a Top 25 report and Top 5 recommendations.
7. Generate an interactive job-match dashboard.
8. Identify resume gaps and relevant skills to improve.
9. Run the daily workflow and send a summary through Gmail, if the required integration is configured and authorized.

### Workflow at a glance

```mermaid
flowchart TD
    A[Current resume PDF in Google Drive] --> B[Gemini reads project instructions]
    B --> C[Phase 1: Analyze profile]
    C --> D[Phase 2: Set job-search criteria]
    D --> E[Phase 3: Discover jobs]
    E --> F[Phase 4: Match and score]
    F --> G[Phase 5: Top 25 report]
    G --> H[Phase 6: Top 5 recommendations]
    H --> I[Phase 7: Interactive dashboard]
    I --> J[Phase 8: Resume and skill-gap analysis]
    J --> K[Phase 9: Daily workflow]
    K --> L[Email summary through Gmail]
```

---

## Personalized job-search configuration

The following starting preferences are based on the resume profile used while preparing this project. Treat them as **editable search settings**, not claims that every listed technology has professional-level proficiency.

| Setting | Initial preference |
|---|---|
| Candidate | Aayush Sharma |
| Experience level | Entry-level / junior |
| Primary target roles | Data Analyst, Junior Data Scientist |
| Secondary target roles | BI Analyst, Reporting Analyst, Junior Python Developer, AI/ML Intern |
| Core skills to match | Python, SQL, Excel, Power BI |
| Data skills | Pandas, NumPy, data cleaning, exploratory data analysis, reporting |
| ML skills to match where evidenced | Scikit-learn, machine-learning fundamentals |
| Supporting technologies | Flask, FastAPI, Django, Java, JavaScript |
| Preferred locations | Mumbai, Navi Mumbai, Thane, Pune, and remote roles in India |
| Exclusions | Senior/lead roles, unpaid roles, jobs requiring extensive experience, and roles with misleading descriptions |

### Matching rules

- Prioritize jobs whose required skills are supported by the active resume.
- Distinguish **required** skills from **preferred** skills.
- Do not treat a keyword appearing in a job description as a candidate skill.
- Do not claim production experience with GenAI, LLMs, RAG, or agent frameworks unless the resume demonstrates it.
- Flag missing requirements instead of hiding them.
- Prefer recent postings with a verifiable application link.
- Deduplicate the same vacancy across platforms.
- Never submit an application or send a recruiter message without the candidate's explicit approval.

Change the role, skill, location, experience, salary, and work-mode preferences in the relevant rule document before running the workflow.

---

## Google Drive setup

Create this folder structure in Google Drive:

```text
Gemini Spark/
├── Current_Resume.pdf
└── AI_Job_Requirement/
    ├── 0.0 MASTER GEMINI SPARK — AI JOB SEARCH MASTER EXECUTION PROMPTS.docx
    ├── 01 — Profile Analysis Rules.docx
    ├── 02 — Job Search Requirements.docx
    ├── 03 — Job Search Platforms.docx
    ├── 04 — Job Matching & Scoring.docx
    ├── 05 — Top 25 Report Rules.docx
    ├── 06 — Top 5 Email Rules.docx
    ├── 07 — Job Match Dashboard.docx
    ├── 08 — Resume & Skill Gap Analysis.docx
    └── 09 — Daily Autonomous Workflow.docx
```

### Setup steps

1. Open [Google Drive](https://drive.google.com/).
2. Create a folder named **Gemini Spark**.
3. Upload one up-to-date resume as a PDF directly inside that folder. Keep only one clearly designated active resume to avoid ambiguity.
4. Inside `Gemini Spark`, create a folder named **AI_Job_Requirement**.
5. Copy the master prompt and all nine phase rule documents into `AI_Job_Requirement`.
6. Open the master prompt and replace any placeholder Drive folder link with the actual folder link if the instructions require it.
7. Confirm Gemini can access the folder and read the PDF and all nine rule documents before running Phase 0.

### Folder layout illustration

```mermaid
flowchart TB
    A["Google Drive: Gemini Spark"] --> B["Current_Resume.pdf"]
    A --> C["AI_Job_Requirement"]
    C --> D["0.0 Master Execution Prompts"]
    C --> E["01 Profile Analysis Rules"]
    C --> F["02–09 Phase Rule Documents"]
```

**Sharing caution:** “Anyone with the link” means anyone who obtains the link may be able to view the resume and its personal information. Prefer sharing only with the Google account used by Gemini, where supported. If public-link access is genuinely required by your setup, understand the exposure and revoke it when no longer needed. Do not publish the Drive link in this GitHub repository.

---

## Gemini and Gmail setup

1. Sign in to Gemini using the Google account that can access the Drive folder.
2. Enable or connect Google Drive access in the Gemini experience available to your account.
3. Grant only the permissions needed to read the resume and project instruction files.
4. Connect Gmail only if the workflow's email phase requires it.
5. Review the permissions screen carefully. Do not share your password, app passwords, OAuth tokens, or recovery codes with Gemini or commit them to GitHub.
6. Send a test run to yourself and verify that the email arrives in the expected Gmail inbox.
7. Check spam, promotions, and filters if the test email is missing.

Gemini features and connector availability can vary by account, region, and product version. Follow the current in-product authorization flow; do not assume that simply signing into Gmail automatically connects it to Gemini.

---

## Run the phases in order

Open Gemini and ensure it can see the `AI_Job_Requirement` folder. Run the following prompts **one at a time**, waiting for each phase to finish and checking its output before moving on.

| Order | Phase | Master prompt action | Expected result |
|---:|---|---|---|
| 0 | Initialize | Read the complete system, active resume, and all nine rule documents. Do not execute yet. | Confirmation that all required files are accessible |
| 1 | Profile analysis | Apply `01 — Profile Analysis Rules` to the active resume. | Structured candidate profile and skill classification |
| 2 | Job-search requirements | Apply `02 — Job Search Requirements`. | Target roles, skills, locations, and filters |
| 3 | Job discovery | Apply `03 — Job Search Platforms`. | List of relevant job vacancies and source links |
| 4 | Matching and scoring | Apply `04 — Job Matching & Scoring`. | Ranked jobs with match scores and reasons |
| 5 | Top 25 report | Apply `05 — Top 25 Report Rules`. | Daily Top 25 job report |
| 6 | Top 5 recommendations | Apply `06 — Top 5 Email Rules`. | Five prioritized recommendations and email content |
| 7 | Dashboard | Apply `07 — Job Match Dashboard`. | Interactive dashboard based on current results |
| 8 | Resume and skill gaps | Apply `08 — Resume & Skill Gap Analysis`. | Resume improvement and skill-gap recommendations |
| 9 | Daily workflow | Execute `09 — Daily Autonomous Workflow`. | Configured recurring workflow and delivery, if supported |

### Master prompt sequence

The `0.0 MASTER GEMINI SPARK — AI JOB SEARCH MASTER EXECUTION PROMPTS` document contains the short execution prompts. Use its exact phase prompt for each step. Do not skip directly to Phase 9 before the earlier phases have produced and verified their outputs.

### Quality gate after every phase

Before continuing, check:

- Gemini used the intended active resume.
- It did not invent skills, companies, projects, or experience.
- Job listings include a source and working application URL.
- Job dates and locations are present where available.
- Duplicate or expired listings are removed or flagged.
- Match scores explain the criteria used; they are not presented as objective guarantees.
- No application was submitted without explicit human approval.

---

## Expected outputs

The completed workflow should produce:

- A structured candidate profile.
- A configurable target-job-search profile.
- A sourced list of relevant vacancies.
- A ranked job-match report.
- A Top 25 daily job report.
- A Top 5 recommendation summary.
- An interactive job-match dashboard.
- Resume and skill-gap recommendations.
- A Gmail summary, if email delivery is supported and authorized.

Suggested output organization (create these folders only if Gemini or your workflow supports saving outputs):

```text
Gemini Spark/
├── Current_Resume.pdf
├── AI_Job_Requirement/
└── Job_Search_Results/
    ├── Candidate_Profile/
    ├── Daily_Top_25/
    ├── Top_5_Recommendations/
    ├── Dashboard/
    └── Skill_Gap_Reports/
```

---

## Privacy and safety

- **Resume privacy:** A resume contains personal data. Avoid public-link sharing unless absolutely necessary.
- **Gmail permissions:** Grant the minimum permissions required. Review connected-app access periodically.
- **Human approval:** Use the system for discovery and recommendations. Review each vacancy and approve every application yourself.
- **No credential storage:** Never commit OAuth tokens, API keys, passwords, cookies, or private Drive links.
- **Data accuracy:** AI-generated job descriptions, salary details, match scores, and recruiter information must be verified at the source.
- **Scam prevention:** Do not pay recruiters or employers for a job offer. Verify the employer and application domain.
- **GitHub hygiene:** Keep your personal resume and private job-search results out of this public repository unless you intentionally want them public.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| Gemini cannot find the resume | Confirm the PDF is directly inside `Gemini Spark`, the correct Google account is signed in, and Drive access is authorized. |
| Gemini cannot read the rule files | Confirm all nine rule documents and the master prompt are inside `AI_Job_Requirement`. |
| Phase 0 reports missing documents | Add the missing file; do not ask Gemini to guess the rules. |
| Profile contains incorrect skills | Stop the workflow, correct the active resume or Phase 1 output, then rerun dependent phases. |
| Search results are irrelevant | Adjust role titles, required skills, locations, experience level, and exclusions in Phase 2. |
| Job links are broken or expired | Verify the listing on the employer's career page and remove stale results. |
| Gmail summary does not arrive | Verify Gmail authorization, recipient settings in the email rules, spam, and filters. |
| Daily workflow does not repeat | Check whether the Gemini product/account supports scheduled or recurring execution; Phase 9 text alone does not create a scheduler. |

---

## Project structure

The repository should contain documentation and safe, shareable project assets only:

```text
Job-Search-Automation-with-Gemini-Spark/
├── README.md
├── docs/
│   └── workflow-overview.md
├── assets/
│   └── workflow-diagram.png   # Optional exported diagram
└── .gitignore
```

Do **not** add your personal resume, private Drive folder URL, Gmail content, access tokens, or confidential job-search reports to the public repository.

---
