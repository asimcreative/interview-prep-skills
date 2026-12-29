# Interview Prep Skills: 20 agent skills for job interview prep: STAR method answers, tell me about yourself, mock interviews, case practice, salary questions and thank-you emails

**Interview Prep Skills is a free, open-source collection of 20 agent skills for job interview preparation: STAR method answers to behavioral questions, "tell me about yourself", tough questions like your greatest weakness, mock interviews with honest scores, case interview and market sizing practice, questions to ask the interviewer and thank-you emails. Each skill is a SKILL.md file that teaches an agent the order of work, the traps and the checks for one interview task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/interview-prep-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/interview-prep-skills/actions/workflows/ci.yml) [![Skills: 20](https://img.shields.io/badge/skills-20-0c6b4e.svg)](#all-20-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/interview-prep-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/interview-prep-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/interview-prep-skills --skill interview-prep-plan
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/interview-prep-skills
/plugin install interview-prep-skills@interview-prep-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 20 skills

| Skill | What it does |
| --- | --- |
| [behavioral-answer-builder](skills/behavioral-answer-builder/SKILL.md) | Turns one real experience into a clear spoken answer to a behavioral interview question using the STAR method (situation, task, action, result), with the weight on the user's own actions and a concrete result, sized to about two minutes. |
| [career-gap-explanation](skills/career-gap-explanation/SKILL.md) | Helps the user explain an employment gap, a career change, a layoff or several short jobs in an interview with a brief, truthful answer that meets the employer's real concern and moves to readiness for the role, and lines the resume up with it. |
| [case-interview-practice](skills/case-interview-practice/SKILL.md) | Runs a case interview practice session the way consulting and strategy interviewers do: clarifying the question, building a tailored structure, asking for data, doing the math aloud and closing with a recommendation, then scores each step with a rubric. |
| [company-research-brief](skills/company-research-brief/SKILL.md) | Builds a one-page brief on the employer before an interview: what the company sells and to whom, how it makes money, recent news, the team and the interviewers' public background, with every fact sourced and dated, then turns it into a specific "why do you want to work here" answer. |
| [interview-debrief-notes](skills/interview-debrief-notes/SKILL.md) | Captures structured notes straight after each interview round: what was asked, how each answer went, what the user learned about the role and team, red and green flags, promises made and next steps, then compares rounds and employers side by side. |
| [interview-prep-plan](skills/interview-prep-plan/SKILL.md) | Turns the time left before a job interview, from one evening to two weeks, into a day-by-day preparation schedule that puts the highest-value work first: role analysis, stories, the opening answer, practice out loud, research and logistics. |
| [interview-presentation-prep](skills/interview-presentation-prep/SKILL.md) | Plans and rehearses a presentation or take-home task set as part of a job interview, from reading the brief and capping the effort to building a short deck that leads with the answer, timing the talk and preparing for panel questions. |
| [interview-story-bank](skills/interview-story-bank/SKILL.md) | Builds a bank of eight to fifteen true work stories, each tagged with the competencies it proves and checked for coverage, so one story can answer many behavioral interview questions without sounding rehearsed. |
| [job-description-decoder](skills/job-description-decoder/SKILL.md) | Reads a job posting and turns it into an interview prep plan: separates must-have from nice-to-have requirements, predicts the questions each line invites, and maps the user's evidence to each one with gaps marked and an honest plan for them. |
| [market-sizing-estimates](skills/market-sizing-estimates/SKILL.md) | Coaches market sizing and estimation questions such as "how many coffee shops are in a city" or "what is the market for electric bikes": building a top-down or bottom-up tree, stating assumptions, doing the math aloud and sanity-checking the answer. |
| [mock-interview-runner](skills/mock-interview-runner/SKILL.md) | Runs a realistic mock interview for a named role, one question at a time, with follow-up probing, no coaching mid-answer, and a scored debrief at the end that quotes the user's own answers and sets the next practice focus. |
| [panel-interview-prep](skills/panel-interview-prep/SKILL.md) | Plans preparation for a panel interview or a multi-round final loop: working out what each interviewer is likely to assess, spreading stories so none repeats, speaking to a whole panel, handling group exercises and managing energy across a long day. |
| [people-manager-interview-answers](skills/people-manager-interview-answers/SKILL.md) | Prepares answers for a team lead or people manager interview, covering hiring, underperformance, hard feedback, developing people, team conflict and the move from individual contributor to manager, each backed by a real decision the user made. |
| [questions-to-ask-interviewer](skills/questions-to-ask-interviewer/SKILL.md) | Prepares sharp, specific questions for the candidate to ask at the end of each interview, matched to who is interviewing and what the user needs to decide, and drops questions already answered online or that send the wrong signal. |
| [recruiter-screen-prep](skills/recruiter-screen-prep/SKILL.md) | Prepares the user for the first short call with a recruiter or talent partner: the pitch, the role fit questions, availability, work location and right to work, how to handle "what are your salary expectations" without anchoring too low, and what to learn about the process. |
| [reference-check-prep](skills/reference-check-prep/SKILL.md) | Helps the user choose job references, ask them properly, brief them on the role and the points worth mentioning, and handle awkward cases such as a current employer who does not know, a manager who left, or a difficult former boss. |
| [remote-interview-setup](skills/remote-interview-setup/SKILL.md) | Gets the user ready for a video or phone interview: testing the platform, camera, sound, light and connection, a backup plan if the call drops, short notes that do not look like reading, and habits that make answers land through a screen, including one-way recorded interviews. |
| [tell-me-about-yourself](skills/tell-me-about-yourself/SKILL.md) | Writes and rehearses a 60 to 90 second spoken answer to "tell me about yourself" that links the user's past work to the role and ends with a clear reason they want it, with shorter and longer versions for screens and resume walkthroughs. |
| [thank-you-follow-up](skills/thank-you-follow-up/SKILL.md) | Drafts short, specific messages for after an interview: the thank-you email to each interviewer, a polite status check when the decision date passes, a reply that keeps the door open after a rejection, and a request for feedback, all for the user to review and send themselves. |
| [tough-question-answers](skills/tough-question-answers/SKILL.md) | Prepares honest, steady answers to the interview questions candidates dread: greatest weakness, biggest failure, why you are leaving, conflict with a boss, being fired or let go, a bad reference, and "why should we hire you". |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I have an interview in three days and don't know where to start. | [interview-prep-plan](skills/interview-prep-plan/SKILL.md) |
| My answers to "tell me about a time" questions ramble and have no point. | [behavioral-answer-builder](skills/behavioral-answer-builder/SKILL.md) |
| I freeze when they say "tell me about yourself". | [tell-me-about-yourself](skills/tell-me-about-yourself/SKILL.md) |
| The recruiter will ask my salary expectations and I don't know what to say. | [recruiter-screen-prep](skills/recruiter-screen-prep/SKILL.md) |
| Pretend to be the interviewer and grill me, then tell me honestly how I did. | [mock-interview-runner](skills/mock-interview-runner/SKILL.md) |
| I have a gap on my resume and I'm worried they'll ask about it. | [career-gap-explanation](skills/career-gap-explanation/SKILL.md) |

## Who it is for

For anyone with an interview coming up, from students and career changers to experienced people stepping into management, and for coaches who want an agent to run practice sessions. You get skills that turn the user's real history into specific stories, tighten answers to the questions people dread, run realistic mock and case interviews with honest scores, plan the days before the interview, and draft thank-you and follow-up messages. The skills never invent experience for the user, and the agent never sends a message or contacts a referee without the user's OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the interview-prep-plan skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the STAR method for interview answers?

STAR stands for situation, task, action and result. It structures an answer to a behavioral question so the listener hears the context briefly, then what you personally did and what came of it. Most of the answer should be the actions and the result.

### How do I answer "tell me about yourself" in an interview?

Give a 60 to 90 second professional summary: what you do now, two or three past steps that built the skills this role needs, each with one proof point, and why this role is your logical next step. Skip personal history and do not recite your whole resume.

### How do I answer "what is your greatest weakness"?

Name a real, work-relevant weakness that is not central to the role, say what you do to manage it, and give recent evidence that it is improving. Avoid disguised strengths such as working too hard, which interviewers tend to see through.

### What questions should I ask at the end of an interview?

Ask about what you need to decide: what success looks like in the first six months, the biggest problem the new person should solve, how the team settles disagreements, and the next steps in the process. Avoid questions the company website already answers.

### Should I send a thank-you email after an interview?

Norms differ by country and industry, but a short, specific note within a day is rarely a mistake. Mention something real from the conversation and keep it brief; it will not rescue a weak interview, but it can leave a good last impression.

### How do I prepare for a case interview?

Practise full cases out loud with someone playing the interviewer, and drill the parts separately: clarifying the question, building a structure that fits the problem, doing math aloud and giving a recommendation first. Memorised frameworks applied without thought usually score poorly.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/interview-prep-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
