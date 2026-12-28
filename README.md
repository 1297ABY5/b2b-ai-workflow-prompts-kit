# B2B AI Workflow Prompts Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for](https://img.shields.io/badge/for-B2B%20founders%20%7C%20operators-blue.svg)](#who-this-is-for)

Free, open-source Markdown prompt templates and CSV starters for **B2B founders and operators anywhere in the world**. They help you use AI assistants for everyday business work: preparing for sales calls, researching your ideal customer, personalising outreach, drafting proposal summaries and SOPs, synthesising customer feedback, extracting meeting actions and reviewing weekly KPIs. They also help you decide which workflows to automate first and track how well your prompts perform.

No sign-up, no email gate, no region-specific assumptions. **Model-agnostic:** the prompts work with any capable chat-based AI assistant. Always review AI output before using it, and don't paste confidential, personal or customer data into tools that aren't approved for it.

## Contents

- [Who this is for](#who-this-is-for)
- [What's included](#whats-included)
- [Quick start](#quick-start)
- [The AI workflow loop](#the-ai-workflow-loop)
- [How to adapt the prompts](#how-to-adapt-the-prompts)
- [Key formulas](#key-formulas)
- [How to use these well](#how-to-use-these-well)
- [Contributing](#contributing)
- [License](#license)

## Who this is for

- B2B founders who use AI assistants for sales, proposals and operations
- Operators, chiefs of staff and team leads standardising how their team uses AI
- Consultants and agencies building repeatable AI-assisted workflows
- Anyone who wants to test and improve prompts instead of rewriting them each time

## What's included

| File | Use it when… | Time to complete |
|---|---|---|
| [`templates/b2b-founder-prompt-library.md`](templates/b2b-founder-prompt-library.md) | You want 10 copy-paste-ready, structured prompts for sales discovery, ICP research, outreach, proposals, SOPs, feedback synthesis, meeting actions and KPI reviews | Minutes per prompt |
| [`templates/workflow-automation-backlog.csv`](templates/workflow-automation-backlog.csv) | You want to list manual processes, estimate hours spent and saved, and prioritise which workflows to automate first | 30–60 min |
| [`templates/prompt-qa-and-version-log.csv`](templates/prompt-qa-and-version-log.csv) | You want to test prompts on real cases, record pass rates and failure modes, and track versions | Ongoing |
| [`checklists/ai-workflow-rollout-and-guardrails-checklist.md`](checklists/ai-workflow-rollout-and-guardrails-checklist.md) | Before rolling an AI workflow out to a team: privacy, human review, fact-checking, formatting, adoption and cost monitoring | 45–60 min |

All rows in the CSV templates are **example data** and are labelled as such. Replace them with your own workflows and results.

## Quick start

```bash
git clone https://github.com/1297ABY5/b2b-ai-workflow-prompts-kit.git
cd b2b-ai-workflow-prompts-kit
```

Or open any file above and click **Raw** to copy it. The CSVs open in Excel, Google Sheets, LibreOffice or Numbers.

1. **Find candidates** for AI help with the [workflow automation backlog](templates/workflow-automation-backlog.csv).
2. **Start from a proven structure** in the [B2B founder prompt library](templates/b2b-founder-prompt-library.md). Replace every `{{placeholder}}` with your own context.
3. **Test before relying on it** and record results in the [prompt QA and version log](templates/prompt-qa-and-version-log.csv).
4. **Roll out safely** with the [AI workflow rollout and guardrails checklist](checklists/ai-workflow-rollout-and-guardrails-checklist.md).
5. Delete any section that doesn't apply.

## The AI workflow loop

```
 Automation backlog ──► Pick a workflow ──► Adapt a prompt from the library ──► Test on real cases ──► Log pass rate & failures ──► Revise version ──► Roll out with guardrails ──► Monitor
```

## How to adapt the prompts

Each prompt in the library follows the same structure:

1. **Role**: who the assistant should act as.
2. **Context**: the background it needs, supplied by you.
3. **Task**: what to produce.
4. **Inputs**: your source material, clearly separated from instructions.
5. **Constraints**: what to avoid, including not inventing facts.
6. **Output format**: the structure you want back.

Tips:

- Give real source material instead of asking the assistant to recall facts. Ask it to say when information is missing.
- Ask for a fixed output format so results are easy to compare and review.
- Keep a copy of each prompt version you approve, and note changes in the QA log.
- Remove or redact personal data before pasting inputs.

## Key formulas

**Workflow automation backlog**

| Column | Formula used in the example rows |
|---|---|
| Priority Score | Expected Hours Saved/Month ÷ Complexity factor (Low = 1, Medium = 2, High = 3) |

A higher score means more expected time saved per unit of implementation complexity. Expected hours saved should not exceed manual hours per month.

**Prompt QA and version log**

| Column | Formula used in the example rows |
|---|---|
| Pass Rate % | Test cases passed ÷ Test Case Count × 100 |

Decide in advance what counts as a "pass" for each workflow (for example: factually accurate, follows the format, right length, no invented details) and apply the same standard across versions.

## How to use these well

- **Keep a human in the loop** for anything sent to customers, prospects, employees or partners.
- **Check facts.** AI assistants can produce confident but incorrect statements, figures or sources.
- **Protect data.** Follow your privacy obligations and your AI tool's data settings; redact personal and confidential information.
- **Test on several cases,** including difficult ones, before rolling a prompt out.
- **Measure time saved honestly** after rollout, not only estimated beforehand.
- **Follow outreach and marketing laws** that apply where you and your recipients are, including consent and opt-out rules.

## Contributing

Contributions from anywhere in the world are welcome: better wording, translations, new prompts, or lessons from testing prompts in real workflows. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Rustic Ridge. Use, adapt and share freely, including commercially. Templates are not legal, privacy or compliance advice.

---

<sub>

**Want the full Excel/PDF toolkit?** These starters cover the essentials. From [Rustic Ridge](https://rusticridge.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=b2b-ai-workflow-prompts-kit): the paid [The B2B Founder's AI Prompt & Automation Workflow Playbook](https://rusticridge.gumroad.com/l/b2b-ai-workflow-playbook/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=b2b-ai-workflow-prompts-kit), also available on [Payhip](https://payhip.com/b/7sc5z?utm_source=github&utm_medium=readme&utm_campaign=b2b-ai-workflow-prompts-kit), [Ko-fi](https://ko-fi.com/s/71ebef5a37?utm_source=github&utm_medium=readme&utm_campaign=b2b-ai-workflow-prompts-kit) and [Fourthwall](https://rustic-ridge-shop.fourthwall.com/products/b2b-ai-workflow-playbook?utm_source=github&utm_medium=readme&utm_campaign=b2b-ai-workflow-prompts-kit). Use code `LAUNCH25` for 25% off on Gumroad. Want all 10 toolkits? Get the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=starter_repos&utm_content=b2b-ai-workflow-prompts-kit).

</sub>
