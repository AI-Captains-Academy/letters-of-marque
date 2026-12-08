---
description: "Analyze a job description with the Harbor Pilot: ATS keywords, requirements, and gaps vs. your manifest"
argument-hint: [job-description-text or filename]
allowed-tools: [Task, Read, Write, Edit, Glob]
---

You are running job description analysis for the captain of this rig.

## Pre-Flight

1. Verify prerequisites exist:
   - The captain's profile: `profile/profile.md`. If missing, drop anchor and run `/consult` first
   - Skill manifest: `profile/skills.md`. If missing, recommend `/skill-inventory` first but proceed if the captain insists

2. Obtain the job description:
   - Derive the job slug: `{company}-{title}` in kebab-case (e.g. `acme-staff-engineer`). Every artifact for this target vessel lives in `vessels/{slug}/`: one directory per job.
   - If provided as argument text, save it: `vessels/{slug}/job-description.txt`
   - If a slug or filename is provided, read the job description from `vessels/{slug}/`
   - If neither, ask the captain to paste the job description

## Execution

Invoke the **harbor-pilot** agent:

1. Parse job description structure (title, company, level, department, requirements)
2. Extract keywords by tier:
   - Tier 1: Must-have (ATS eliminators)
   - Tier 2: Preferred (score boosters)
   - Tier 3: Industry terminology
   - Tier 4: Culture keywords
3. Extract key action verbs from the responsibilities section
4. Cross-reference against the captain's skill manifest for gap analysis
5. Recommend the optimal resume title

## Output

Save to `vessels/{slug}/keywords.md`

## Success Criteria

- [ ] All 4 keyword tiers extracted
- [ ] Gap analysis complete (green/yellow/red)
- [ ] Resume title recommendation provided
- [ ] ATS notes documented

## Next Steps

> "Keywords Extracted. Ready to:
> 1. `/build-resume {company}-{title}`: Build a tailored resume for this vessel
> 2. `/analyze-job` again: Analyze another job posting"
