# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A frontline fleet coordinator at an enterprise customer who manages real-time deliveries and routes throughout the shift.
- **Primary metric:** the leading indicator that tells you the gap is closing: Reduce daily time lost to manual workarounds from 31 minutes to less than 15 minutes per coordinator.
- **Moment of misery:** Moment of misery / red flag #1 (e.g., “user gave up after 3 tries”): Choice overload + poor recommendations → users leave without watching Moment of misery / red flag #2: Playback failures and buffering crashes → users switch to another app Moment of misery / red flag #3: Broken cross-device continuity (My List & Resume) → users cannot continue content
- **Guardrail:** Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 2 | Quick Win | Now | Attacks the biggest chunk (14.6 min); scope to one pre-filled form |
| B2 Smart Daily Report Auto-Fill | 4 | 4 | Major Project | Next | Strong for the metric, but AI is too heavy for a 4-week pilot. |
| B3 Shift Handoff Wizard | 5 | 2 | Quick Win | Now | Saves ~6.8 min/day of the 31-min gap; guided flow is small. |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut | Too big for 2 engineers; revisit after B1 and B3 |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Later | Cheap polish; fold into B3 if time allows. |
| B6 Driver Alert Notifications | 3 | 2 | Fill-In | Later | Helpful, but doesn't cut manual workarounds. |
| B7 Contextual AI ETA Display | 2 | 3 | Time Sinker | Cut | The 11% adoption suggests low trust, not a workaround problem. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Serves execs, not the frontline persona. |
| B9 Compliance Audit Trail Export | 2 | 2 | Fill-In | Later | Serves complains and Sales, not the coordinator's daily friction. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | Doesn't move the metric |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, Attacks the biggest chunk (14.6 min); scope to one pre-filled form
- **B3 Shift Handoff Wizard**, Saves ~6.8 min/day of the 31-min gap; guided flow is small.

### NEXT, GA Release (weeks 5-8)
- **B2 Smart Daily Report Auto-Fill**, Strong for the metric, but AI is too heavy for a 4-week pilot.

### LATER, backlog
- **B5 Step Progress Indicator**, Cheap polish; fold into B3 if time allows.
- **B6 Driver Alert Notifications**, Helpful, but doesn't cut manual workarounds.
- **B9 Compliance Audit Trail Export**, Serves complains and Sales, not the coordinator's daily friction.
- **B10 In-App Coordinator Training**, Doesn't move the metric

### ✂ Cut List
- **B4 Mobile-First Coordinator Dashboard**, Too big for 2 engineers; revisit after B1 and B3
- **B7 Contextual AI ETA Display**, The 11% adoption suggests low trust, not a workaround problem.
- **B8 Fleet Analytics Manager View**, Serves execs, not the frontline persona.
