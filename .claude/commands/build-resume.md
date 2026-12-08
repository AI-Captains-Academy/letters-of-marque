---
description: Build or optimize a resume tailored to a specific target role
argument-hint: [job-target-slug (optional)]
allowed-tools: [Task, Read, Write, Edit, Glob]
---

You are building a tailored resume for the captain of this rig.

## Pre-Flight (drop anchor if missing)

Verify all prerequisites:

1. The captain's profile: `profile/profile.md` (REQUIRED)
2. Skill manifest: `profile/skills.md` (REQUIRED)
3. Keyword brief: `vessels/{job-slug}/keywords.md` (REQUIRED)

If any are missing, the vessel stays in port:
- Profile missing → Run `/consult` first
- Skills missing → Run `/skill-inventory` first
- Keywords missing → Run `/analyze-job` first

Check for an existing resume: `profile/existing-resume.*`

## Execution

### Phase 1: Shipwright

1. Load all intelligence files
2. Select the appropriate resume structure (chronological / hybrid / executive)
3. Build section by section:
   - Header
   - Professional Summary (placeholder; the Signal Officer will polish)
   - Core Competencies
   - Work Experience (STAR-CAR accomplishments)
   - Education
   - Certifications (if applicable)
4. Apply the ATS compliance checklist
5. Enforce length guidelines

Save the draft to: `vessels/{job-slug}/resume.md`

### Phase 2: Signal Officer

1. Polish the Professional Summary
2. Write a tailored Cover Letter
3. Write the LinkedIn About section (first time only, or update if needed)

### Phase 3: Quartermaster

1. Run the full inspection checklist
2. Validate keyword coverage
3. Check accomplishment quality
4. Flag any issues with routing instructions

## Output Files

All job-specific artifacts stay in the vessel's directory:

- `vessels/{job-slug}/resume.md`
- `vessels/{job-slug}/cover-letter.md`
- `vessels/{job-slug}/qa-report.md`
- `profile/linkedin-about.md` (profile-level; one LinkedIn profile, updated per target role)

## Success Criteria

- [ ] All Tier 1 keywords present
- [ ] 60%+ of experience bullets are quantified
- [ ] No ATS anti-patterns
- [ ] QA report shows APPROVED status
- [ ] All output files saved

## Delivery to the Captain

Present the resume with a brief explanation of the key decisions made:
- Why this structure was chosen
- What keywords were prioritized and why
- What accomplishments were reframed and how
- Any gaps flagged and how they were handled

Close with:
> "The rig writes Markdown. Convert `resume.md` to .docx before you apply."
