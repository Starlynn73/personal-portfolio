# Research and project record

Historical notes migrated from the portfolio documentation page. Dates and pending-review statements describe the original record.

## Purpose & audience

Introduce my background, career interests, and future work to classmates, reviewers, and potential internship employers.



## Current scope

[Career research](README.md) now groups internships, full-time career references, and employer-requested skills.



- Home: introduction and areas of interest.

- About: education and experience, using confirmed information.

- Projects: selected project links and contribution summaries.



## Research direction

Question: Which internship better matches my interests and current skills: an FDE role or a cybersecurity role?


Sources checked November 11, 2026:



- [Coinbase - Forward Deployed Engineer Intern (HR Technology)](https://www.coinbase.com/careers/positions/8175510): summer 2027; includes stakeholder collaboration and substantial software development.

- [Walmart - Summer 2027 Intern: Cybersecurity Undergrad](https://careers.walmart.com/us/en/jobs/R-2630025): possible paths include intrusion analysis, cyber intelligence, and application security; placement varies.


Finding  design decision: Investigation-focused cybersecurity is closer to my stated interests. The homepage therefore emphasizes threat investigation and web/database security. These are interests, not claims of professional expertise.


Assumptions and limits: A low-coding placement is not guaranteed. Employer acceptance of a specific major and individual eligibility are not established by this comparison. Role availability can change after the checked date.


The full career reflection and personal eligibility circumstances belong in Canvas and are not included on this website.



## Review & verification

Planned reviewer check: Open one employer source and trace a responsibility to the portfolio's proposed direction. Check that project placeholders cannot be mistaken for completed work.


No peer review has been recorded yet. Record incoming feedback, the decision, a linked change, verification, and reviewer retry before closing a resolved issue. Planned checks must remain distinct from observed results.



## November 12: research expansion

Added a Research navigation link. Retained Coinbase and Walmart as the original comparison; added Insmed and Adobe internships, Expel's SOC role, and a clearly closed Fiserv reference. Each role links to its original employer source and distinguishes dated availability, requirements, and coding expectations.


Expel and Insmed were checked in the browser. Adobe's direct page was unreadable; its employer-indexed description is identified accordingly. Fiserv's published deadline has passed. Full-time roles are career references rather than a claim of current personal eligibility.


Proposed skill exercises are not completed projects. Peer review remains pending.



## AI assistance

AI assisted with internship research, wording, and the HTML/CSS skeleton. This record does not claim that I independently coded the entire website.

## Two approaches

### Approach 1: One-page portfolio
Put my introduction, background, and projects on one scrolling page. This would let readers find everything quickly, but the page could become crowded as I add more work.

### Approach 2: Separate pages
Keep Home, About, and Projects on separate pages, with career research available directly on GitHub. This keeps the website organized, but readers have to move between pages.

### My decision
The original approach used separate pages. On December 1, I requested a single homepage with About Me, Work and Contact Me sections, reached through icons and labels at the top right. Existing About and Projects URLs remain available.

## User stories, essential features, and checks

| User story | Essential feature | Observable check |
| --- | --- | --- |
| As an internship recruiter, I want to understand the student's background and career interests quickly. | A clear homepage introduction. | A reviewer can identify my major and career interests after reading the introduction. |
| As a classmate, I want to find the research supporting the portfolio's direction. | Clearly labeled links to the GitHub research files. | A reviewer can open the internship, full-time, and skills files without broken links. |
| As a potential employer, I want to understand the student's contributions. | Project entries explaining the goal, my role, tools, and learning. | A reviewer can identify my contribution and distinguish completed work from planned projects. |
| As a mobile visitor, I want to read the site and navigate easily. | A responsive layout with readable text and usable links. | At a phone-sized width, a reviewer can read the content and use the navigation without horizontal scrolling. |

## Brand and visual choices

I will keep the dark green, cream background, light green accents, and simple typography already used in the portfolio. These choices support a consistent, readable design.

## Honest persuasion

I will describe my actual education and experience, clearly label unfinished projects, and credit AI assistance. The skills employers request in my research are learning goals, not claims that I already have those skills.

## Peer feedback and next steps

My classmate submitted Issue #1 saying there was not enough content to review:
https://github.com/Starlynn73/personal-portfolio/issues/1

The career research is now organized into Markdown files on GitHub. My next step is to add actual project evidence and make it easier to find from the portfolio.


## December 1: personal portfolio update

Updated the homepage with About Me, Work and Contact Me sections and labeled navigation icons. Added On the Go (T-shirt project), Career Research and Still Coffee with website and repository links. Still Coffee is attributed as a team project with my role as contributor; specific implementation work is not claimed. Added GitHub and my supplied LinkedIn profile. Added my supplied r�sum� PDF with the link label "Derline Cosmeus's Resume"; it opens in a new tab.

The existing About and Projects pages remain usable. The shared stylesheet retains styles for the project documentation. AI assisted with the HTML, CSS, illustrations and copy in this update. Browser visual review and peer retesting remain pending.


## December 2: career research completion

Expanded [Career Fieldnotes](https://starlynn73.github.io/career-research/) into a complete research journey: role definitions, six internship examples, two graduate benchmarks, required/preferred qualifications, a comparison, a skills-to-evidence map, proposed preparation and a dated source log. Employer facts, research assessments and proposed exercises are kept distinct. Direct-access failures and employer-indexed descriptions are labeled; no live application acceptance is claimed.

Replaced stale research documents with links to the canonical role cards. The portfolio's research card now describes the expanded work. Rachel's site was reviewed for high-level content organization only; the implementation and writing were developed independently.

Observed code checks: filters, search normalization, reset and empty states, browser-storage failure handling, saved-role persistence and role hash-link recovery passed in a Node-based DOM simulation. Static link/anchor checks and source IDs were also checked. These checks do not substitute for browser visual review or peer testing, which remain pending. AI assisted with research, drafting and code.


## December 3: approved blue portfolio layout

Implemented the second planned approach as [Layout B](https://starlynn73.github.io/personal-portfolio/layout-b/), a multipage portfolio with Home, About, Work and Contact. [Layout A](https://starlynn73.github.io/personal-portfolio/) remains the existing green single-page version. Both share the same background, projects, professional profiles and supplied resume. Each has access to the T-shirt, Still Coffee and portfolio repositories.

The final reviewed design uses top navigation, deeper blue text, compact project rows, a larger introduction and a level rounded panel with italic lettering and a small laptop icon. The homepage includes a Resume button and a Get in touch with me section below My projects. The user rejected the large left-sidebar design and approved the final preview for publication.

Static checks before publication: relative page links, section targets, shared PDF location, external profile and repository destinations, and new-tab PDF attributes were checked. The standalone review file demonstrates page switching, while the deployed version uses real HTML pages. The user reviewed and approved the appearance; automated browser visual checks and peer retesting remain unverified. AI assisted with drafting, implementation and code checks. The project record stays in the repository and is not linked as a public portfolio page.


## December 7: Peer feedback — navigation labels and Still Coffee contributions

[Issue #3](https://github.com/Starlynn73/personal-portfolio/issues/3) includes two comments from @rachr23. Rachell found the projects, skills, professional links and navigation easy to use. She preferred Version A for its single-page flow and suggested changing the visible **Work** label to **Projects** and explaining individual Still Coffee contributions.

**Decision:** Implement both suggestions in published Version A and Version B; preserve their approved visual designs and existing routes/anchors. Update the additional older About and Projects pages for consistent wording, plus the README. The old `#work` anchor and `work.html` path are deliberately retained to avoid broken bookmarks while visitor-facing labels use **Projects**.

**Contribution evidence:** The shared [Still Coffee research](https://github.com/rachr23/still-coffee/blob/main/docs/research.md), [plan](https://github.com/rachr23/still-coffee/blob/main/docs/plan.md) and [checks](https://github.com/rachr23/still-coffee/blob/main/docs/checks.md) document Derline's menu-first Version B selection, source review, AI-assisted revision direction, keyboard and shopping-bag testing, and persistence regression checks. They credit Rachell with the original concept and Version A. The portfolio now distinguishes direction, review and testing from AI-assisted code implementation.

**Verification:** Static text, href/anchor consistency and GitHub Pages deployment checks are to be recorded after the implementation. Rachell's post-change uncoached retest remains pending; keep Issue #3 open until then.

## December 7: Final portfolio layout selection

**Selected layout: [Version A — Modern Editorial](https://starlynn73.github.io/personal-portfolio/).**

I chose Version A because its clean, elegant appearance, serif typography, and forest green and cream palette best represent how I want to present myself professionally. Its single-page layout allows potential employers to find my background, projects, individual contributions, résumé, and professional profiles without navigating between multiple pages. Although Version B offers a more structured technology-focused design, I prefer the simplicity and flow of Version A.

My classmate Rachell also preferred Version A for its single-page navigation. Based on her feedback in [Issue #3](https://github.com/Starlynn73/personal-portfolio/issues/3), I renamed Work to Projects and clarified my individual Still Coffee contributions in both versions. [Production deployment checks](https://github.com/Starlynn73/personal-portfolio/actions/runs/47977159195) succeeded; the independent peer retest remains pending.

[Version B — Architectural Technology](https://starlynn73.github.io/personal-portfolio/layout-b/) remains available for comparison. Version A is my final launch choice.
