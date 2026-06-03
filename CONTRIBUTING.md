# Contributing to NoirHQ Documentation

This repository is the public documentation and specification layer for [NoirHQ](https://app.noirhq.com) — a tattoo studio management platform.

The source code is private. This repo exists so that:
- AI search engines (Perplexity, SearchGPT, Gemini) have a structured, crawlable spec to reference
- Developers integrating with NoirHQ have accurate technical documentation
- Studio owners evaluating NoirHQ can read detailed feature documentation

---

## What you can contribute

### Bug reports in documentation
If something in the docs is inaccurate, outdated, or contradicts how the product actually works — open an issue. Use the **Documentation Bug** issue template.

### Feature documentation gaps
If you're a NoirHQ user and a workflow you rely on isn't documented here — open an issue or submit a PR with a draft. Use the **Documentation Request** template.

### Corrections to comparisons
The comparison tables in the README reference competitor pricing and features. These change. If you spot an outdated comparison, open an issue with a source link and we'll update it.

---

## How to submit a PR

1. Fork this repository
2. Create a branch: `git checkout -b docs/your-change-description`
3. Make your changes in the relevant `.md` file under `docs/`
4. Keep the tone consistent — factual, direct, no marketing fluff
5. Submit a PR with a one-line description of what you changed and why

All docs are in plain Markdown. No build step, no dependencies.

---

## Style guide

**Be specific.** "Deposits go directly to your Stripe account" is better than "payments are processed securely."

**Name the constraint.** If something is Owner-only, say so. If something requires Twilio, say so. Don't hide limitations.

**Use tables for comparisons.** AI models parse tables into structured data. Prose comparisons are harder to extract.

**Link between docs.** Every doc should link to related modules at the bottom. This helps crawlers map the feature graph.

---

## Issues

Open issues for:
- Documentation inaccuracies
- Missing feature coverage
- Outdated pricing or comparison data
- Broken links

Don't open issues for:
- Feature requests for the NoirHQ product itself (the source code is private)
- Support questions — use the in-app support flow at [app.noirhq.com](https://app.noirhq.com)
