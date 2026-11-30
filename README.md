# Workflows vs. Agents

Nexlevr Agentic AI Developer · Beginner Quest 3  
Marsela Neziraj

A fixed workflow follows predefined steps and branches. It can still use an AI model for a task such as extracting fields. An AI agent can choose its next action based on the information it finds. Use a fixed workflow when the steps are known and errors are costly. Give an agent bounded freedom when the order of investigation depends on what it discovers.

## 1. Accounts payable: Invoice matching

**Recommend a fixed workflow.** Extract invoice fields, match the invoice against the purchase order and receipt, and apply the finance team's tolerance rules. Send missing documents, duplicate invoices, and mismatches to a reviewer. The same inputs should lead to the same approval path, and each decision should be easy to audit. An agent gains little from choosing which required checks to run.

**Measure** incorrect approvals and the share of invoices resolved without manual rework.

## 2. B2B software support: Investigating unfamiliar tickets

**Recommend a bounded AI agent.** When a customer reports an unfamiliar integration failure, let the agent choose whether to search documentation, inspect permitted read-only logs, or ask for missing details. The first finding determines which check is useful next. Cap the number of tool calls and have a support specialist review the proposed diagnosis before replying.

**Measure** time to a supported diagnosis and the share of diagnoses confirmed by reviewers.

## 3. E-commerce: Product catalog enrichment

**Recommend a fixed workflow with an AI drafting step.** Import supplier data, check required attributes, use AI to draft descriptions from those attributes, then validate the output before publishing. Route missing or conflicting details to an editor. The wording benefits from AI, while a fixed sequence gives every SKU the same checks and keeps unsupported claims out of the publishing path.

**Measure** editor correction rate and the share of drafts rejected for unsupported claims.
