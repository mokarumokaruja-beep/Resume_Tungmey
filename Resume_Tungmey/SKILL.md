---
name: resume-tungmey
description: Create, update, audit and tailor Chidchamai Chanamarn's English resume and single-page career portfolio using verified work history, certificates, projects and confirmed skills; keep private documents and job-specific resumes separate from the website.
---

# Resume Tungmey — reusable workflow

## Trigger
Use when asked to update resume/CV, tailor to a JD, add certificates, add development or analytics projects, refresh the website, or prepare a GitHub handoff. Respond in Thai unless requested otherwise; professional artifacts default to English.

## Read first (only relevant files)
1. Locate repository root `Resume_Tungmey` (or the folder containing README.md and `reference/`).
2. Read `reference/master-profile.json`, `reference/source-register.md`, `reference/confirmed-skills.md`, `reference/conversation-decisions.md` and `website/certificates.js`. Read the current `website/index.html` and relevant source files before editing them. Do not load every historical file for minor changes.
3. For targeted applications read `job-applications/JD-reference.md` only if relevant; use the newly supplied JD as authoritative requirements. For exact source details inspect available originals or authorized Drive links. Ask for a missing original only if necessary; otherwise disclose limits and proceed with verified content.

## Non-negotiable content rules
- Master is V6 single-page private-share website. Keep all 3 employers and all 20 responsibility bullets (9/7/4 minimum baseline; add only supported facts). Do not shorten Ocean Life or Abstract to fit a page limit. Preserve exact confirmed dates; use translated official title with Tier 2, not a claim of company-issued English title. Use over 8 years, not continuous employment or unverified metrics.
- Separate professional work from assessed training, attendance, hands-on practice, AI-assisted prototypes and design experiments. No invented tools, certificates, results, employers, proficiency levels or project deployments. Never copy JD requirements as experience without confirmation. For RetailCo use sample's claims as coursework figures, not business outcomes; do not claim independent raw-data validation.
- Keep 11 supplied certificates/10 activities until evidence changes. Distinguish achievement vs participation vs completion/attendance. Preserve title, issuer, date, scores/duration when evidenced. Do not claim issuer verification.
- Master website must not include job-specific resumes, role selector, old analytics folder, raw certificates or confidential records. Use approved current Drive links from master-profile.json only in private-share version. Public release must remove private evidence-folder links and unnecessary contact details; never rely on noindex or hidden buttons for access control.
- Use Pathum Thani, Thailand in shareable profile, not full home address. Never publish payslip, employment letters containing salary, employee/bank IDs, private address, access tokens, or original confidential records. Retain one byte-identical original of each supplied certificate and employment letter under `local-only/` for offline backup; never commit or deploy that directory. Preserve the backup during cleanup and update its manifest when adding evidence. Never alter Drive permissions or publish without explicit authorization.

## Workflow by task
- Resume: map JD against verified skills; label gaps; tailor summary/order without removing underlying history; use clear headings, readable layout, larger portrait where requested (V4 reference ~5.2 cm wide), no invented metrics. Keep ATS text readable; use PDF/DOCX when requested; verify extracted text and render each page. Targeted files go under `job-applications/<role>/` only. Never overwrite master by a tailored version.
- Website: retain responsive, long single-page structure, search/filter, accessible controls, photo and complete history. Update data and HTML consistently; use website/index.html as the only website source; generate offline copy only on request. Check desktop/mobile, console errors, links, certificate count, 20 duties, absent old link and job-specific files. No public deployment of private-share build.
- Certificates: record metadata and source link; keep one original copy in local-only/certificates/ and retain the owner-controlled Drive link. Do not silently edit certificate content.
- Repository: update README, master profile and changelog when facts change; do not bundle old versions or QA images; use Git history for versioning; review `git status` and staged diff before commit. Do not automatically push or publish. Explain blockers and untested items.

## Output / QA
Deliver requested artifact(s) plus concise change summary, source provenance, exact file links, and tests actually run. Do not invent ATS scores or imply a GitHub push, issuer check, browser test, or live deployment happened if it did not. Confirm no data regression (9/7/4, 11 certificates, all projects), privacy and working links. Use a new version label and Git history for changes; do not retain duplicate archives in this lean workspace.

## V6 regression rules
Preserve the dedicated Web Programming section, Hikari live/source links, Data Analytics section and all 20 duties and 11 credentials. Regenerate the single general downloadable PDF under website/ whenever master profile changes; verify PDF links and text. Never link role-specific applications from the website.

## V6.1 backup preservation
Keep all 10 original certificate files (11 certificates) and 2 original employment letters in `local-only/`. Do not split D38.pdf into redundant PDFs. Deduplicate by SHA-256 without altering original files. Exclude payslips unless separately requested. Preserve private backup files on future updates, but never stage them in the ordinary repository or embed in the website.
