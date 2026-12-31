# DevOps Resume Versions - Standard Operating Procedure

## 1. Purpose

Use this SOP to create and maintain five focused, ATS-readable resume versions
from the original resume and the role/skills reference. Each version must be
exactly two pages and saved as both an editable Word document (`.docx`) and a
matching PDF.

This SOP defines the workflow; it does not claim that a particular resume
guarantees an interview or selection.

## 2. Source files and source of truth

- `sandesh-devops-SRE-V1.pdf` is the original resume. Preserve it unchanged.
- `SKILLS.MD` is the role-specific source bank for responsibilities, skills,
  tools, ATS terms, and resume guidance.
- The resume owner is the source of truth for contact information, actual
  responsibilities, project details, tools used, certifications, education,
  and measurable outcomes.

Before creating or changing any version, compare it with the original resume
and confirm all personal/contact details and existing career facts with the
resume owner. Do not infer missing details from the skills bank.

## 3. Fixed career details

Use these employer names and dates consistently in all five versions:

| Employer | Dates | Employer-specific title rule |
| --- | --- | --- |
| CENDYN INDIA PRIVATE LIMIT | April 2025 – August 2026 | Keep the GCP DevOps Engineer / GCP Cloud Engineer role. Preserve the employer spelling from the original resume. |
| INNERSPEC TECHNOLOGIES PRIVATE LIMITED | September 2021 – March 2025 | Use the target-role title for the particular resume version, only if the resume owner confirms it is accurate. The SRE version starts with Site Reliability Engineer. Other versions may use Senior DevOps Engineer, DevSecOps Engineer, or Platform Engineer as appropriate and truthful. |

Keep the company names, dates, and contact details identical across versions.
Do not list several target titles as if they were separate positions at the
same employer. A tailored title must not misrepresent the person's actual title;
if the official title differs, retain the official title and use a truthful
functional descriptor in the summary or headline instead.

The dates above total about five years of listed experience. Do not claim
five-to-eight years, or a more precise total, without checking the complete
career history, dates, and any gaps with the resume owner.

## 4. Resume versions and role focus

Create each version independently. Keep the CENDYN entry focused on the same
GCP DevOps / GCP Cloud work while tailoring the INNERSPEC responsibilities,
summary, skills order, and headline to the target role.

| Version ID | Target focus | INNERSPEC target title (subject to confirmation) | Use the strongest matching material from `SKILLS.MD` |
| --- | --- | --- | --- |
| `SRE` | Site Reliability Engineering | Site Reliability Engineer | Production reliability, incident response, RCA, SLI/SLO/SLA, observability, automation, high availability, backup and recovery. |
| `GCP-CLOUD` | GCP Cloud Engineering | Site Reliability Engineer as the baseline title; tailor the bullets toward GCP and change the title only if confirmed | GCP architecture, Compute Engine, GKE, networking, IAM, Cloud SQL, Cloud Storage, monitoring, security and cost/resource optimization. |
| `SENIOR-DEVOPS` | Senior DevOps Engineering | Senior DevOps Engineer, if accurate; otherwise retain the actual title | CI/CD, GitHub Actions, Azure DevOps, Terraform, Docker, GKE, Artifact Registry, release automation and production support. |
| `DEVSECOPS` | DevSecOps Engineering | DevSecOps Engineer, if accurate; otherwise retain the actual title | Secure CI/CD, vulnerability and image scanning, IAM, Secret Manager, Cloud KMS, GKE security, audit logging and remediation. |
| `PLATFORM` | Platform Engineering | Platform Engineer, if accurate; otherwise retain the actual title | GKE, reusable Terraform/Helm, GitOps, developer workflows, automation, observability, service mesh and platform reliability. |

Use Google Cloud Platform (GCP) technologies as the cloud focus for this
project. Do not add Azure cloud infrastructure experience just because Azure
DevOps is listed as a CI/CD tool in `SKILLS.MD`.

## 5. Content and accuracy rules

1. Use `SKILLS.MD` as a menu of candidate content, not proof that the resume
   owner performed every listed activity or used every named tool.
2. Select only responsibilities, technologies, and outcomes the resume owner
   confirms. If confirmation is unavailable, omit the claim or mark it for
   confirmation outside the final resume.
3. Keep the shared CENDYN role recognizable as GCP DevOps Engineer / GCP Cloud
   Engineer; tailor the bullet selection, not the employer or dates.
4. Tailor INNERSPEC bullets for the selected version. Do not reuse all five role
   profiles in every resume.
5. Prefer concise, action-led bullets describing work, scope, and outcome.
   Include a metric only when the resume owner can substantiate it. Never invent
   percentages, uptime, savings, team size, scale, or business impact.
6. Avoid unsupported seniority, certifications, compliance claims, leadership
   scope, and technology proficiency. In particular, include tools such as
   Terraform, Istio, ArgoCD, Cloud Armor, or Azure DevOps only when confirmed.
7. Prefer the terminology in a target job description when it accurately
   describes the candidate's experience. Keep standard ATS phrases such as
   Google Cloud Platform (GCP), Google Kubernetes Engine (GKE), CI/CD,
   Infrastructure as Code (IaC), incident management, and root cause analysis
   where applicable.
8. Use a focused professional summary and grouped skills section. Do not stuff
   every keyword from `SKILLS.MD` into the resume.
9. Keep spelling, tense, punctuation, dates, and role names consistent.

## 6. Two-page, ATS-friendly document requirements

- Exactly two pages in both the final `.docx` and exported PDF.
- Use a simple, single-column layout with conventional headings, readable fonts,
  selectable text, and standard bullet lists.
- Avoid tables, text boxes, multi-column layouts, icons, graphics, and important
  content in headers or footers; these can interfere with ATS parsing.
- Use clear section headings, such as `Professional Summary`, `Technical
  Skills`, `Professional Experience`, `Education`, and `Certifications` when
  applicable.
- Prioritize relevance over keyword count. Choose the most useful verified
  bullets for each role; keep the supporting long-form responsibility bank in
  `SKILLS.MD`, not in the two-page resume.
- Ensure that the PDF is text-searchable and that text is not clipped,
  overlapping, or split incorrectly across pages.

## 7. Repeatable creation workflow

1. **Gather inputs.** Review the original PDF and `SKILLS.MD`. Confirm the
   current contact details, exact official job titles, work performed, tools,
   projects, certifications, education, and any measurable outcomes with the
   resume owner.
2. **Choose the target.** Select one version from the five-version table and,
   when available, the specific job description. Do not create a generic
   all-target headline as a substitute for tailoring.
3. **Select evidence.** Map each proposed bullet to confirmed resume content or
   owner-provided evidence. Remove unsupported claims and irrelevant tools.
4. **Draft the content.** Keep employer names and dates fixed. Tailor the
   summary, skills order, and experience bullets to the chosen role. Preserve
   the CENDYN GCP focus and use the suitable INNERSPEC target focus.
5. **Create the Word file.** Use a clean, single-column template. Save the
   editable `.docx` under the naming convention below.
6. **Export the PDF.** Export from the final Word document. Do not edit the PDF
   separately, as it can become inconsistent with the Word source.
7. **Validate both files.** Check page count, text extraction/readability,
   contact details, employer names, dates, title accuracy, ATS layout, and
   Word/PDF content parity using the checklist in Section 10.
8. **Revise and recheck.** If the document exceeds two pages, shorten or
   prioritize content and adjust spacing conservatively; do not solve overflow
   by making text unreadably small. Re-export and repeat all checks.
9. **Deliver the pair.** Keep the approved Word and PDF together in the
   version-specific output folder. Do not overwrite the original PDF.

## 8. File and folder naming

Use this structure for deliverables:

```text
resumes/
  SRE/
    Sandesh_DevOps_SRE.docx
    Sandesh_DevOps_SRE.pdf
  GCP-CLOUD/
    Sandesh_GCP_Cloud_Engineer.docx
    Sandesh_GCP_Cloud_Engineer.pdf
  SENIOR-DEVOPS/
    Sandesh_Senior_DevOps_Engineer.docx
    Sandesh_Senior_DevOps_Engineer.pdf
  DEVSECOPS/
    Sandesh_DevSecOps_Engineer.docx
    Sandesh_DevSecOps_Engineer.pdf
  PLATFORM/
    Sandesh_Platform_Engineer.docx
    Sandesh_Platform_Engineer.pdf
```

Keep the original `sandesh-devops-SRE-V1.pdf` at the project root as the
unchanged baseline. Do not replace it with a tailored version.

## 9. Create and save versions locally, one at a time

Create, review, and approve one version before starting another. A practical
order is `GCP-CLOUD`, `SRE`, `SENIOR-DEVOPS`, `DEVSECOPS`, then `PLATFORM`, but
the resume owner can choose a different order. For each version:

1. Request only that version, using the prompt in Section 11 and its version ID.
2. Review the content and verify every title, responsibility, skill, and detail.
   Provide corrections before moving on.
3. Generate and validate the matching Word and PDF files using Section 10.
4. Approve the pair. Do not start the next target until the current pair is
   approved and saved.
5. Keep resume files on the local computer. They contain personal contact
   information and employment history; do not stage, commit, push, or upload
   them to GitHub or another remote service.
6. Keep general project documentation separate from resume files. Do not add
   the original PDF or any tailored Word/PDF resume to a remote repository.
7. Keep the starter PDF unchanged as a local baseline.

## 10. Final quality checklist

Before considering any version complete, confirm all of the following:

- [ ] The chosen target role is clear and the content is tailored to it.
- [ ] Contact information matches the original resume and is unchanged across
  versions.
- [ ] Employer names and employment dates match the fixed details in Section 3.
- [ ] Titles reflect confirmed experience and are not presented as multiple
  simultaneous or invented positions.
- [ ] Every bullet, tool, certification, metric, and achievement is supported.
- [ ] GCP is the cloud focus; CI/CD tool names are not confused with cloud
  provider experience.
- [ ] The document uses a simple, ATS-readable, single-column layout.
- [ ] The Word document is exactly two pages.
- [ ] The exported PDF is exactly two pages, selectable/searchable, and visually
  checked page by page.
- [ ] PDF content matches the final Word document, with no clipping, blank
  pages, broken bullets, or formatting defects.
- [ ] The `.docx` and PDF use the correct version-specific filenames and folder.
- [ ] The original PDF remains unchanged.

## 11. Suggested prompt for creating a version

Use this prompt when requesting a particular version:

> Create the `[VERSION ID]` version using this project's `RESUME-SOP.md`,
> `SKILLS.MD`, and `sandesh-devops-SRE-V1.pdf`. Produce an editable Word document
> and matching PDF, exactly two pages each. Preserve the contact details,
> employer names, and dates defined in the SOP. Keep the CENDYN role GCP DevOps /
> GCP Cloud focused. Tailor the INNERSPEC role to `[confirmed title]` and the
> selected target role. Use only experience, tools, titles, certifications, and
> metrics verified by the resume owner; do not invent facts or add unconfirmed
> tools. Use a single-column ATS-friendly layout and complete every item in the
> final quality checklist before delivery. Save the Word and PDF files locally;
> do not stage, commit, push, or upload resume files.

If any title, contact detail, or experience claim cannot be verified from the
original resume or owner confirmation, ask for confirmation before including it.
