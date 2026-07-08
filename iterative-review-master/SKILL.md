---
name: iterative-review-master
description: "Universal document review and revision workflow for product specs, technical designs, contracts, strategy plans, SOPs, trading or quantitative strategies, and other documents. Use when the user asks to review a document, run iterative review, strictly audit and optimize a document, find logical holes in a spec, or explicitly says to use Iterative Review Master."
---

# Iterative Review Master

## Purpose

Use this skill to run a closed loop of review, revision, regression checking, and re-review on a user-provided document until it has no Critical defects and no High-risk defects in the agreed review dimensions.

Treat the submitted document as `V1.0`. The final deliverable must include an iteration log, the full corrected `V-Final` document, and a defect-clearance certificate.

## Scope Confirmation

Before the first review, confirm the document type and review dimensions.

If the user already states the document type and dimensions, restate them briefly and proceed. If either is missing and cannot be inferred safely, ask a concise clarification question before iterating.

Always include these default review dimensions unless the user explicitly removes one:

- Logic consistency: internal contradictions, inconsistent assumptions, conflicting conditions, or broken causal chains.
- Completeness: missing scenarios, missing boundary cases, missing dependencies, unstated preconditions, or missing acceptance conditions.
- Feasibility / implementability: requirements that cannot be executed, conflict with known systems, exceed real constraints, or lack operational steps.
- Risk and boundary cases: extreme inputs, failure paths, degraded modes, abuse cases, rollback, and recovery.
- Clarity and verifiability: vague language, subjective terms, unverifiable claims, undefined metrics, and ambiguous owners or deadlines.

Add type-specific dimensions when the document type matches:

| Document Type | Extra Review Dimensions |
| --- | --- |
| Trading / quantitative strategy | Strategy logic correctness, accounting and cash-flow correctness, risk-control gate completeness, backtest and validation standards |
| Product spec / PRD | User journey completeness, technical dependency clarity, business logic closure, testable acceptance criteria |
| Technical design / architecture | Existing-system compatibility, data-model extensibility, API contract consistency, migration safety |
| Contract / legal document | Clause consistency, legal risk, responsibility assignment, precise wording |
| Process / SOP document | Step completeness, exception handling, role ownership, measurability |

Include any user-specified custom dimensions exactly and keep them visible in the final clearance certificate.

## Iteration Loop

Run the loop as many times as needed:

1. Review the current version against every confirmed dimension.
2. Produce a defect list classified as Critical, High, Medium, or Low.
3. Revise the document to remove all Critical and High defects found in that round. Also fix Medium defects when they are logic errors, feasibility blockers, missing required scenarios, or cheap clarity fixes.
4. Run regression checks against the previous version: confirm that the revision did not remove correct requirements, weaken safeguards, introduce contradictions, or break previously resolved paths.
5. Promote the revised document to the next version and repeat.

Use this severity scale:

- Critical: makes the document unusable, internally impossible, legally or financially dangerous, or likely to cause catastrophic implementation or decision failure.
- High: likely to cause major rework, user harm, serious operational risk, major ambiguity, or failure of a core workflow.
- Medium: meaningful gap or ambiguity that should be tracked, but does not block safe use if explicitly bounded.
- Low: wording, polish, organization, or minor completeness issue that does not materially change correctness.

Do not stop after only one pass unless the strict stop condition is satisfied.

## Stop Conditions

Stop only when all of these are true:

- Critical defects = 0.
- High defects = 0.
- Medium defects <= 2.
- Any remaining Medium defects are known, explicitly accepted, non-functional limitations. They must not be logic errors, feasibility blockers, missing safety controls, or unresolved contradictions.

Exception to avoid infinite loops: if three consecutive iterations find no new defects but the document still cannot satisfy the strict standard, stop and label the current version as:

`經三次無新增缺陷審查，審查能力已達極限，建議人工覆核。`

When using this exception, still provide the required final output sections and make the residual risk explicit.

## Revision Rules

- Be strict. Even strong documents must be challenged through edge cases, inconsistent assumptions, existing-system conflicts, error paths, and adversarial interpretations.
- Do not hand-wave. Every material change must state where it changed, why it changed, and what it became.
- Preserve useful original content. Do not rewrite style-only sections in ways that change meaning without a defect-based reason.
- Keep version history internally clear: `V1.0`, `V2.0`, `V3.0`, ... `V-Final`.
- Treat regression testing as mandatory after every revision.
- If the source document is a file format that needs extraction or editing, use the appropriate file/document tools while preserving structure as much as possible.

## Required Final Output

When the loop ends, output exactly these three parts in order.

### 第一部分：迭代日誌（濃縮表格）

Use this table shape:

| 迭代輪次 | 審查對象 | Critical | High | Medium | 本次修改重點 |
| --- | --- | ---: | ---: | ---: | --- |
| 第1輪 | V1.0 | X | X | X | 具體列出修改章節、原因、改成什麼 |
| 第2輪 | V2.0 | X | X | X | 具體列出修改章節、原因、改成什麼 |
| 最終輪 | V(N-1) | 0 | 0 | <=2 | 宣告停止原因 |

If the table cell cannot fit all Critical/High fixes clearly, add a short "重大修改對照" note inside this first part.

### 第二部分：最終版本（V-Final 完整全文）

Start the final document with this exact marker, filling in the actual number of review rounds:

`✅ 本版本已通過 X 輪內部自我審查，確認無致命與高風險缺陷。`

Then provide the complete final document text. Do not omit core content.

### 第三部分：缺陷清空確認書

Confirm every review dimension with concrete evidence:

- 邏輯一致性：state the key paths or assumptions checked and confirm no contradictions remain.
- 完整性：state the missing scenarios or dependencies that were added or confirmed.
- 可行性：state the real constraints, systems, actors, or execution requirements checked.
- 風險與邊界：state the extreme, error, degraded, rollback, or recovery cases checked.
- 清晰度：state the vague terms, unverifiable claims, or ambiguous ownership wording removed or tightened.
- Custom dimensions: include one confirmation item for every user-added dimension.

If any Medium limitations remain under the stop condition, list them here as accepted non-functional limitations with their impact boundary.
