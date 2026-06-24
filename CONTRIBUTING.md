# Contributing

Thanks for helping build the most useful, honest list of agent skills for SaaS and product teams.
We curate for quality and cross-agent honesty, not coverage, so not every submission is added.
A small, trustworthy list beats a big, noisy one.

## What belongs here

A skill is a good fit if it is:

- **Genuinely useful to a SaaS or product team**, mapped to one of the roles: product,
  engineering, design, marketing, operations.
- **Real and maintained**, a working SKILL.md skill with a public source, not a stub or a demo.
- **Specific**, it does a clear job well, rather than being a vague all-purpose prompt.

We are unlikely to add: thin wrappers, abandoned repos, duplicates of an existing entry, or
anything that only works as a one-off with no reusable method.

## Entry format

Add your entry under the right role, alphabetically, in this exact shape:

```
- **[Skill Name](https://skillcannon.ai/skills/your-slug)** — One-line description, what it does
  and who it is for. `CC ✅ · CX ✅ · OC ❔` [Source](https://github.com/owner/repo) ·
  [Review](https://skillcannon.ai/skills/your-slug)
```

- Keep the description to one line. The repo is the index; depth lives in the SkillCannon review.
- Use the compatibility legend from the README. If you have not tested an agent, mark it ❔
  (unverified) rather than guessing ✅. Honesty about caveats is the whole point of this list.
- The Review link can be left pointing at the marketplace if a dedicated SkillCannon writeup does
  not exist yet; we may create one as part of review.

## How to submit

1. Fork the repo and create a branch.
2. Add your entry in the correct role section, keeping the list alphabetical.
3. Open a pull request describing the skill, which agents you tested it on, and any caveats.

A maintainer will review for fit, verify or adjust the compatibility flags, and either merge,
request changes, or explain why it is not a fit. Nothing is auto-merged.

## Reporting issues

Found a broken link, an outdated skill, or a compatibility flag that is wrong? Open an issue. We
treat compatibility accuracy as a priority.
