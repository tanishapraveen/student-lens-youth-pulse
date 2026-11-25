# Student Lens: Youth Pulse

**Student-led civic technology prototype for youth participation in local decision-making.**

Youth Pulse is an interactive concept for helping high school students share ideas about their community and giving city staff a structured way to review that feedback. The current prototype is built around an illustrative **Plano, Texas** pilot.

> **Status:** Working demonstration / proposed pilot — **not** an official City of Plano service. No real survey submissions, votes, or personal data are transmitted to a city agency by this repository's demo.

## What the prototype demonstrates

- **Monthly pulse:** A six-question, topic-based student survey. The sample focuses on after-school activities and spaces.
- **Idea board:** Sample student ideas with category filters and support interactions.
- **Staff preview:** An illustrative summary/report view showing how findings could be presented to a city team.
- **Community safeguards (proposed):** Clear participation guidelines, staff oversight, and review of submissions before public display in a future live pilot.
- **Accessible explanations:** Simple language describing how student input could be collected, summarized, and considered.

All numbers shown in the interface and the sample report are **fictional demonstration data**, not measurements of actual student opinions.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript
- Static sample data in `pulse-data.js`

This version does **not** include a production backend, database, authentication, moderation service, or real reporting pipeline.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Try the survey, filter the idea board, and open the staff preview.

The prototype is a static front end and does not need a server or build tool for its core demonstration.

## Repository structure

```text
.
├── index.html                         # Page structure and prototype copy
├── style.css                          # Styles and responsive layout
├── app.js                             # Survey, idea-board, and demo interactions
├── pulse-data.js                      # Fictional example survey/idea data
└── Youth-Pulse-Plano-Sample-Report.pdf # Illustrative staff report
```

## Privacy and important limitations

- Survey responses and idea support in this demo are held **in browser memory** and reset when the page reloads.
- The **staff preview toggle is a demonstration feature**, not an access-control or security boundary.
- The attached PDF is a **fixed sample report**; it is not updated by clicks or submissions.
- There is no identity verification, persistence, anti-duplicate-vote enforcement, or production moderation workflow yet.
- A real pilot would require explicit policies and technical safeguards for student privacy, youth eligibility, moderation, accessibility, and authorized staff access, as well as city approval.

## Proposed next steps

1. Confirm pilot scope, governance, and approval with city stakeholders.
2. Agree on survey topics and review procedures with designated staff.
3. Prototype secure data storage, privacy-first participation controls, and content moderation.
4. Build a reproducible reporting pipeline with transparent aggregation.
5. Conduct usability and accessibility testing before any live launch.

## About

Designed and developed by **Tanisha Praveen** as part of **Student Lens**, an initiative to create more meaningful opportunities for students to contribute their perspectives to civic decisions.

**This is an independent student project.** Mentions of Plano describe a *proposed* pilot and do not imply official city endorsement.
