---
name: job-description-decoder
description: "Reads a job posting and turns it into an interview prep plan: separates must-have from nice-to-have requirements, predicts the questions each line invites, and maps the user's evidence to each one with gaps marked and an honest plan for them. Use when someone pastes a job description and asks \"what will they ask me\", \"how do I prepare for this role\", \"what are they looking for\", \"do I meet the requirements\", \"I don't have all the qualifications\", or wants to match their experience to the posting."
license: MIT
---

# Job Description Analysis for Interview Prep

A job posting is the most direct hint the employer gives about what the interview will test. It is also noisy: copied boilerplate, wish lists, and requirements nobody fully meets. This skill reads it closely, decides what matters, and produces a short plan: the likely question areas, the user's best evidence for each, and the gaps to prepare for honestly.

## Collect the inputs

- The full posting text, not a summary. The order and wording carry information.
- The user's resume or a list of roles and achievements.
- Anything the recruiter said in emails or calls about the role, the team or the reason it is open.
- The interview format if known: how many rounds, who they meet, any case or task.

## Read the posting in passes

**Pass 1: the core job.** In one sentence, what is this person hired to get done in their first year? Look at the first lines of the responsibilities list and the job title. Write that sentence down; it anchors everything else.

**Pass 2: sort the requirements.** Make three groups:

- *Must-have:* repeated, listed first, phrased as "you have", tied to the core job, or a licence or legal requirement.
- *Strong plus:* specific tools or experiences that would shorten ramp-up time.
- *Wish list:* long trailing lists, "ideally", "bonus", items that seem copied from another role.

Tell the user that postings often list more than any one person has, and that a gap in the wish list matters much less than a gap in the must-haves. Do not claim how many requirements a candidate "needs" to meet; no reliable rule exists.

**Pass 3: read between the lines.** Phrases suggest the team's situation, but treat them as guesses to test in the interview, not facts:

- "Fast-paced", "comfortable with ambiguity": priorities may change often or processes may be thin.
- "Build from the ground up": little exists yet; expect questions about starting things.
- "Cross-functional", "stakeholder management": much of the job is persuasion; expect influence questions.
- "Strong attention to detail" in a role with money or compliance: expect a question about a mistake caught or made.

Turn each guess into a question the user can ask the interviewer.

## Build the evidence map

For every must-have and strong-plus item, fill one row:

```text
| Requirement (their words)        | Likely question                                  | My best evidence                         | Strength | Gap plan                     |
|----------------------------------|--------------------------------------------------|------------------------------------------|----------|------------------------------|
| Manage vendor relationships      | Tell me about a difficult vendor.                | Story: missed vendor deadline ('24)      | strong   |                              |
| Advanced spreadsheet modelling   | Walk me through a model you built.               | Budget tracker for 3 teams, some lookups | medium   | rebuild one model this week  |
| Experience in healthcare         | Why move into healthcare?                        | none directly; patient-facing volunteer  | weak     | honest bridge answer         |
```

Strength is the user's judgement: strong means a specific story with a result, medium means some evidence but thin, weak means none.

## Handle gaps honestly

Never suggest the user claim experience they lack. For each weak row, choose one:

- **Bridge:** closest related experience plus how quickly they learned something similar before.
- **Learn now:** a short, real step before the interview (a free course module, a practice project) that they can mention truthfully.
- **Acknowledge:** if it is a must-have and there is no bridge, say so plainly in the interview and explain what they bring instead. Interviewers usually respect this more than a vague dodge.

## Use the right words

Note the posting's own terms for things (for example "clients" versus "customers", "programme" versus "project"). The user should use them where they fit truthfully, because interviewers listen for them. Do not stuff keywords into answers.

## Output

Give the user, in this order:

1. The one-sentence core job.
2. The sorted requirements.
3. The evidence map.
4. The five questions most likely to be asked, with the story to use for each.
5. Three questions for the user to ask, drawn from the read-between-the-lines guesses.
6. The gap plan with dates.

Remind the user that the posting is one input. What the recruiter or hiring manager says about the role beats the written text when they differ.
