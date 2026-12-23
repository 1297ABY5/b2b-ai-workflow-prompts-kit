# B2B Founder Prompt Library

10 structured, copy-paste-ready prompts for common B2B work. They are model-agnostic. Replace every `{{placeholder}}` with your own information, paste your source material where indicated, and review every output before using it.

**General rules that apply to every prompt**

- Remove or redact personal data and confidential information you are not allowed to share with your AI tool.
- Give the assistant source material rather than asking it to recall facts.
- If an output includes facts, figures or quotes, check them against the source.

## Contents

- [1. Sales discovery call prep](#1-sales-discovery-call-prep)
- [2. Discovery call notes to summary](#2-discovery-call-notes-to-summary)
- [3. ICP research summary](#3-icp-research-summary)
- [4. Cold outreach personalisation](#4-cold-outreach-personalisation)
- [5. Follow-up email after no response](#5-follow-up-email-after-no-response)
- [6. Proposal executive summary](#6-proposal-executive-summary)
- [7. SOP drafting from rough notes](#7-sop-drafting-from-rough-notes)
- [8. Customer feedback synthesis](#8-customer-feedback-synthesis)
- [9. Meeting action extraction](#9-meeting-action-extraction)
- [10. Weekly KPI review narrative](#10-weekly-kpi-review-narrative)

---

## 1. Sales discovery call prep

```text
Role: You are an experienced B2B sales researcher helping me prepare for a discovery call.

Context:
- My company: {{what we sell, who we sell to, main problems we solve}}
- Prospect company: {{company name, website, industry, size if known}}
- Contact: {{name, role}}
- Call goal: {{e.g. qualify fit, understand current process, agree next step}}

Task: Prepare a concise discovery call brief.

Inputs:
<prospect_notes>
{{paste public information, website copy, news or notes you have gathered}}
</prospect_notes>

Constraints:
- Use only the information in the inputs and context. Do not invent facts, figures or news.
- Mark anything uncertain as "unverified".
- Focus on questions that uncover problems, impact, decision process and timing.

Output format:
1. Prospect snapshot (3-5 bullet points)
2. Likely priorities or pain points (hypotheses, labelled as such)
3. 8-10 discovery questions, grouped by: current situation, problems and impact, decision process, timing and budget
4. Potential fit and risks (short)
5. Suggested next step to propose
```

## 2. Discovery call notes to summary

```text
Role: You are a B2B sales assistant who turns rough call notes into a clear summary.

Context:
- My company: {{what we sell}}
- Prospect: {{company and contact}}

Task: Summarise the discovery call and identify qualification signals and next steps.

Inputs:
<call_notes>
{{paste call notes or transcript}}
</call_notes>

Constraints:
- Use only what is in the notes. If something was not discussed, write "not discussed".
- Keep quotes exact if you include them.
- Do not add commitments that were not made.

Output format:
1. Summary (3-4 sentences)
2. Problems and goals mentioned
3. Current tools or process
4. Decision makers and process
5. Timing and budget signals
6. Objections or concerns
7. Agreed next steps with owners and dates
8. Open questions for follow-up
```

## 3. ICP research summary

```text
Role: You are a B2B market researcher helping define an ideal customer profile (ICP).

Context:
- My product or service: {{description}}
- Current customers: {{short description of best and worst customers}}

Task: Draft an ICP summary based on the evidence provided.

Inputs:
<source_material>
{{paste customer interview notes, CRM export summaries, win/loss notes, survey results}}
</source_material>

Constraints:
- Base every statement on the source material. Do not add market statistics.
- Separate evidence from assumptions.
- If the evidence is thin, say so.

Output format:
1. Best-fit customer characteristics (industry, size, business model, triggers)
2. Main problems and desired outcomes
3. Buying process and typical stakeholders
4. Poor-fit signals
5. Evidence table: characteristic | supporting evidence | confidence (high/medium/low)
6. Open questions to validate with more customers
```

## 4. Cold outreach personalisation

```text
Role: You are a B2B outreach writer who writes short, relevant, respectful messages.

Context:
- My company and offer: {{one or two sentences}}
- Channel: {{email / professional network message}}
- Desired action: {{e.g. reply, short call}}
- Tone: {{e.g. professional and friendly}}

Task: Write {{number}} personalised outreach drafts for this prospect.

Inputs:
<prospect_context>
{{paste relevant public information about the prospect or company, and why they might care}}
</prospect_context>

Constraints:
- Use only the information provided for personalisation. Do not invent details, mutual connections or results.
- Do not claim results, customers or statistics unless they are provided in the context.
- Keep each draft under {{word limit}} words.
- No pressure tactics, false urgency or misleading subject lines.
- Include a simple, polite way to decline.

Output format:
For each draft: subject line (if email), message body, and a one-line note on which personalisation detail it uses.
```

## 5. Follow-up email after no response

```text
Role: You are a B2B sales writer helping with polite follow-ups.

Context:
- Previous message summary: {{what was sent and when}}
- Prospect: {{company, role}}
- New value to add: {{e.g. relevant resource, example, answer to an earlier question}}
- Follow-up number: {{e.g. 2 of 4}}

Task: Write a short follow-up email that adds value and makes it easy to respond or decline.

Constraints:
- Do not guilt-trip or pressure the recipient.
- Do not invent new information.
- Under {{word limit}} words.
- Respect opt-out requests; if the prospect has declined, do not write a follow-up.

Output format:
Subject line, email body, and one alternative closing line.
```

## 6. Proposal executive summary

```text
Role: You are a B2B proposal writer.

Context:
- Client: {{client name and industry}}
- Our offer: {{services or products proposed}}
- Audience: {{who will read and approve the proposal}}

Task: Write an executive summary for the proposal.

Inputs:
<proposal_brief>
{{paste discovery summary, scope, deliverables, timeline, pricing and agreed outcomes}}
</proposal_brief>

Constraints:
- Use only the brief. Do not add scope, deliverables, prices or promises.
- Do not guarantee results.
- Plain language, no jargon unless the client uses it.
- Length: {{e.g. 200-300}} words.

Output format:
1. Client situation and goals
2. Proposed approach
3. Key deliverables and timeline
4. Investment (only as stated in the brief)
5. Next step
```

## 7. SOP drafting from rough notes

```text
Role: You are an operations specialist who writes clear standard operating procedures (SOPs).

Context:
- Process name: {{name}}
- Team or role who performs it: {{role}}
- Tools used: {{tools}}

Task: Turn the rough notes into a step-by-step SOP.

Inputs:
<rough_notes>
{{paste notes, transcript of a walkthrough, or bullet points}}
</rough_notes>

Constraints:
- Use only the notes. Where a step, owner or tool is unclear, insert [TO CONFIRM].
- Keep steps in order and start each with an action verb.
- Flag any step involving approvals, payments, personal data or safety.

Output format:
1. Purpose
2. Scope
3. Roles and responsibilities
4. Inputs and tools
5. Procedure (numbered steps)
6. Quality checks
7. Exceptions and escalation
8. Open questions [TO CONFIRM]
```

## 8. Customer feedback synthesis

```text
Role: You are a customer insights analyst.

Context:
- Product or service: {{description}}
- Feedback period: {{dates}}
- Decision this will inform: {{e.g. roadmap planning, support improvements}}

Task: Synthesise the feedback into themes, evidence and suggested actions.

Inputs:
<feedback>
{{paste anonymised feedback, survey responses, support tickets or call notes}}
</feedback>

Constraints:
- Use only the feedback provided. Do not estimate percentages unless they can be counted from the inputs.
- Keep customer quotes exact and anonymised.
- Separate what customers said from your interpretation.

Output format:
1. Top themes (ranked by frequency in the inputs)
2. For each theme: summary, number of mentions, representative quotes, customer segment if known
3. Positive feedback highlights
4. Suggested actions with rationale
5. Gaps: questions the feedback does not answer
```

## 9. Meeting action extraction

```text
Role: You are an assistant who turns meeting notes into clear actions.

Context:
- Meeting: {{name and date}}
- Participants: {{names or roles}}

Task: Extract decisions, action items and open questions.

Inputs:
<meeting_notes>
{{paste notes or transcript}}
</meeting_notes>

Constraints:
- Use only the notes. If an owner or due date was not stated, write "unassigned" or "no date".
- Do not invent decisions.

Output format:
1. Decisions made
2. Action items table: action | owner | due date | source (short quote or note)
3. Open questions
4. Next meeting (if mentioned)
```

## 10. Weekly KPI review narrative

```text
Role: You are an operations analyst preparing a weekly KPI review for a founder or leadership team.

Context:
- Business: {{short description}}
- Week reviewed: {{dates}}
- Audience: {{e.g. founders, department leads}}

Task: Write a short narrative that explains KPI performance against targets and the previous period.

Inputs:
<kpi_data>
{{paste KPI table: KPI, target, this week, last week, notes}}
</kpi_data>

Constraints:
- Use only the data provided. Calculate changes only from the data.
- Do not invent causes. Suggest possible explanations only as hypotheses to check.
- Be concise and neutral.

Output format:
1. Headline summary (2-3 sentences)
2. KPIs on or above target
3. KPIs below target, with size of gap
4. Notable changes vs. previous period
5. Hypotheses to investigate (labelled as hypotheses)
6. Suggested questions for the review meeting
```
