# Working rules for AI assistants in this repository

The owner set these rules on 2026-12-30. They apply to every session. This repository holds the owner's **contribution
planning referral** work: the staff guide, the referral rules and the tools that build referral drafts. The map website
lives in YashCCCStrat/Contribution-Projects, which has its own rules.

## Git
- **GitHub has one branch, `main`.** Never push any other branch, never open a pull request, and never force-push `main`.
- **Commits are authored and committed by the owner:** `Yashar <yjamei@casey.vic.gov.au>`. Set it in the repository's
  local git config if it isn't. Do not add `Co-Authored-By`, `Claude-Session` or any other assistant trailer or footer.
- **Nothing here is published.** Do not add GitHub Pages, a publishing workflow or links from the public website into
  this repository. GitHub Pages sites are public even when the repository is private.

## What may be committed
- The guide (`guide/`), the referral rules, checklists, and tools (scripts that build documents) that contain no
  application data.
- **Never commit:** lodged application documents, completed or draft referrals, Council's referral template, the wording
  of Council's standard planning permit conditions, reviewer comments, application numbers with addresses, officer
  names, levy payments, works-in-kind or section 173 agreement details, or landowner information. Keep working copies in
  `private/` (git-ignored) or, better, in Council's own systems.

## Generative AI policy
The AI assistant (Claude Code) is a **publicly available generative AI tool, not a Council-approved one** (Casey's
approved tools are Microsoft 365 Copilot and Copilot Chat). The City of Casey *Generative AI Policy* (v1.0, 5 Aug 2025)
and the Victorian *Administrative Guideline for the safe and responsible use of Generative AI* (2024/07) apply. See
`docs/AI_USE.md`.
- **Only information already in a public publication** may be given to the assistant: gazetted plans, the planning
  scheme, the Act, published Council and State documents. The test is *published*, not the label.
- Before using a file the owner provides, the assistant checks it. If it carries a protective marking, or looks internal
  (applications, templates, manuals, emails, drafts, staff details), and is not clearly published, the assistant says so
  before using it, does not commit it, and records the exception in `docs/AI_LOG.md`.
- No personal information (applicants, landowners, staff).
- Outputs are a working aid for the owner. Never present them as Council's decision or as the basis for a levy,
  works-in-kind credit or land decision.
- Disclosure travels with the work: keep the AI-use statement in the guide and in every document produced, and add a
  dated entry to `docs/AI_LOG.md` for each session that changes outputs.

## How referrals are written (owner's rules)
- **Scope:** the referral looks only at the planning documents, the plans (subdivision and site) and the public
  infrastructure plan (PIP), if provided.
- **Read the covering letter first.** A response to a request for further information (RFI) is reviewed against the RFI
  items. Do not relist conditions.
- **Structure:** conditions to apply, then recommendations. Key message first.
- **Conditions:** tell the statutory planner which conditions are needed, briefly, following Council's standard
  planning permit conditions manual. Refer to the manual rather than copying it.
- **The PIP condition and the section 173 agreement condition are separate conditions.** List the projects as a side
  note under the PIP condition where useful.
- Include, where they apply: the levy condition (subdivision or development version), the section 173 agreement, the
  public open space contribution, and a land use check against the structure plan or development plan.
- **No calculations in the draft.**
- **Never change a number that comes from a plan.** Quote areas, IDs and figures exactly as printed, and point out where
  the application differs.
- Recommend things the planner can act on. "Review Clause X" alone is not enough.
- Do not advise on another authority's requirements (for example Melbourne Water).
- Write in Casey style: `docs/WRITING_STYLE.md`.

## Docs travel with work
- A change to the guide or tools adds a line to `CHANGELOG.md`.
- A decision goes in `docs/PROJECT_LOG.md`.
