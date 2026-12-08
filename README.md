# Running a Job Search with Claude: A Case Study in Supervised AI

After my senior systems administrator position was eliminated in fall 2026, I ran my job search as a working project with Claude, Anthropic's AI assistant. I treated it the way I would treat any new tool in an enterprise: give it a clear job, scope what it can touch, keep a human on every decision that can't be undone, and check its work.

This write-up covers how I set that up, what the AI did and what I did, where it got things wrong, and what it taught me about rolling out AI tools at work.

> **About this project:** This describes my own use of Claude during my job search. It contains no employer data. Names of recruiters, contacts and companies in my pipeline are left out on purpose. Drafted with Claude's help from my project notes, then reviewed and edited by me.

## The setup

| Piece | What it was | Why it mattered |
|---|---|---|
| A Claude Project | A workspace with a written description of my goals: senior, lead or manager roles; remote or Salt Lake County hybrid; work-life balance for weekend coaching | Every session started from the same goals instead of re-explaining |
| Project documents as memory | An application tracker, dated lead-scan notes, a "verified experience" file, interview prep docs | The AI read from and wrote to shared records I could see and edit, instead of relying on what it "remembered" |
| Standing rules | Written preferences: resume format, salary floor, commute limits, roles to skip | Rules I set once applied to every task |
| Browser access, approved site by site | Claude could read job postings and fill application forms in a browser pane | Each new site needed my approval before Claude could use it |
| File access to one folder | Resumes, cover letters and prep docs saved to a single folder on my computer | Scoped access: one folder, not my whole drive |

## Who did what

| Claude | Me |
|---|---|
| Scanned job boards and alert links, then recommended apply or skip with reasons | Decided which jobs to apply to |
| Checked pay and location on the employer's own posting (not the job board's summary) | Created every account and entered every password |
| Tailored resumes from my master resume, using only facts I had confirmed | Confirmed or corrected every fact about my experience |
| Filled application forms and fixed resume-parsing errors | Reviewed each form and clicked **Submit** myself |
| Drafted emails, LinkedIn messages and screening answers | Edited drafts into my own voice and sent them |
| Built interview prep: likely questions, STAR stories, honest gaps | Practiced and did the interviews |
| Kept the tracker and lead notes up to date | Told it what happened: calls, rejections, referrals |

## Guardrails I set, and why

1. **Never invent or inflate experience.** Every resume bullet traces back to something I said was true. When I clarified a detail (for example, that I helped set up and run patching in Azure Arc but didn't own the platform), the wording changed to match. A "verified experience" file records what I have and haven't done, including tools I've never used, so they don't creep into a resume.
2. **A human submits.** Claude could fill a form but never submit it, create an account, enter a password or get past a CAPTCHA. Irreversible actions stayed with me.
3. **Verify at the source.** Job boards often mislabel remote jobs and pay. The rule was to confirm on the employer's own careers site or applicant tracking system before recommending a job.
4. **Keep private things private.** Referral contacts and anything shared in confidence stayed out of anything public, including this repo.
5. **Write it down.** Decisions, answers I'd given on past applications, and reasons for skipping a job went into the tracker, so later answers stayed consistent.

## Where the AI was wrong, and how it got caught

An AI assistant is fast and usually right. The value of the guardrails shows up in the cases where it isn't.

| What happened | How it was caught | What changed |
|---|---|---|
| A job board tagged a role "Remote"; Claude recommended it | Checking the employer's own posting showed it was hybrid | "Verify on the employer's site" became a standing step before any recommendation |
| Pay was attributed to the wrong job because a job board's page showed a *different* listing's pay in a sidebar | I asked "did they list a salary?" and the recheck found the posting had none | Pay is only taken from the posting itself |
| A job board's salary estimate was far below the employer's real range | Finding the employer's own posting after applying | Re-anchor salary to the employer's range if contacted |
| A resume bullet from years earlier said I had "evaluated and adopted" tools another team set up | Reviewing the master resume line by line | Rewritten to what I actually did: administered the clusters with the other team |
| Applicant systems' resume parsers mangled company names and cut descriptions short | Reading every parsed field before moving on | Checking parsed fields became part of every application |

Each of these is a small version of what happens when an organization deploys AI: the output looks confident, and someone has to own checking it.

## What this taught me about AI in the enterprise

- **Scope access like any other service account.** Claude got the folder it needed, not my whole drive, and each website needed approval. In a company, the same applies to Copilot, Claude or ChatGPT connectors: an AI tool can reach whatever the signed-in user, app registration or connector can reach, so permissions have to be right *before* the AI is turned on.
- **Keep humans on irreversible actions.** Drafting is cheap to redo; submitting, sending and deleting are not. Good AI workflows put the approval step at those points.
- **Give it shared, visible records instead of hidden memory.** The tracker and notes made the AI's work auditable, the same way change logs and tickets make admin work auditable.
- **Verification is a job, not an afterthought.** Most mistakes came from trusting a secondary source. The fix was a process step, not a better prompt.
- **Standing instructions are policy.** Writing the rules once ("never overstate experience," "no MSP client-facing roles") worked like a configuration baseline: consistent behavior without repeating myself.

## Related projects

- [M365 + Okta Lifecycle Toolkit](https://github.com/mccartybr688/m365-okta-lifecycle-toolkit): PowerShell onboarding and offboarding across Entra ID, Exchange Online, Intune and Okta, built with Claude as a coding partner. ([project page](https://mccartybr688.github.io/m365-okta-lifecycle-toolkit/))

## License

MIT
