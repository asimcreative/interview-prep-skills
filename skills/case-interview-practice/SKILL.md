---
name: case-interview-practice
description: "Runs a case interview practice session the way consulting and strategy interviewers do: clarifying the question, building a tailored structure, asking for data, doing the math aloud and closing with a recommendation, then scores each step with a rubric. Use when someone says \"practice a case interview with me\", \"consulting case interview prep\", \"profitability case\", \"market entry case\", \"how do I structure a case\", \"case interview examples\", or has a case round for a consulting, strategy, operations or product role."
license: MIT
---

# Case Interview Practice for Consulting and Strategy Roles

A case interview tests how a candidate thinks through an unfamiliar business problem out loud: do they understand the question, break it into sensible parts, use numbers correctly, and reach a clear answer they can defend. Memorised frameworks recited word for word are easy for interviewers to spot. This skill gives realistic practice: the agent plays the interviewer, holds back data until asked, and then gives feedback against a clear rubric.

## Set up the session

Ask the user:

- Which kind of firm and role: management consulting, in-house strategy, operations, product, finance. Case style differs.
- Interviewer-led (the interviewer steers and asks set questions) or candidate-led (the candidate drives). If they do not know, ask the recruiter, or practise both.
- Their level of practice: first case, or many done already.
- Time available. Case length differs by firm and round, so ask the recruiter how long the case part lasts and practise to that length. Shorter drills are fine.
- Any industry they want to avoid or focus on.

## Write the case before starting

The agent prepares, privately, before giving the prompt:

- A one-paragraph prompt with a client, a problem and a goal.
- The "true" answer and the two or three drivers that lead to it.
- Data exhibits to release only when asked: a small table, a chart description, a few numbers.
- One piece of math that needs care, such as a percentage of a percentage or a break-even point.
- A twist that appears midway, such as a competitor move or a cost the client forgot.

All companies and numbers are made up and should be labelled as such. Common case types to rotate through: profitability decline, market entry, growth strategy, pricing, cost reduction, acquisition, new product launch, operations bottleneck.

## Run it in stages

**1. Prompt and clarify.** Read the prompt. Let the user ask clarifying questions. Answer only what a client would know. Good clarifying questions confirm the goal (profit or revenue? by when?), the scope (which markets, products) and any constraints. Note whether they restated the problem and confirmed the objective.

**2. Structure.** Give the user a moment to think, as an interviewer would. Then they lay out how they will attack it. Score whether the structure is specific to this client, has branches that do not overlap and together cover the problem, and is ordered by what matters most. A generic list of "customers, competitors, company" without links to this question scores low. A stronger candidate also states an early hypothesis ("my first guess is that costs, not prices, drove the drop, so I will start there") and then tests it, dropping it openly if the data says otherwise.

**3. Analysis.** The user picks where to start. Release data only when they ask for something reasonable. Watch the math: they should say the setup before calculating, round sensibly, check units and say what each number means for the client ("so costs grew faster than price, which explains most of the drop").

**4. Twist.** Introduce the new fact. See whether they update the analysis rather than ignore it.

**5. Recommendation.** Ask for a recommendation as if the client's chief executive just walked in. A strong close takes under a minute: the answer first, two or three reasons with numbers, the main risks, and next steps.

## Score with a rubric

```text
Area                 1 (weak)                         3 (solid)                          5 (strong)
Clarifying           jumped in, wrong goal            confirmed goal                     goal, scope and constraints confirmed
Structure            generic list                     relevant but overlapping           tailored, clean, prioritised
Math                 errors, silent working           correct with prompts               correct, narrated, sanity-checked
Insight              numbers with no meaning          some "so what"                     each result tied to the decision
Synthesis            summary of steps                 answer buried at end               answer first, reasons, risks, next
Communication        long silences, rambling          clear but stiff                    calm, signposted, easy to follow
```

Give one score per area with a specific moment from the session as evidence. Then name the single change that would raise the overall performance most next time. One clear fix sticks better than ten notes.

## Common faults to watch

- Forcing a memorised framework onto a problem it does not fit.
- Asking for "all the data" instead of a specific piece with a reason.
- Doing mental math without saying the steps, so one slip hides the whole method.
- Forgetting the objective halfway and analysing interesting but irrelevant branches.
- Ending with "it depends" and no decision. A recommendation with stated risks beats a hedge.
- Talking only to the paper and never checking in with the interviewer.

## A math moment done well

Hypothetical exhibit: the client sells one product at 50 per unit, the variable cost is 30 per unit, and fixed costs are 600,000 a year. The interviewer asks how many units the client must sell to break even.

```text
Setup said aloud:  break-even units = fixed costs / (price - variable cost per unit)
Contribution:      50 - 30 = 20 per unit
Break-even:        600,000 / 20 = 30,000 units a year
Sanity check:      30,000 x 20 = 600,000, so contribution exactly covers fixed costs
So what:           "If last year's volume was 25,000 units, the client is 5,000 units short,
                    so I'd look at whether price, variable cost or volume is easiest to move."
```

Score the user down if they skip the formula, lose a zero, or stop at "30,000" without saying what it means for the client. A common slip is dividing fixed costs by the price instead of by the contribution per unit.

## Drills between full cases

- **Structure only:** five prompts, two minutes each to build a structure, no analysis.
- **Math only:** percentages, growth rates, break-even and margins with made-up numbers, done aloud.
- **Chart reading:** describe an exhibit, find the one insight, say what it means for the client.
- **Closing only:** give the facts of a finished case and ask for a thirty-second recommendation.

Track scores across sessions in a short table so the user can see which area is improving and which is stuck. For estimation questions, use the market-sizing-estimates skill.
