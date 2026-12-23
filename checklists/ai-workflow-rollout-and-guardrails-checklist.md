# AI Workflow Rollout and Guardrails Checklist

Use this checklist before rolling an AI-assisted workflow out to a team, and revisit it periodically. Data protection, employment and sector rules vary by country and industry, so check the requirements that apply to you.

**Workflow:** [name] · **Owner:** [name] · **Team(s):** [teams] · **AI tool(s):** [tools] · **Review date:** [YYYY-MM-DD]

## 1. Data privacy and PII redaction

- [ ] List what data the workflow uses (customer, prospect, employee, financial, confidential).
- [ ] Check whether personal data is involved and which privacy rules apply.
- [ ] Confirm the AI tool is approved for this type of data, including its data retention and training settings.
- [ ] Define what must be removed or redacted before input (names, emails, phone numbers, IDs, payment details).
- [ ] Avoid entering confidential information covered by client contracts or NDAs unless permitted.
- [ ] Limit access to prompts, inputs and outputs to people who need them.

## 2. Human-in-the-loop review gates

- [ ] Identify outputs that go to customers, prospects, employees, partners or the public.
- [ ] Require human review and approval before any external output is sent or published.
- [ ] Name who reviews each type of output and what they check.
- [ ] Keep humans responsible for decisions about people (hiring, performance, credit, legal matters).
- [ ] Define what to do when the output is wrong or unclear.

## 3. Hallucination and fact-check standards

- [ ] Provide source material in prompts instead of relying on the model's memory.
- [ ] Require outputs to flag missing information rather than fill gaps.
- [ ] Check facts, figures, quotes, names and sources against originals.
- [ ] Define a pass/fail standard for the workflow and test prompts on several real cases, including difficult ones.
- [ ] Record results in [`templates/prompt-qa-and-version-log.csv`](../templates/prompt-qa-and-version-log.csv).

## 4. Output formatting and quality

- [ ] Define the required output format (sections, tables, length, tone).
- [ ] Check outputs follow brand, tone and language guidelines.
- [ ] Check for biased, inappropriate or discriminatory content.
- [ ] Store approved prompt versions in one shared location with version numbers.
- [ ] Document how to use the prompt, with an example input and output (anonymised).

## 5. Team adoption

- [ ] Explain the purpose of the workflow and what it does and does not do.
- [ ] Train users on prompts, review steps and data rules.
- [ ] Provide a channel for feedback and reporting problems.
- [ ] Collect examples of good and bad outputs to improve prompts.
- [ ] Review whether the workflow actually saves time or improves quality after rollout.

## 6. Cost and usage monitoring

- [ ] Estimate expected usage and cost before rollout.
- [ ] Track actual usage and cost monthly.
- [ ] Set usage limits or alerts if the tool supports them.
- [ ] Review whether cheaper or simpler approaches would work for some tasks.
- [ ] Re-test prompts when models, tools or processes change.

## Rollout decision

| Question | Answer |
|---|---|
| Data rules defined and followed? | |
| Human review gates in place? | |
| Prompt tested with acceptable pass rate? | |
| Team trained? | |
| Decision | [Roll out / Pilot / Revise / Stop] |
