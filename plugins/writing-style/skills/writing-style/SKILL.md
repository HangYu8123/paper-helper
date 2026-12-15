---
name: writing-style
description: Hang Yu's writing style guide for research papers, theses, review cards, peer reviews, and talks. Start with the compact, general-paper writing-style-guide.md (covering active voice, plain tone vs. story, avoiding self-deprecation, clarity for readers outside the subfield, anti-AI-slop rules, nominalized-frame avoidance, scope, tense, minimal editing, and review cards) and field-conventions.md (17-dissertation benchmarks). Also includes the full evidence archives (writing_style_ref/ with 71 weighted patterns from instructions, hand edits, and 16 reviews; committee_style_ref/ with 63 patterns and 282 quotations) for disputed wording or evidence lookup. Uses active voice with first-person `we` for the authors' actions and concrete active subjects for methods, participants, and results. Use whenever drafting or revising a paper, a peer review, or review-page cards. Uses writing-vocabulary when installed, and works without it.
---

# Writing style

Hang Yu's writing style for research papers, theses, peer reviews, review-page cards, and talks. The `polish-paper`, `review-paper`, and `review-everything` workflows use this skill for the wording of every draft, revision, review point, and review card.

In Claude Code, this skill's folder is `${CLAUDE_SKILL_DIR}`. Resolve the paths below from it.

| File or folder | What it is | When to read |
| --- | --- | --- |
| [writing-style-guide.md](writing-style-guide.md) | **Default entry point (compact, general-paper guide):** Core philosophy, precedence rules, 25-item Quick reference, active voice, nominalized-frame avoidance, avoiding self-deprecation, plain tone vs. story, clarity for readers outside the subfield, anti-AI-slop rules, scope, tense, minimal editing, and review cards | **Read first** before drafting or revising any paper, review, or review-page card |
| [field-conventions.md](field-conventions.md) | Observations and quantitative measures across 17 robotics and HRI dissertations (sentence length, `we` rate, punctuation, section habits) | For theses, long papers, or field norms |
| [writing_style_ref](writing_style_ref/README.md) | Full evidence archive: 71 patterns, every instruction, hand edit, and review decision from Hang with its weight, and the records of 16 reviews (about 2 MB) | Only when a wording is disputed, may have been reviewed before, or needs the full evidence and weight behind a pattern ([hangs-writing-style-reference.md](writing_style_ref/hangs-writing-style-reference.md)) |
| [committee_style_ref](committee_style_ref/README.md) | Committee dissertation archive: 63 patterns from three dissertations with 282 quotations and per-writer measures (about 0.8 MB) | Only when checking detailed dissertation quotations or per-writer measures ([committee-writing-style-reference.md](committee_style_ref/committee-writing-style-reference.md)) |

## Voice by genre

The compact guide [writing-style-guide.md](writing-style-guide.md) is written to hold for any research paper or review artifact. The earlier dissertation rule that preferred passive voice or impersonal openers (such as `this chapter`, `this dissertation`, `this work`, or `the analysis`) over `we` has been removed. Do not avoid `we` or rewrite `we` into passive or impersonal phrasing, and do not substitute nominalized filler frames (`The question that follows is`, `The focus is`, `The study is based on the premise that`).

- **Research papers, dissertations, and theses (default):** Prefer **active voice** and use passive voice sparingly. Name the actor directly: use `we` for what the authors build, design, conduct, collect, propose, evaluate, or find (for example, *"We build a framework"* rather than *"A framework is built"*, *"We conducted a study"* rather than *"A study was conducted"*, *"We propose..."* rather than *"This chapter proposes..."*), and use concrete active subjects for computations, people, and findings (*"the method infers"*, *"participants provided"*, *"the results show"*). Keep an algorithm or method (not `we`) as the subject of its own runtime computations. Use passive voice only when the object or procedure genuinely needs focus or the actor is unimportant, never as a rule to avoid `we`. Dissertation-specific structure patterns (`Chapter openings` and `The three stage dissertation arc`) apply only to dissertations.
- **Review cards and decision pages:** Apply the same direct, active, plain-tone rules in [writing-style-guide.md](writing-style-guide.md#8-review-cards-and-decision-pages) to card titles, summaries, proposals, options, critiques, and evidence reasons, while leaving quoted source passages (`original`, verbatim `evidence.text`, code blocks) untouched.
- **Peer reviews:** Use `the authors`, the method, or the results as the subject, keeping `I` for personal concerns, the recommendation, and the expertise caveat, and never `we` for the reviewer.
- **Talks, slides, and films:** Use the spoken, casual scientific voice with first person ([writing-style-guide.md](writing-style-guide.md#9-talks-slides-and-videos)).
- **Another author's or student's paper:** Keep the author's established voice and terms, preferring active voice when tightening prose.

## How to read it

Before wording a paper draft, a revision, a peer review, or review-page cards, read [writing-style-guide.md](writing-style-guide.md) (starting with Core philosophy, Quick reference, and the relevant sections). It is compact and domain-general; do not load the 2 MB evidence archives (`writing_style_ref/` or `committee_style_ref/`) unless one of the cases below applies, and when you do, search by heading or pattern name rather than loading whole files.

| Question | Read |
| --- | --- |
| Drafting or revising a paper, peer review, or review-page cards (default) | [writing-style-guide.md](writing-style-guide.md) (especially Core philosophy, Quick reference, Voice, Direct subjects without nominalized filler, Avoid self-deprecation, Writing for a reader outside the subfield, A plain tone with the story in a few places, Words to avoid, Few colons and semicolons, and Review cards) |
| Editing someone else's text | [Section 7. Editing someone else's text](writing-style-guide.md#7-editing-someone-elses-text) (`Correct without rewording`, `Do not add what was not asked for`, `Remove a pattern without adding another`, `Separate kinds of change`, `Check earlier decisions`) |
| Technical word choice | The `writing-vocabulary` skill, if installed (see "Vocabulary" below), plus `research/domain_vocabulary.json` for papers outside robot learning and HRI; otherwise the document's own definitions |
| Thesis or long-document norms and quantitative field benchmarks | [field-conventions.md](field-conventions.md); open [the committee reference](committee_style_ref/committee-writing-style-reference.md) only if you need exact quotations |
| A preference needs weighted evidence, or appears to conflict with the guide | The relevant entry in [Hang's full reference](writing_style_ref/hangs-writing-style-reference.md), searched by heading, then its linked evidence |
| A sentence was reviewed before, or the author disputes a wording | [Review index](writing_style_ref/review-decisions.md) and the relevant record in `writing_style_ref/reviews/` |
| How strong a preference is, or where it came from | [Preference signals](writing_style_ref/preference-signals.md) and the [source map](writing_style_ref/source-map.md) |
| Source excerpts for a pattern | [Hang's paper excerpts](writing_style_ref/source-evidence.md) or [committee excerpts](committee_style_ref/source-evidence.md); [writer profiles](committee_style_ref/writer-profiles.md) |

Hang's current instructions and the facts of the passage come first. Among style sources, direct evidence of Hang's choices takes priority over paper examples, then committee examples, except that older dissertation review records replacing `we` with passive voice or `this chapter` are kept only as historical archive and are no longer active rules. Do not turn a past choice about one passage into a universal substitution. The committee quotations show how those writers wrote, with their wording and punctuation; they are not text to copy.

## Vocabulary

The `writing-vocabulary` skill is optional. Look for it as described under "Companion skills" below.

- If it is installed, read its `vocabulary.md` before choosing technical terms, and use its `vocabulary_ref/tech-vocabulary.md` for a term's examples and sources. To check a draft's vocabulary, use that skill's checker.
- If it is not installed, proceed without it. Use the Vocabulary patterns of Hang's reference and the document's own definitions for word choice. Do not stop or ask the user to install it, and mention its absence only when a term's familiarity matters to a decision.

## Companion skills

This skill needs no other skill. Find `writing-vocabulary` by its name, in this order: next to this skill (`../writing-vocabulary/` in a standalone install, `../../../writing-vocabulary/skills/writing-vocabulary/` in the repository), then the folder of the `writing-vocabulary` skill that the app lists (in Claude Code, invoke the skill and its SKILL.md names its folder; in Codex, the list of skills gives the path to its SKILL.md). If neither finds it, the skill is not installed.

## Tools

The two READMEs give the full build steps. The commands below run from this skill's folder.

- Bring a finished review into the reference: `python writing_style_ref/tools/import_review.py <review folder>`, then cite its decisions in `writing_style_ref/tools/authored_entries.py` and rebuild with `build_reference.py` and `validate_reference.py`. This changes the reference, so ask before running it. An installed copy is replaced on the next install or plugin update, so run it on the repository's copy (`plugins/writing-style/skills/writing-style/`) and reinstall.

The READMEs, validation reports, and build scripts refer to Hang's dissertation folder, the original PDFs, and paper sources that are not bundled here. Those paths are provenance, not required inputs. Do not claim to have opened a PDF that is absent, and do not run the rebuild, extraction, or validation scripts as part of an ordinary review. The validation scripts rewrite `validation.md` and need the unbundled sources, so without them they report broken links or stop on a missing file.
