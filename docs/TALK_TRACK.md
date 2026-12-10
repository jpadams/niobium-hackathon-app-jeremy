# Talk track (about 3:00, read on phone)

Matches the deck: `~/src/experience-deck`, branch `fhe-demo`, `src/fhe.tsx`.
Pace ~130 words/min. **Bold** = action. Don't read stage directions aloud.

## 0:00 Title (10 s)
"Exposure is not a field. The graph decides what counts. The Fog does the math blind."

## 0:10 The business question (25 s)
"How close are we to our exposure limit on the Acme group? Exposure is what a
bank could lose if a borrower and everyone tied to it failed, and regulators cap
it per connected group. Two halves: *who is Acme* is a graph question. *How much
they owe* is the sensitive part. Neo4j does the first. The Fog does the second,
encrypted." **(click)**

## 0:35 What counts is graph data (25 s)
"Exposure is a concept in the graph. It comprises evidence types, each with a
factor: drawn loans, guarantees. Salesforce, SAP, PagerDuty would be the same
engine, other slices." **(click: undrawn lines light up)** "Adding one is a
graph edit, not a crypto change."

## 1:00 Privacy model (30 s)
"Six parties. Nobody holds the money *and* the selection." **(click)** "The
analyst sees a band. The auditor sees the books." **(click)** "The server
refuses keys, the key service refuses subtraction."

## 1:30 How it works (20 s)
"Cypher picks the loans, we encrypt with public keys, the Fog sums balance times
weight, blind. Out comes a band, or line items for the auditor."

## 1:50 LIVE (35 s)
**Ask:** "What's our exposure to the Acme group?" -> Moderate (~16-18 s;
talk over it: "real FPGA, encrypted data")
**Run:** `./scripts/demo.sh add` -- "Head of credit risk: undrawn lines now count at 50%."
**Ask:** "Ask again, and why did it change?" -> Elevated. "Same encrypted program."
**Ask (if time):** "What if Acme Holdings buys 60% of Delta Holdings?" -> Breached, 1.13x.
Optional graph view: `./scripts/demo.sh show`

## 2:25 Results (15 s)
"Exact to the cent, about 16 seconds a question."

## 2:40 Caveats and next steps (12 s)
"Synthetic data. Next: threshold decryption, so no one party opens the books."

## 2:52 Takeaway (8 s)
"The graph decides what counts. The Fog computes it blind."

---

## If something goes wrong
- Fog slow or fails: `EXPOSURE_MODE=cpu`, or show rehearsal output.
- Band not as expected: `./scripts/demo.sh status`, then `show`.
- After recording: `./scripts/demo.sh remove`.

## Before you hit record
1. `./scripts/demo.sh prep`
2. Phone beside the screen, brightness up, auto-lock off
3. One dry run to time it. If over, trim How it works first.
