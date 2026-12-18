# Teacher Equity-Check Form — Readable Implementation View

Task: proj/TS5320 — Build the teacher equity-check form
Live prototype: https://muse.ai/s/pe-equity-check-dashboard-gq6xkxnpxxtk1k/apDS0lh3iN9FTurJkR5fLjFvU0AihWL-Jq5LQ7iFIJk
Implementation file: pe-equity-check-dashboard.html (section: “Add a class observation”)

## Visible simulated-data label
The form/dashboard is labelled: “Simulated aggregate sample data — no individual students.” Added observations are session-only in the prototype and are not saved or sent anywhere.

## What the teacher enters (aggregate only)
- Date of observation
- Grade (6, 7, 8, or 9) and section
- Period length in minutes
- Girls present and boys present as group totals only
- Main-court/playground space share for girls (slider, %)
- Equipment sets used by girls and by boys
- Average active minutes for girls and for boys
- Leadership roles held by girls and by boys (captain/referee/scorer/demonstration roles)

## Labels and measures
- Playground space: share of main-court area used, averaged over observation points; fair looks like about 50/50.
- Equipment access: sets actually in use mid-period; fair looks like matched sets by group.
- Activity time: minutes/percentage of period actively moving; fair looks like similar active time by group.
- Leadership roles: share of captain/referee/scorer/demo roles; fair looks like about 50/50 over time.
- Categories/measures are defined in one measures list in the implementation, so labels, units, and benchmarks are easy to update.

## Validation and safety rules
- No student name, photo, ID, individual fitness result, health information, or sensitive detail is asked for.
- Grade is restricted to the listed grades; counts/minutes are numeric group totals.
- Observations with fewer than 5 girls or fewer than 5 boys are not added (small groups suppressed).
- Space share is entered as a percentage slider; active minutes are checked against the period context.
- After submitting, the teacher sees an “Observation result” and the dashboard gaps/table update live, so the record can be reviewed immediately.

## Phone usability
- Single-column stacked layout on phone, large tap targets, section navigation (Dashboard / Actions / Add observation / Measures & safety).
- Tested at mobile size (390px) with no horizontal overflow or unreachable controls.

## Done-when check
A teacher can enter and review simulated aggregate records for each measure, grade, and gender without entering student names or health information: yes — form fields above, live dashboard review, simulated-data label visible.
