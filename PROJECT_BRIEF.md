# Carlson Hobbies — Project Brief

> A practical, AI-assisted knowledge base for hobby projects, technical testing, documentation, and responsible public knowledge sharing.

## 1. Project Overview

**Carlson Hobbies** is a personal learning and knowledge-sharing project focused on turning hands-on technical work into clear, reusable, and well-tested documentation.

The repository is intended to serve as:

- a structured record of experiments, builds, tests, and lessons learned;
- a reusable knowledge base for future projects;
- a workspace for collaborating effectively with AI tools;
- a source of safe, original material for educational YouTube content; and
- a public demonstration of disciplined technical thinking without exposing confidential or proprietary company information.

This is an independent personal project. Unless explicitly stated otherwise, its content does not represent the views, procedures, products, or intellectual property of any employer or third party.

## 2. Project Vision

The vision for Carlson Hobbies is to build a trusted, practical library of technical knowledge based on a simple cycle:

1. **Learn** through research and hands-on work.
2. **Build** small, understandable projects.
3. **Test** claims and assumptions using repeatable methods.
4. **Document** the process clearly, including failures and limitations.
5. **Share** useful, non-confidential lessons with a wider audience.
6. **Improve** the knowledge base using feedback and new evidence.

The long-term goal is not to collect information for its own sake. It is to create knowledge that can be understood, verified, reused, and taught.

## 3. Goals

### Primary goals

- Create a well-organised GitHub knowledge base for hobby and technical projects.
- Develop repeatable methods for planning, testing, troubleshooting, and documenting work.
- Use AI as a collaborative tool while keeping human judgement and verification central.
- Turn completed work into clear educational material for YouTube and other public channels.
- Build a consistent body of original work that demonstrates learning, practical skill, and responsible communication.

### Supporting goals

- Improve technical writing and English communication.
- Make project history and decisions easy to understand.
- Record failed approaches as well as successful ones.
- Reduce duplicated effort by creating reusable checklists, templates, and workflows.
- Establish a sustainable content pipeline from idea to tested project to published explanation.

### Non-goals

- Publishing confidential, commercially sensitive, security-sensitive, or personally identifiable information.
- Reproducing internal company documents, workflows, source code, data, screenshots, or customer details.
- Presenting AI-generated material as verified fact without review.
- Chasing content volume at the expense of accuracy, safety, or usefulness.
- Making unsupported claims or presenting informal experiments as professional certification.

## 4. Repository Structure

The repository should remain understandable to a new reader. The following structure is the recommended starting point:

```text
Carlson-Hobbies/
├── README.md                     # Entry point and project navigation
├── PROJECT_BRIEF.md              # Vision, scope, principles, and roadmap
├── AI_RULES.md                   # Rules for responsible AI collaboration
├── TESTING_PHILOSOPHY.md         # Testing principles and evidence standards
├── YOUTUBE_STRATEGY.md           # Public knowledge-sharing direction
├── CONTENT_PIPELINE.md           # Idea-to-publication workflow
├── ENGLISH_STYLE_GUIDE.md        # Writing and language conventions
├── VIDEO_TEMPLATE.md             # Reusable video planning template
├── CONTRIBUTING.md               # Contribution and review expectations
├── CHANGELOG.md                  # Notable repository changes
├── docs/
│   ├── guides/                   # Reusable how-to guides
│   ├── concepts/                 # Technical explanations and background
│   ├── decisions/                # Important decisions and trade-offs
│   └── references/               # Approved public references and citations
├── projects/
│   └── project-name/
│       ├── README.md             # Purpose, status, results, and navigation
│       ├── plan.md               # Scope, assumptions, risks, and method
│       ├── test-results.md       # Evidence and observations
│       ├── lessons-learned.md    # Conclusions and future improvements
│       └── assets/               # Diagrams and approved media
├── templates/
│   ├── project-template.md
│   ├── test-plan-template.md
│   ├── troubleshooting-template.md
│   └── video-outline-template.md
└── archive/                      # Superseded material retained for history
```

Folders should be added only when they solve a real organisational need. A smaller clear repository is preferable to a large empty structure.

## 5. AI Collaboration Rules

AI can accelerate research, planning, drafting, review, and organisation. It must not replace ownership, critical thinking, or verification.

### Core rules

1. **The human remains accountable.** The repository owner approves all final content, decisions, commands, and publications.
2. **Treat AI output as a draft.** Factual statements, calculations, technical instructions, and citations must be checked.
3. **Protect confidential information.** Do not submit proprietary code, internal documents, credentials, customer information, private communications, or restricted operational details to AI systems.
4. **Use public or self-created inputs.** Prefer official public documentation, open standards, original measurements, and sanitised examples.
5. **Ask for uncertainty.** AI-assisted drafts should identify assumptions, limitations, missing evidence, and areas requiring expert review.
6. **Verify before execution.** Review commands, scripts, configuration changes, electrical instructions, and other potentially harmful actions before using them.
7. **Keep useful provenance.** Record important sources, test conditions, tool versions, and the role AI played when that context affects trust or reproducibility.
8. **Avoid fabricated authority.** Never invent test results, citations, qualifications, personal experience, or endorsements.
9. **Prefer small reviewable changes.** Break large AI-generated changes into sections that can be understood and checked.
10. **Rewrite for authenticity.** Final material should reflect Carlson Hobbies' real experience, voice, conclusions, and evidence.

### Suggested AI workflow

```text
Define the question
      ↓
Remove confidential context
      ↓
Ask AI for options or a first draft
      ↓
Check sources, assumptions, and safety
      ↓
Perform the work or test
      ↓
Replace generic claims with real evidence
      ↓
Human review and approval
      ↓
Commit or publish
```

## 6. Documentation Standards

Every document should help the reader answer three questions quickly:

1. What is this?
2. Why does it matter?
3. How can I understand, reproduce, or use it safely?

### Required qualities

- **Clear:** Use plain language, short sections, and descriptive headings.
- **Accurate:** Separate facts, observations, assumptions, and opinions.
- **Reproducible:** Record relevant tools, versions, settings, conditions, and steps.
- **Honest:** Include unexpected results, failures, uncertainties, and limitations.
- **Current:** Add dates or version context where information may become outdated.
- **Traceable:** Cite original, authoritative public sources wherever practical.
- **Safe to publish:** Review every document for confidential or identifying information.
- **Maintainable:** Link to shared guidance instead of duplicating it across files.

### Writing conventions

- Use Markdown for repository documentation.
- Use one `#` heading for the document title and a logical heading hierarchy below it.
- Use British English by default unless a platform or quoted source requires otherwise.
- Define abbreviations on first use.
- Use meaningful filenames in `lowercase-kebab-case.md`, except established top-level files such as `README.md`.
- Use ISO dates (`YYYY-MM-DD`) when an exact date is needed.
- Label examples clearly and never present sample data as a real measurement.
- Add links with descriptive text rather than phrases such as “click here”.
- Use diagrams, tables, or screenshots only when they make the explanation clearer.
- Add alt text to images and captions where context is not obvious.

### Recommended project document fields

Each project README should normally include:

- status;
- objective;
- background;
- scope and non-scope;
- materials, tools, or software;
- safety considerations;
- method;
- test conditions;
- results;
- limitations;
- lessons learned;
- references; and
- next steps.

## 7. Testing Philosophy

Testing is a central theme of Carlson Hobbies. The purpose of a test is to reduce uncertainty and produce evidence that supports a proportionate conclusion.

### Principles

- **Start with a question.** Define what the test is intended to discover.
- **Write the expected result first.** State the hypothesis or acceptance criteria before observing the outcome.
- **Control what matters.** Keep relevant conditions consistent and record unavoidable differences.
- **Change one important variable at a time** when practical.
- **Measure instead of assuming.** Use appropriate tools and record raw observations where possible.
- **Repeat important tests.** A single successful run may not establish reliability.
- **Test failure paths.** Consider invalid inputs, loss of power or connection, thermal limits, degraded components, user error, and recovery behaviour where relevant.
- **Distinguish observation from explanation.** Record what happened before deciding why it happened.
- **Report negative results.** A failed idea can be valuable if the method and conditions are documented.
- **Match confidence to evidence.** Avoid universal claims based on a narrow setup or informal test.
- **Prioritise safety.** Stop when conditions become unsafe or when the test exceeds available knowledge, equipment, or controls.

### Minimum test record

A useful test record should contain:

```text
Test ID and date
Question or hypothesis
Setup and environment
Equipment, software, and versions
Variables and controls
Procedure
Expected result or pass criteria
Observed result and raw evidence
Anomalies and limitations
Conclusion
Follow-up actions
```

The full testing philosophy and reusable test templates will be maintained separately in `TESTING_PHILOSOPHY.md` and `templates/test-plan-template.md`.

## 8. YouTube Knowledge-Sharing Direction

The Carlson Hobbies YouTube direction is to explain practical technical topics through real projects, transparent testing, and accessible storytelling.

### Content pillars

- Hobby builds and project diaries.
- Testing methods and evidence-based comparisons.
- Troubleshooting approaches and lessons from failure.
- Beginner-friendly explanations of technical concepts.
- Documentation, workflow, and responsible use of AI.
- Retrospectives showing what changed after further testing.

### Editorial principles

- Teach the reasoning, not only the final answer.
- Demonstrate real work and clearly label simulations, recreations, and examples.
- Show enough test context for viewers to judge the conclusion.
- Correct material openly when better evidence becomes available.
- Credit public sources, tools, and relevant creators.
- Prefer useful, durable knowledge over sensational claims.
- Make safety limits and required expertise clear.

### Confidentiality boundary

Public content must be based on personal projects, original demonstrations, public information, open-source material used under its licence, or fully sanitised examples.

Do **not** publish or indirectly reveal:

- employer or client source code, data, documents, diagrams, processes, roadmaps, or internal terminology;
- non-public product specifications, system architecture, incidents, test results, or performance figures;
- customer, employee, supplier, venue, or partner information;
- credentials, access details, serial numbers, network details, or security controls;
- identifiable workplace screens, audio, messages, badges, documents, or locations;
- methods learned under confidentiality obligations when sharing them would expose proprietary practice; or
- combinations of small details that could allow confidential information to be inferred.

When in doubt, replace company-related context with a new personal example built from public information. If a topic cannot be explained meaningfully without restricted details, do not publish it.

### Pre-publication check

Before uploading a video or publishing its supporting files, confirm:

- the project and media are owned by Carlson Hobbies or properly licensed;
- all claims are supported by the demonstrated evidence;
- confidential and personally identifiable information has been removed;
- screens, reflections, backgrounds, metadata, filenames, and audio have been checked;
- music, footage, logos, and third-party assets are used lawfully;
- safety warnings and limitations are proportionate; and
- the description contains relevant sources and corrections.

## 9. Git Workflow

The repository should use a lightweight workflow that keeps changes understandable and recoverable.

### Branching

- Keep `main` stable and suitable for public viewing.
- Create a short-lived branch for significant work, for example:
  - `docs/testing-philosophy`
  - `project/temperature-monitor`
  - `fix/broken-reference`
- Small, low-risk documentation corrections may be committed directly to `main` when working alone.

### Commit practices

- Make focused commits that represent one logical change.
- Review the diff before committing.
- Use clear imperative commit messages, such as:

```text
Add initial project brief
Document temperature test setup
Clarify AI confidentiality rules
Fix links in testing guide
```

- Do not commit secrets, credentials, private datasets, large raw media files, generated caches, or confidential company material.
- Use `.gitignore` and, where appropriate, Git Large File Storage for approved large assets.

### Review and merge

Before merging or pushing a meaningful change:

1. Read the rendered Markdown.
2. Check links, headings, filenames, and formatting.
3. Verify technical claims and cited sources.
4. Review the complete diff for accidental sensitive information.
5. Run any available automated checks.
6. Confirm that the change matches the stated project scope.
7. Merge only when the branch is understandable and the documentation is current.

Suggested commands:

```bash
git switch -c docs/project-brief
git add PROJECT_BRIEF.md
git diff --cached
git commit -m "Add initial project brief"
git push -u origin docs/project-brief
```

## 10. Next Milestones

### Milestone 1 — Foundation

- [x] Create `PROJECT_BRIEF.md`.
- [ ] Create or revise the top-level `README.md`.
- [ ] Add a suitable open-source licence or clearly state that rights are reserved.
- [ ] Add `.gitignore`, `CONTRIBUTING.md`, and `CHANGELOG.md` as needed.
- [ ] Confirm repository visibility and perform an initial confidentiality review.

### Milestone 2 — Working Standards

- [ ] Create `AI_RULES.md` with approved inputs, review steps, and red lines.
- [ ] Create `TESTING_PHILOSOPHY.md` with detailed methods and examples.
- [ ] Create reusable project, test-plan, troubleshooting, and lessons-learned templates.
- [ ] Create `ENGLISH_STYLE_GUIDE.md` for consistent writing and terminology.

### Milestone 3 — First Complete Project

- [ ] Select a small, safe, independently owned hobby project.
- [ ] Define its question, scope, risks, and acceptance criteria.
- [ ] Record the build and testing process using the new templates.
- [ ] Publish results, limitations, and lessons learned in the repository.
- [ ] Review the workflow and improve the templates.

### Milestone 4 — Content Pipeline

- [ ] Create `YOUTUBE_STRATEGY.md`.
- [ ] Create `CONTENT_PIPELINE.md` and `VIDEO_TEMPLATE.md`.
- [ ] Turn the first documented project into a pilot video outline.
- [ ] Complete a confidentiality, evidence, copyright, and safety review.
- [ ] Publish the first video with supporting public documentation.

### Milestone 5 — Sustainable Improvement

- [ ] Establish a realistic project and publishing cadence.
- [ ] Track viewer questions and convert useful themes into documentation improvements.
- [ ] Schedule periodic checks for outdated information and broken links.
- [ ] Introduce lightweight automated checks for Markdown quality, links, and secrets.
- [ ] Review goals quarterly and update this brief when the project's direction changes.

## 11. Definition of Success

Carlson Hobbies is succeeding when:

- another person can understand and reproduce a project from its documentation;
- conclusions are supported by transparent and appropriately scoped evidence;
- AI-assisted work is reviewed, accurate, and clearly owned by the author;
- public content is useful without exposing confidential or proprietary information;
- mistakes and failed tests lead to documented improvements; and
- the repository becomes more coherent and valuable over time.

## 12. Document Maintenance

This brief is a living document. Review it when the project changes direction and at least once per quarter during active development.

When updating it:

- explain meaningful changes in the commit message or pull request;
- keep detailed procedures in their dedicated documents;
- remove or revise goals that no longer serve the project; and
- preserve useful history through Git rather than leaving contradictory guidance in place.

---

**Project:** Carlson Hobbies  
**Document:** Project Brief  
**Status:** Initial version  
**Last reviewed:** 2026-08-04
