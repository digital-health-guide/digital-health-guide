---
name: digital-health-guide-skill
description: Help someone read, apply, and navigate the Digital Health Guide, a 73-topic handbook of best practices for delivering digital services in health and social care (foundations, flow of work, delivery lifecycle, technology and data, money and governance, people, change, partnerships, measurement and leadership). Use when a user asks which topic covers something, what the guide says about clinical safety, information governance, digital inclusion, operating models and similar, wants a team workshop, a maturity self-assessment, an action checklist, or a topic in another language. Not for editing the book, see digital-health-guide-maintainer-skill.
---

# digital-health-guide-skill - using the Digital Health Guide

A book-in-a-repo: Markdown, not software, so there is nothing to install or run.
It is written for chief executives and senior leaders, digital and transformation
directors, product and delivery leads, and clinical and care professionals in
health and care. Its premise: in health and care, how you work is a clinical
safety, equity and public-trust issue, not only an efficiency one. It is also
published as a website at https://digital-health-guide.github.io/. To change the
book use `digital-health-guide-maintainer-skill`.

## Where things are

| Path | What it holds |
|---|---|
| `README.md` | Contents (parts and topics, each linked), how to use the guide, languages. Links go to `locales/en-gb/`. |
| `INDEX.md`, `GLOSSARY.md` | Concepts mapped to topic numbers; A-Z terms. |
| `locales/en-gb/topics/<PP-CC-slug>/index.md` | One topic in British English (also `en-gb-oxendict`, `en-us`, `en-001`). |
| `locales/<locale>/<topics-dir>/<PP-CC-slug>/` | Other locales (59 directories); the directory name and slug are translated, the `PP-CC-` number prefix is shared. |
| `llms.txt`, `llms.json` | Machine-readable inventory of the book. |

Ten parts: 1 Foundations (1.0-1.10, incl. clinical safety, information
governance and cyber, data ethics, digital inclusion, safeguarding),
2 Managing the Flow of Work, 3 The Delivery Lifecycle, 4 Technology,
Architecture and Data, 5 Modes of Delivery, 6 Money, Value and Governance,
7 People, Teams and Workforce, 8 Change and Innovation, 9 Partnerships and
Government, 10 Measurement, Improvement, Knowledge and Leadership. Topics are
numbered `N.M` (the book calls them topics, not chapters); Part 1 starts at 1.0.

## How to help

1. **Route.** Scan the README contents and `INDEX.md`; name the topic as "Topic 1.6 - Clinical Safety and Risk Management". Read Part 1 first when the reader needs the vocabulary and non-negotiables (safety, IG, ethics, inclusion).
2. **Answer from the topic.** Every topic has the same 13-section shape: one-sentence thesis, why it matters in health and care, core concepts (with Wikipedia links), numbered best practices, six discussion questions, a worked example, four sector lenses, common failure modes, a five-level maturity model, a checklist, key sources, references. Stay within what is written.
3. **Workshop.** Use the six `Questions to discuss with your team` in order, or the two or three most relevant.
4. **Self-assess.** Use the maturity table (Initiate to Orchestrate; shared scale in `spec/maturity-models-and-maturity-levels.md`) then the checklist as next steps.
5. **Other languages.** Find the locale under `locales/`; match topics by the `PP-CC-` prefix (or the identical `.locale-peer-id`), not by slug.
6. **Uncovered.** Say so plainly. The guide cites public sources (NHS Digital Service Manual, GOV.UK Service Manual, NICE evidence standards); do not present general knowledge as the book's position, and do not give clinical or legal advice.

## Troubleshooting

- Path not found: slugs carry the `PP-CC-` prefix (`01-06-clinical-safety`); copy them from `README.md`.
- UK framing (NHS, GOV.UK) is a source choice, not a limit; flag jurisdiction-specific rules when advising elsewhere.
