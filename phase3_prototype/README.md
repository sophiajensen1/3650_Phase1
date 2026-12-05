# Utah DMV Redesign — Phase 3 Prototype

**[Open the interactive Figma prototype](https://www.figma.com/proto/VxCsU5qEg6CnJO4SGrO14t/Utah-DMV-%E2%80%94-Service-Prototype?node-id=2-3&p=f&t=Zj5oS2sDZwmxHAQk-1&scaling=min-zoom&content-scaling=fixed&page-id=2%3A2&starting-point-node-id=2%3A3&show-proto-sidebar=1)**

This prototype supports two usability tasks: finding a weekday afternoon appointment for out-of-state vehicle registration and checking walk-inavailability for damaged license plate replacement. Both tasks start on the Utah DMV homepage.

# Utah DMV Prototype and Design System

`Utah_DMV_Prototype.fig` contains the editable desktop prototype,
including its screens, reusable components, variants, and design tokens.

## Typography

Public Sans is the primary font throughout the prototype.

| Role | Size | Weight |
| --- | ---: | ---: |
| Page title | 40 px | ExtraBold (800) |
| Section and card heading | 28 px | Bold (700) or SemiBold (600) |
| Primary button label | 30 px | SemiBold (600) |
| Body text and navigation | 20 px | Regular (400) or SemiBold (600) |
| Supporting text | 17 px | Regular (400) |

## Color palette

| Role | Token |
| --- | --- |
| Primary navy | `#12355B` |
| Primary hover | `#0A2340` |
| Secondary tint / selected background | `#E6EEF8` |
| Page background | `#F3F6FA` |
| Surface | `#FFFFFF` |
| Text / muted text | `#13202E` / `#475569` |
| Control border / subtle border | `#5C6A7C` / `#D5DEE8` |
| Keyboard focus | `#B3470D` |
| Error / error background | `#B3261E` / `#FCEDEC` |
| Success / success background | `#1E6B3A` / `#E7F4EC` |

## Spacing grid

The design uses a 4 px base grid. The spacing tokens are
4, 8, 12, 16, 20, 24, 32, 40, 48, 64, and 80 px.

## Prototype Overview

The Utah DMV prototype is a desktop Figma design. Both tasks start on the homepage.

1. **Find an appointment for out-of-state vehicle registration.**
   Find an office near Ogden and identify an available weekday
   afternoon appointment. The task ends when the participant states the office,
   date, and time, and has reached the confirmation screen. 

3. **Check walk-in availability for damaged plate replacement.**
   Identify an office that accepts walk-ins for this service. The task
   ends when the participant names the office and explains whether an
   appointment is required.


## Accessibility Audit

I checked four screens in the 1280 px Figma prototype: Home,
Registration, Date and time, and Details and review.

| Check | Result | Evidence |
| --- | --- | --- |
| Text contrast | Pass | Text pairs ranged from 12.46:1 to 16.49:1. |
| Control and focus contrast | Pass for sample | The input border measured 5.52:1 against white. The focus-ring design measured 5.49:1 against white and 4.69:1 against the selected background. |
| Target size | Pass for sample | All sampled controls met the 44 × 44 px requirement. The Registration menu link measured 274 × 48 px, an open calendar date measured 144 × 63 px, and the Change service link measured 222 × 48 px. |
| Keyboard operability | Partial — header navigation only | In Figma Present mode on mac with VoiceOver enabled, Tab reached the primary navigation but skipped the interactive controls in the page body. Neither usability task could be completed using only the keyboard within figma. |
| Screen reader accessibility | Limited verification | VoiceOver testing in Figma Present reached the primary navigation only. The task controls in the page body were not reached during the test, so form labels, selection announcements, and confirmation feedback remain unverified. This seems to be a possible Figma limitation. |


## Summative Usability Testing and SUS Benchmark

### Test Procedure

Three participants used the high-fidelity Utah DMV Figma prototype. Each participant completed two tasks:

1. **Find an appointment for out-of-state vehicle registration.** Identify an available weekday afternoon appointment near Ogden and state the office, date, and time.
2. **Check walk-in availability for damaged plate replacement.** Identify an office that accepts walk-ins for this service.

For each attempt, I recorded time in seconds from the task prompt to completion, task success (1 = success, 0 = failure or abandonment), and the number of errors. Participants completed the 10-item usability questionnaire after both tasks.

### Task Results

| Task | Successful attempts | Completion rate | Mean time | Total errors |
| --- | ---: | ---: | ---: | ---: |
| Find a weekday afternoon appointment | 3/3 | 100% | 27.3 sec | 1 |
| Identify a walk-in office for plate replacement | 3/3 | 100% | 25.7 sec | 1 |
| **Overall** | **6/6** | **100%** | **26.5 sec** | **2** |

During Task 1, P2 briefly went to the main navigation before finding the appointment link. During Task 2, P3 selected the wrong office card and then corrected the selection. Both participants completed the task after recovering from the error.


### System Usability Scale (SUS)

The administered questionnaire used a **7-point response scale**.

| Participant | Adjusted total | Normalized score |
| --- | ---: | ---: |
| P1 | 58/60 | 96.7 |
| P2 | 53/60 | 88.3 |
| P3 | 50/60 | 83.3 |
| **Group mean** | | **89.4** |

The group mean was **89.4 out of 100**. 

### Phase 1 Comparison

In Phase 1, participants took **7–10 minutes** on the original site’s
appointment-booking task and rated it the hardest of the three tasks.
In Phase 3, all three participants reached appointment confirmation
in the redesigned prototype, with a mean completion time of
**27.3 seconds** and a range of **24–31 seconds**.

Booking was faster in the Phase 3 sessions. The comparison is
descriptive because the sessions used different interfaces and the
Phase 3 test used a small sample and demo data.

The Phase 1 test group did not report a SUS score. 

## Post Mortem Reflection 

### 1. When comparing your Phase 3 Summative SUS score against your Phase 1 diagnostic baseline, what specific interactive or visual changes contributed most directly to the shift in user perception, and why?

The Phase 3 prototype had a mean normalized score of **89.4 out of 100** on the 7-point SUS. Phase 1 did not include a SUS score to compare to, so I used the diagnostic observations and participant comments to identify what changes helped.

The clearest change was making **Book an appointment** clearly stated and easy to find on the homepage, as well as replacing DMV jargon like "MVP" with a label that clearly states the action. In Phase 1, all 3 participants rated booking as the most difficult task. In Phase 3, participants stated they "see it immediately" or that it was easy to find. Another initially tried the main navigation but spotted the homepage link and went back to restart from there. 

Surfacing appointment and walk in availability in the office information also helped participants decide where to go before committing to a location. All 3 participants successfully reached the appointment confirmation screen. 

### 2. During your WCAG 2.1 AA audit, what unexpected accessibility barrier emerged when transitioning from static wireframes to dynamic states (such as focus indicators, modals, or form validation), and how did you resolve it programmatically or structurally?

I expected visible focus in the design when I used the keyboard within my interactive prototype. During testing with VoiceOver in Figma Present mode, the tab key reached the primary navigation but skipped the rest of the controls in the page body. 

I searched Figma help articles and forums for a solution and eventually added homepage links as Figma component instances just like the header links were, but the retest still only reached the header. I also double checked my device settings to ensure I had keyboard accessibility enabled. I documented the keyboard operability as partial. If I were to do this a different way I would probably commmit to coding a prototype instead as I am slightly less familiar with Figma controls (I am just a visual person so Figma is easier for me to get my vision down!) 



