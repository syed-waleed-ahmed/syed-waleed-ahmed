# CLAUDE.md

Guidance for AI coding agents working in this repository.

## What this is

The GitHub profile README of Syed Waleed Ahmed: `README.md` is rendered on the GitHub profile page and is read by
recruiters as a summary of the CV. The repository holds nothing else except a link-checking workflow.

## Content rules

- **Facts follow the current CVs** in `D:\Documents\Employment\Resume\source\` and must agree with the portfolio
  (`../portfolio`, facts in `frontend/src/content/`). Check a title, date or figure against its source before
  changing it; never invent or round up a number.
- **A project figure comes from that project's own repository or report** (its README, benchmarks or eval output),
  with its caveat when the source gives one.
- **External contributions** are listed only once the pull request is open or merged: check
  `gh search prs --author syed-waleed-ahmed` first. Unsubmitted work would overclaim.
- **MemorAIz work is private**: describe it in prose only, with no code, URLs or internal details.
- Keep the existing layout: the header table, then project tables grouped by area, Experience, Education and
  Technical Skills.

## Checks

`.github/workflows/links.yml` runs lychee on every push and pull request: any link answering outside 2xx fails the
job. LinkedIn links are excluded (LinkedIn answers bots with status 999) and Streamlit links are checked in a separate
step, because Streamlit apps answer with a 303 redirect. Render-hosted demos cold-start slowly, so a timeout there
is not by itself a broken link.

The workflow pins its actions to full commit SHAs with a `# vX.Y.Z` comment; Dependabot updates them monthly.
