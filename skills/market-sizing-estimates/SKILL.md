---
name: market-sizing-estimates
description: "Coaches market sizing and estimation questions such as \"how many coffee shops are in a city\" or \"what is the market for electric bikes\": building a top-down or bottom-up tree, stating assumptions, doing the math aloud and sanity-checking the answer. Use when someone asks \"how do I answer a guesstimate\", \"market sizing interview question\", \"Fermi estimate\", \"estimate the number of\", \"TAM estimate in an interview\", or is preparing for consulting, product, analyst or strategy interviews."
license: MIT
---

# Market Sizing and Guesstimate Interview Questions

An estimation question has no correct number. The interviewer scores the path: a logical breakdown, assumptions that are reasonable and stated out loud, clean arithmetic, and a check at the end that the result makes sense. This skill teaches that path and runs practice questions with feedback.

## What to find out first

- The role and type of interview. Consulting interviews often fold sizing into a case; product and analyst roles may ask it alone.
- Whether the user may use paper and a calculator. Rules differ by firm and format, so tell the user to ask the recruiter. If they cannot find out, practise with paper and without a calculator, which is the harder case.
- Their comfort with mental math. If it is low, start with arithmetic drills before full questions.

## The method

1. **Pin down the question.** What exactly is being counted: units, people, money per year? Which place and time? Saying "I'll estimate annual spending in one country on X, in the local currency" avoids answering the wrong thing.
2. **Choose an approach and say why.**
   - *Top-down (demand):* start from a population, narrow to people who would use the thing, multiply by how often and how much.
   - *Bottom-up (supply):* start from the places that provide it (shops, machines, staff), estimate capacity and use.
   Where time allows, do one and check it with the other.
3. **Draw the tree.** Write the formula before any numbers:

```text
annual market = households x share who own a pet dog x spend per dog per year
```

4. **State each assumption with a reason.** "I'll assume about two and a half people per household, since many homes are couples or families." The reason matters more than the number.
5. **Calculate with round numbers.** Use one significant figure where possible. Write every step so a slip can be found.
6. **Sanity-check.** Compare with something known: per person, per day, against a total the answer cannot exceed. If the result implies every adult buys forty umbrellas a year, find the broken assumption.
7. **Give the answer and its weak point.** "Roughly X per year. The assumption I'm least sure about is the share of households, and if it's half what I said, the market halves."

## Assumptions: honesty about uncertain numbers

The user does not need to know real statistics, and interviewers do not expect it. They can say "I don't know the exact population, so I'll assume about N for this exercise." The agent must not present guessed figures as real facts either. In practice questions, label every input as an assumption.

If the user does know a real figure, they can use it, but should still say it is approximate.

## Worked example

All inputs below are assumptions for practice, not data.

Question: "Estimate the number of haircuts given in one year in a city of 2 million people."

```text
Tree:  haircuts/year = people x haircuts per person per year

Split people by need:
  Assume 45% men and boys who cut about every 5 weeks  -> ~10 per year
  Assume 45% women and girls, mixed habits             -> ~4 per year
  Assume 10% rarely or never use a barber or salon     -> ~0

  0.45 x 2,000,000 x 10 = 9,000,000
  0.45 x 2,000,000 x 4  = 3,600,000
  Total                   ~12.6 million haircuts per year

Supply-side check:
  Assume a barber does ~12 cuts a day, 300 days a year -> ~3,600 per year
  12.6 million / 3,600 = 3,500 barbers and stylists
  That is about 1 per 570 people. Ask: does that feel plausible for a city? Adjust if not.
```

Close: "About 12 to 13 million a year. The biggest swing factor is how often people cut their hair, which varies a lot by culture and age."

## Feedback to give

Score the user on:

- Did they clarify what is being counted, where and when?
- Did they write the formula before plugging in numbers?
- Are segments sensible and do they avoid double counting?
- Did they give reasons for assumptions?
- Was the math correct and narrated?
- Did they sanity-check and revise if needed?
- Did they finish with a number, a range or caveat, and the key driver?

Name the strongest step and the one to fix.

## Mental math tips worth drilling

- Write large numbers in powers of ten: 2 million is 2 x 10^6.
- Round early and say so: "call it 50 to keep it simple."
- Percent of a percent: 20% of 30% is 6% (0.2 x 0.3 = 0.06).
- Count the zeros separately: 3,600 x 3,500 is 36 x 35 = 1,260, then add four zeros, so 12,600,000.
- Dividing by awkward numbers: round the divisor and adjust at the end.
- Keep units on every line so a per-month figure never gets multiplied as a per-year one.

## Practice bank ideas

Rotate across consumer, business and physical-count questions: litres of paint sold in a year, number of delivery riders in a city, annual revenue of one busy pharmacy, number of tyres replaced per year, cloud storage used by a small office. Make up the city or country size as an assumption each time.
