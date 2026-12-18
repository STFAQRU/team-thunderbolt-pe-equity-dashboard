# Show Access Gaps on the Dashboard — Readable Implementation View

Task: proj/TS5320 — Show access gaps on the dashboard
Live prototype: https://muse.ai/s/pe-equity-check-dashboard-gq6xkxnpxxtk1k/apDS0lh3iN9FTurJkR5fLjFvU0AihWL-Jq5LQ7iFIJk
Implementation file: pe-equity-check-dashboard.html
Data: simulated aggregate records, Grades 6–9, girls vs boys. No student names, IDs, photos, or individual scores. Groups under 5 suppressed.

## How to read this dashboard
- Each card, chart, and table row names the measure; charts and the table also name the grade.
- Values compare girls' and boys' shares against a 50% equal-share benchmark.
- The gap is shown in percentage points with a severity word (for example, large/moderate).
- A difference shows where to look closer; it does not prove why the difference happened.
- Students are never named or ranked; only group aggregates are compared.
- Understandable without colour alone: girls use solid bars, boys use striped bars, and every bar/card/table cell is labelled in words with percentages and gap numbers.

## Five measures compared by grade and gender
| Measure | What is compared | Overall gap |
|---|---|---:|
| Playground space | Share of main-court/playground space used | 29 points |
| Equipment | Equipment sets actually in use mid-period | 24 points |
| Activity time | Share/minutes of period actively moving | 14.8 points |
| Leadership | Share of captain/referee/scorer/demo roles | 37.5 points |
| Competitions | Share of competition entries/places | 28 points |

## Competitions by grade (simulated)
| Grade | Girls | Boys | Gap |
|---|---:|---:|---:|
| Grade 6 | 42% | 58% | 16 points |
| Grade 7 | 38% | 62% | 24 points |
| Grade 8 | 34% | 66% | 32 points |
| Grade 9 | 30% | 70% | 40 points |
| Overall | 36% | 64% | 28 points |

## Views in the implementation
- Gap cards: one per measure with girls vs boys values, gap points, and severity word.
- Switchable chart: choose any of the five measures; bars are labelled by grade and gender with percentages, plus a 50% equal-share line.
- Full table: every measure by grade with girls value, boys value, gap, and severity.
- Plain-language “What this shows” summary and “How to read this dashboard” guide.
- CSV download of the simulated aggregate table; reset to sample data.

## Done-when check
The dashboard compares simulated records by grade and gender across all five measures, with labels explaining what each comparison shows: yes.
