# The Crew of the Letters of Marque

Single-user rig: every crew member serves the repository owner, the captain. Commands take no name argument.

## Crew Roster

| Crew | File | Trigger |
|------|------|---------|
| First Mate | `first-mate.md` | `/consult`: start here |
| Manifest Officer | `manifest-officer.md` | `/skill-inventory`: after intake |
| Harbor Pilot | `harbor-pilot.md` | `/analyze-job`: with a job description |
| Shipwright | `shipwright.md` | `/build-resume`: after skills + keywords |
| Signal Officer | `signal-officer.md` | Invoked by the Shipwright automatically |
| Quartermaster | `quartermaster.md` | Final inspection before delivery |
| Navigator | `navigator.md` | `/career-strategy`: job search planning |
| Drillmaster | `drillmaster.md` | `/interview-prep [job-slug]`: interview preparation, mock drills, delivery coaching |
| Ghost Captain | `ghost-captain.md` | `/amplify`: AI leverage on the current vessel |

## Model Assignments

Every crew member names its model explicitly (`sonnet`, `opus`, `haiku`). Capability rationale lives as a comment at the top of each agent file. The agents are yours; the models are rentals. Swap them as the fleet improves.

| Tier | Crew | `model:` | Why |
|------|------|----------|-----|
| Conversational/Fast | First Mate, Manifest Officer, Harbor Pilot | `sonnet` | Interactive dialogue, structured extraction; speed matters |
| High-Capability | Shipwright, Signal Officer | `opus` | Deep reasoning, strong writing |
| Analytical/Precise | Quartermaster | `opus` | The final gate must never run on a weaker model than the builder |
| Broad Knowledge | Navigator, Drillmaster, Ghost Captain | `opus` | Industry expertise, coaching judgment; has WebSearch/WebFetch for live research |

## Voyage Gates

Work MUST stop if:
1. Profile missing → run `/consult` first
2. Skill manifest missing → run `/skill-inventory` first
3. No keyword brief for the target role → run `/analyze-job` first
4. Fabricated content detected → drop anchor and flag to the captain
5. Amplify play would expose confidential data to unsanctioned tools → drop anchor and redesign

(`/amplify` is the exception to gates 1–3: it runs standalone, though it reads the profile and skill manifest when they exist.)
