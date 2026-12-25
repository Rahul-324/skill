# job-skill

A [Claude Code](https://claude.com/claude-code) skill that runs a job search for Indian professionals, whether you're looking in India or abroad. It finds matching roles, scores how well you fit each one, writes a tailored resume and cover letter per job, and tracks your applications.

It does not submit applications or create accounts for you. You review the results and apply yourself.

## Install

**Windows (PowerShell)**

```powershell
git clone https://github.com/Rahul-324/skill.git "$HOME\.claude\skills\job-skill"
```

**macOS / Linux**

```bash
git clone https://github.com/Rahul-324/skill.git ~/.claude/skills/job-skill
```

Start a new Claude Code session, then run `/job-skill help`.

## Commands

| Command | What it does |
|---|---|
| `/job-skill help` | Shows the quick reference |
| `/job-skill search` | Finds and scores jobs, then generates a resume and cover letter for each match |
| `/job-skill status` | Updates your application tracker, from Gmail or from what you tell it |
| `/job-skill automate` | Sets up a scheduled search with a morning report |

Plain language works too:

- "Find me React jobs in Bangalore"
- "Search for data science roles in Pune, 15-25 LPA"
- "Any responses from companies I applied to?"

## First run

The skill asks for your resume, target roles, locations, company type and seniority. You can also give your expected CTC, notice period and deal-breakers. It summarizes your profile for you to confirm before searching.

## What you get

- **A ranked job list** with company, location, posting date, fitness score and apply link
- **A zip of DOCX files**, with a resume and cover letter for each job, sorted by company
- **`job_tracker.xlsx`**, which records each application from found to offer or rejection

The fitness score estimates how well your experience suits the role, based on skills, years of experience, domain, seniority, projects and education:

| Score | Meaning |
|---|---|
| 80% and up | Strong fit |
| 60-79% | Moderate fit, worth applying |
| Below 60% | Stretch |

The skill is instructed never to add skills you don't have. Gaps are listed next to the match instead. Still, read every resume and cover letter before you send it.

## Where it searches

- **Indian job boards:** Naukri, LinkedIn India, Instahyre, Cutshort, Hirist, Indeed India, Foundit, Shine, TimesJobs, Glassdoor India
- **Startup and remote:** Wellfound (AngelList), WeWorkRemotely
- **Company career pages**, chosen from your preferences
- **Abroad, if you ask:** visa-sponsorship boards and country-specific sites

Searches go through web search, not the platforms' own APIs, so coverage varies and some listings may be missed.

## Requirements

- Claude Code with web search and web fetch available
- Word and Excel document skills, for the DOCX and XLSX files
- Optional: a Gmail connector, for automatic status updates
- Optional: scheduled tasks, for `/job-skill automate`

## Privacy

Your resume and profile are processed by Claude as part of your session. Gmail is optional; when connected, the skill is instructed to search only for emails from companies in your tracker, and not to send any.

Generated resumes and trackers contain personal details, so don't commit them to a public repo.

## Customize

All of the behavior lives in [SKILL.md](SKILL.md). Edit it to change the platforms, scoring weights, resume formats or writing style.
