# Talk track (about 3:00, read on phone)

Pace: ~130 words/min. Bold = action. Don't read the stage directions aloud.

## 0:00 Slide 1 (20 s)

"Exposure is what a bank could lose if a borrower and everyone tied to it
failed. Regulators cap it per connected group. To know how close you are, you
need balances from the ledger *and* ownership from a graph. Normally someone
sees both in the clear. We built a check where nobody does."

## 0:20 Slide 2 (25 s)

"Neo4j works out the group and which loans count. It never sees a balance. The
Niobium Fog adds everything up, encrypted. The bank's key service decrypts one
thing: a band, from Low to Breached. Never an amount."

## 0:45 DEMO (1:45)

**Ask:** "What's our exposure to the Acme group?"

"Nine companies, 46 items. Moderate. Computed on the Fog, about 18 seconds."
*(Talk over the wait: "That's real FPGA hardware, on encrypted data.")*

**Run:** `./scripts/demo.sh show` *(point at the 2 evidence types)*

"Here's the point. What counts as exposure isn't hardcoded. It's in the graph."

**Run:** `./scripts/demo.sh add`

"The head of credit risk says undrawn credit lines now count, at 50%. One Cypher
edit, dated and approved."

**Ask:** "Ask again, and why did it change?"

"Elevated. Same encrypted program. Only the graph's selection changed, and the
agent can explain why."

**Ask:** "What if Acme Holdings buys 60% of Delta Holdings?"

"Breached, at 1.13 times the limit. And that was a what-if, before any deal."

## 2:30 Slide 3 (30 s)

"Exposure isn't a field. Changing the definition is a graph edit, with an audit
trail, and the cryptography doesn't change. An auditor can decrypt the itemized
report with a separate key. Next, threshold decryption, so neither the bank nor
the auditor can open the book alone. Thanks."

---

## If something goes wrong

- Fog slow or fails: re-record that take; `./scripts/demo.sh prep` warms it first.
- Band not as expected: `./scripts/demo.sh status`, then `show`.
- After recording: `./scripts/demo.sh remove`.

## Before you hit record

1. `./scripts/demo.sh prep`
2. Phone propped beside the screen, brightness up, auto-lock off
3. Do one dry run to time it. Cut slide 2 first if you're over.
