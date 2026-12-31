# Sandesh DevOps Resume Versions

This project maintains focused, ATS-friendly DevOps resume versions based on the
starter resume and the role/skills reference.

- [Resume creation SOP](./RESUME-SOP.md) - source-of-truth details, version plan,
  local creation workflow, privacy guidance, and final quality checks.
- [SKILLS.MD](./SKILLS.MD) - role-specific responsibility and technology reference.
- [GCP role skills](./GCP-ROLE-SKILLS.md) - GCP skills, tools, responsibility
  themes, and ATS keywords by target role.
- [AWS and Azure role skills](./AWS-AZURE-ROLE-SKILLS.md) - separate AWS/Azure
  service mappings and role keywords.
- `sandesh-devops-SRE-V1.pdf` - original resume; keep unchanged as the baseline.

Completed versions:

- [GCP Cloud Engineer - Word](./resumes/GCP-CLOUD/Sandesh_GCP_Cloud_Engineer.docx)
- [GCP Cloud Engineer - PDF](./resumes/GCP-CLOUD/Sandesh_GCP_Cloud_Engineer.pdf)
- [Site Reliability Engineer - Word](./resumes/SRE/Sandesh_DevOps_SRE.docx)
- [Site Reliability Engineer - PDF](./resumes/SRE/Sandesh_DevOps_SRE.pdf)
- [Platform Engineer - Word](./resumes/PLATFORM/Sandesh_Platform_Engineer.docx)
- [Platform Engineer - PDF](./resumes/PLATFORM/Sandesh_Platform_Engineer.pdf)
- [DevSecOps Engineer - Word](./resumes/DEVSECOPS/Sandesh_DevSecOps_Engineer.docx)
- [DevSecOps Engineer - PDF](./resumes/DEVSECOPS/Sandesh_DevSecOps_Engineer.pdf)
- [DevOps Automation Engineer - Word](./resumes/DEVOPS-AUTOMATION/Sandesh_DevOps_Automation_Engineer.docx)
- [DevOps Automation Engineer - PDF](./resumes/DEVOPS-AUTOMATION/Sandesh_DevOps_Automation_Engineer.pdf)
- [Production/SRE Engineer - Word](./resumes/PRODUCTION-SRE/Sandesh_Production_SRE_Engineer.docx)
- [Production/SRE Engineer - PDF](./resumes/PRODUCTION-SRE/Sandesh_Production_SRE_Engineer.pdf)

Create one two-page Word (`.docx`) and matching PDF for each target role. Preserve
the employer names, dates, and contact details in the SOP, and include only
experience and tools that can be supported by the resume owner.

Work on one target version at a time. Review and approve its Word/PDF pair before
starting the next version. Resume files contain personal information; keep them
local and do not commit, push, or upload them to GitHub or another remote service.

## Copy-ready prompts for Copilot

Replace bracketed values before sending a prompt. Use the role mapping below:

| Version ID | INNERSPEC role title |
| --- | --- |
| `GCP-CLOUD` | GCP Cloud Engineer |
| `SRE` | Site Reliability Engineer |
| `PLATFORM` | Platform Engineer |
| `DEVSECOPS` | DevSecOps Engineer |
| `DEVOPS-AUTOMATION` | DevOps Automation Engineer |
| `PRODUCTION-SRE` | Production/SRE Engineer |

For expanded skill, tool, technology, responsibility-theme, and ATS keyword
lists, use [GCP-ROLE-SKILLS.md](./GCP-ROLE-SKILLS.md) for GCP or
[AWS-AZURE-ROLE-SKILLS.md](./AWS-AZURE-ROLE-SKILLS.md) for AWS/Azure.

### 1. Create a resume version

```text
Create the [VERSION ID] resume for the [TARGET ROLE] target. Use SKILLS.MD as a
reference bank, the approved GCP resume as the layout/content baseline, and the
original resume for fixed career and contact details. Keep CENDYN INDIA PRIVATE
LIMIT as GCP DevOps Engineer, April 2025–August 2026, with its established GCP
responsibilities unchanged. Keep INNERSPEC TECHNOLOGIES PRIVATE LIMITED dated
September 2021–March 2025 and use [INNERSPEC ROLE TITLE] for this version.

Tailor the summary, skills, and INNERSPEC responsibilities to the target role,
using GCP and relevant third-party tools. Treat SKILLS.MD as a reference, not
proof: include only tools and responsibilities I confirm are accurate. Do not
invent metrics, projects, certifications, titles, or achievements.

Create an editable Word file and matching searchable PDF in the correct
version-specific folder. Keep the layout single-column and ATS-readable. Make
both files exactly two pages, with page two filled through Education without
clipping or unreadably small text. Validate page counts, text extraction,
employer names, dates, role title, and Word/PDF content. Save the files locally
only; do not stage, commit, push, or upload resume files.
```

### 2. Revise a version after review

```text
Revise only [VERSION ID] using this feedback: [PASTE FEEDBACK]. Preserve the
fixed employer names, dates, contact details, and CENDYN GCP DevOps Engineer
entry. Use SKILLS.MD only for relevant, confirmed material. Update the matching
Word and PDF files, keep each exactly two pages, validate the final content,
and save locally without uploading or pushing the resume files.
```

### 3. Validate a finished Word/PDF pair

```text
Validate [WORD FILE PATH] and [PDF FILE PATH]. Check that both are exactly two
pages; the PDF is searchable; employer names, dates, titles, and contact
details match the source; the role focus is clear; and the PDF matches the Word
content. Check that page two reaches Education and that nothing is clipped or
unreadable. Report any unsupported claims or missing checks. Do not upload or
push the files.
```

### 4. Export an approved Word file to PDF only

```text
Export [APPROVED WORD FILE PATH] to its matching PDF in the same version
folder. Do not change the resume content or create another Word file. Verify
that the PDF is searchable and exactly two pages, then save it locally. Do not
stage, commit, push, or upload it.
```
