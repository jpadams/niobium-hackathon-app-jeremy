# Slides (3 min video: 3 slides + live demo)

One idea per slide. Big text only. Paste each block as a slide.

---

## Slide 1: The problem (0:00)

# How much could we lose on one group of borrowers?

- **Exposure** = what the bank could lose if a borrower and everyone tied to it failed
- Regulators treat connected companies as **one borrower**, with a **cap** on that exposure
- Question: **how close are we to the cap?**
- Needs **balances** (the ledger) and **structure** (the graph). Today someone sees both in the clear

---

## Slide 2: How it works (0:25)

# Nobody holds both

| | Does | Never sees |
|---|---|---|
| **Neo4j** | Finds the group, picks the loans that count | Balances |
| **Niobium Fog** | Adds it all up, **encrypted** | Anything |
| **Bank key service** | Decrypts one answer | Balances |

**You get a band:** Low, Moderate, Elevated, Critical, Breached

---

## Slide 3 (show after the demo, 2:30)

# Exposure is not a field. It's a graph edit.

- Changing what counts = **one Cypher edit**, approved and dated
- The encrypted program **did not change**
- Auditor gets an itemized report under a separate key
- Next: **threshold decryption**, so neither side can open the book alone

---

## Live demo (0:50 to 2:30)

Terminal split: Claude Code on the left, `./scripts/demo.sh show` on the right.
