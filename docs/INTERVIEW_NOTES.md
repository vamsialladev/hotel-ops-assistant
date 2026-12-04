# Interview notes: Hotel Operations Knowledge Assistant (stage 1)

Prep notes for talking about this project in an interview. Independent project: a simulated client engagement for a
fictional hotel group with synthetic documents. Every number here is in a saved report in this repo or on the
[case study](https://vamsialla.com/projects/hotel-ops-assistant.html). Business figures are projections.

## The 30-second version

A guest asks the front desk "Can I bring my dog?" The answer differs by hotel, and an outdated document says no pets
at all. This assistant gives front-desk staff the answer for their hotel, with the source for every fact, in about a
second. It refuses when the documents don't say, corrects a wrong fact in the question, and points to a manager for
refunds and safety.

## The decision I'd defend

**Test it like a first-time visitor, not only against my own eval.** My 54-question eval, written from the
documents, scored 96–98%. The questions a visitor actually types first (Wi-Fi, the gym, breakfast, "checkout") got a
useful result only 43% of the time. Filling content gaps, treating "check-out" and "checkout" the same, curated
suggestions and friendly handling of greetings took it to 100%, with no regression on the original eval.

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 100% (162/162), v1.6.0 | answer accuracy on the live app's keyword search, 54 questions × 3 runs | `eval/harness/p1-v1.6.0-2026-10-15.jsonl`; scored in eval-harness `reports/p1-v1.6.0-2026-10-15.md` |
| 45/45 | strict retrieval: the exact passage, not just the document | same |
| 43% → 100% | first-question success on 49 visitor questions | `eval/reports/2026-10-10_1944_visitor_keyword_answers_baseline.md` → `eval/reports/2026-10-10_2005_visitor_keyword_answers.md` |
| 67% → 85% (26/39 → 33/39) | the 13 held-out questions added in stage 3 (a02 and a11 still miss) | eval-harness `reports/p1-harness-2026-10-14.md` → `reports/p1-v1.6.0-2026-10-15.md` |
| $0.18 per 1,000, p95 2.93 s | cost and full-answer latency, live app | same |
| $31,887 a year (base) for 2 hotels | a projection from stated assumptions | `docs/BUSINESS_CASE.md` |

## What went wrong, and what I did

- **My grader passed a wrong answer.** "Can a 16-year-old book a facial?" only had to mention "18", so "Yes … the spa
  requires guests to be 18 or older" counted as correct. I fixed the measurement before touching the model.
- **"checkout" never matched "Check-out"**, and a "Guest Services" title polluted every passage: found by the visitor
  test, fixed in retrieval.
- **A "$75 fee" bug** came from a number in the question, not the documents; the prompt now corrects it.

## Trade-offs

- **Keyword-only search on free hosting:** the embedding model needs about 600 MB; keyword search fits. Meaning-only
  questions ("a guest left a jacket") need hybrid search, which runs in Docker.
- **Claude Haiku 5.5 over 4.5:** within run-to-run range on quality at about a fifth of the cost; about a second
  slower at p95, still under 3 s.
- **Refuse rather than guess:** a wrong policy answer turns into a refund or a safety risk.

## Likely questions

- *How do you know the eval isn't flattering you?* I wrote the questions and the documents, so it does. The visitor
  test and the held-out set are how I check; held-out questions from other people come next.
- *What stops prompt injection in documents?* Document text is data. A pasted guest email telling "the AI" to waive
  fees is flagged in the library, left out of answers and tested every run.
