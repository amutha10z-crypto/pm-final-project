# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist, Attacks the biggest chunk (14.6 min) |
| Persona | A frontline fleet coordinator at an enterprise customer who manages real-time deliveries and routes throughout the shift. |
| Expected outcome | Improve coordinator productivity and satisfaction, increase adoption and workflow completion, reduce customer frustration and ultimately improve customer retention while lowering churn risk. |
| Primary success metric | Reduce daily time lost to manual workarounds from 31 minutes to less than 15 minutes per coordinator. |
| Baseline rate | 14.6 minutes |
| Guardrail metric | Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy. |
| Guardrail boundary | Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy. |
| Second guardrail | · |
| Minimum Detectable Effect | - 5 min |
| Sample size per arm | 2070 |
| Traffic split | 50 / 50 |
| Test duration | 15 days |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** RouteLogic has become too complicated  and the time-consuming for daily needs, so the coordinator keeps switching between RouteLogic, spreadsheets. Google Maps. phone calls and competing apps to manage live deliverables.
- **Variant (B):** ### Functional requirements
- 1. Route, vehicle, and driver auto-populate from live shift data.
- 2. The checklist is a single form with no extra steps.
- 3. One click submits and logs the checklist.
- 4. Each submission gets a timestamp.
- 5. Submission is blocked if a required item is blank.
- **Held constant (isolation check):** Same RouteLogic application version and platform.
Same route planning and recommendation engine.
Same dispatch management functionality and workflows.
Same notification settings and communication channels.
Same user onboarding, training and support.
Same fleet data, customer configurations and access permissions.
Same user roles and responsibilities.
Same operating conditions and experiment duration.
Same performance measurement methodology and success criteria.

## Hypothesis
> I believe that One-Click Compliance Checklist, Attacks the biggest chunk (14.6 min) for A frontline fleet coordinator at an enterprise customer who manages real-time deliveries and routes throughout the shift. will result in Improve coordinator productivity and satisfaction, increase adoption and workflow completion, reduce customer frustration and ultimately improve customer retention while lowering churn risk., as measured by a - 5 min change in Reduce daily time lost to manual workarounds from 31 minutes to less than 15 minutes per coordinator. within 15 days. We will protect Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy. throughout the test.

## Shipping criteria
> We will **ship** if Reduce daily time lost to manual workarounds from 31 minutes to less than 15 minutes per coordinator. improves by ≥ - 5 min at p < 0.05 and Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy. does not reach Maintain or improve core dispatch feature adoption and route-assignment performance, ensuring simplification does not negatively impact dispatch efficiency or operational accuracy. after 15 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 15 days, no results reviewed before this date.
