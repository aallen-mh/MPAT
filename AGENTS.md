# AGENTS.md

This file gives Codex and other coding agents the operating instructions for building the Moorhouse Project Assurance Tool (MPAT). It should be read alongside `product-spec.md`.

---

## 1. Product Context

MPAT is a project/programme assurance application for Moorhouse Consulting. It supports methodology-based assurance assessments, maturity scoring, document evidence review, AI-assisted quality assessment, risk and prioritisation outputs, roadmap generation, and executive reporting.

The core product promise is: **structured assurance, evidence-led judgement, expert-in-the-loop review, and decision-ready outputs**.

Never treat AI output as final assurance judgement. AI-generated findings must be reviewable, editable, rejectable, and traceable to evidence.

---

## 2. Source of Truth

Use these files as the primary product references:

1. `product-spec.md` - product, functional, data, scoring, API, and acceptance requirements.
2. `AGENTS.md` - implementation rules and agent behaviour.
3. Future ADRs in `/docs/adr/` - architectural decisions, once created.
4. Tests - executable specification for scoring, permissions, and report behaviour.

When requirements conflict, prefer this order:

1. Explicit user instruction in the current task.
2. `product-spec.md`.
3. `AGENTS.md`.
4. Existing tests and code conventions.

If the user request would weaken data security, auditability, assessment isolation, or human review of AI outputs, flag the concern and implement the safer interpretation.

---

## 3. Build Principles

1. **Evidence first:** Findings, risks, and recommendations should link back to survey responses, documents, or human rationale.
2. **Human in the loop:** AI can suggest; Moorhouse users confirm.
3. **Assessment isolation:** Never mix data across assessments, clients, or organisations.
4. **Traceability:** Keep audit logs for material actions.
5. **Configurable methodologies:** Avoid hard-coding PRINCE2, MSP, MoP, government, regulator, or client frameworks into business logic.
6. **Versioned templates:** Assessments must preserve the methodology version used at creation.
7. **Pure scoring logic:** Scoring functions should be deterministic, testable, and independent of UI.
8. **Structured AI outputs:** AI responses must be parsed and validated against schemas before persistence.
9. **Secure by default:** Least privilege access and safe file handling are required.
10. **Simple MVP first:** Prioritise working assessment, scoring, document review, and Markdown reporting before advanced exports.

---

## 4. Recommended Repository Structure

Adapt this to the actual stack, but keep the same separation of concerns.

```text
/
  AGENTS.md
  product-spec.md
  README.md
  docs/
    adr/
    prompts/
    methodology/
  src/
    app/ or pages/
    components/
      assessment/
      survey/
      documents/
      charts/
      reports/
      risks/
      roadmap/
    domain/
      scoring/
      methodologies/
      assessments/
      documents/
      risks/
      recommendations/
      reports/
    server/ or api/
      routes/
      services/
      jobs/
    ai/
      prompts/
      schemas/
      reviewers/
      retrieval/
    db/
      schema/
      migrations/
      seed/
    lib/
      auth/
      storage/
      audit/
      validation/
  tests/
    unit/
    integration/
    e2e/
```

---

## 5. Domain Language

Use these exact domain terms in code and UI unless the user changes them:

- Assessment
- Methodology
- Category
- Question
- Survey Response
- Client Self-Assessment
- Moorhouse Expert Assessment
- Evidence Document
- Document Quality Review
- AI Finding
- Human Review
- Risk
- Recommendation
- Prioritisation Matrix
- Roadmap
- Health Report
- Delivery Confidence
- Value for Money

Use British English in user-facing text where natural, for example "programme", "prioritisation", and "artefact".

---

## 6. Core Categories

Every seeded methodology must include these MPAT categories:

1. Governance
2. Business Cases
3. Planning
4. Risk & Dependencies
5. Benefits
6. Finance
7. Resources
8. Quality
9. Change Control
10. Delivery Approach

Do not rename these categories casually, because charts, reports, and score comparisons depend on consistent category labels.

---

## 7. Scoring Rules

### 7.1 Maturity Score

Use the 1-4 maturity scale:

| Score | Label |
|---:|---|
| 1 | Not present |
| 2 | Inconsistent |
| 3 | Consistent |
| 4 | Regularly reviewed and updated |

### 7.2 Implementation Rules

- Store scores as integers where possible.
- Validate that maturity scores are always 1, 2, 3, or 4.
- Category scores may be decimal averages.
- Gap analysis must support client score vs Moorhouse expert score.
- Keep scoring functions pure and covered by unit tests.
- Do not calculate score labels in multiple places; centralise label mapping.

### 7.3 Required Scoring Functions

Implement and test functions equivalent to:

```ts
calculateCategoryScore(responses, questions): number
calculateOverallScore(categoryScores, categoryWeights?): number
calculateScoreGap(clientScore, moorhouseScore): number
classifyGap(absGap): 'aligned' | 'minor_divergence' | 'material_divergence' | 'significant_divergence'
calculateDocumentQualityScore(dimensionScores): number
calculateRiskSeverity(likelihood, impact): number
classifyPriorityQuadrant(impact, effort): 'quick_win' | 'major_initiative' | 'fill_in' | 'deprioritise'
```

---

## 8. AI Implementation Rules

### 8.1 AI Must Never Be Final by Default

Any AI-generated object must have a lifecycle status:

- `suggested`
- `accepted`
- `edited`
- `rejected`
- `superseded`

Only `accepted` or `edited` findings should appear in final reports.

### 8.2 AI Output Validation

AI outputs must be structured JSON and validated before persistence. Use a schema validator such as Zod, Pydantic, or equivalent.

Do not store or render AI output that fails validation. Instead, show a safe error state and allow retry.

### 8.3 AI Evidence Requirements

For each AI finding, attempt to capture:

- Source document ID
- Page, section, sheet, slide, or paragraph reference where available
- Evidence snippet where safe and useful
- Confidence level
- Rationale

Never fabricate a source reference. If no source reference is available, set confidence lower and say evidence reference is unavailable.

### 8.4 Retrieval Boundaries

Every AI retrieval request must be scoped by `assessmentId`. If the retrieval layer does not support hard filtering by assessment, do not use it for client documents.

### 8.5 Prompt Storage

Keep prompts in version-controlled files, for example:

```text
src/ai/prompts/document-quality-review.md
src/ai/prompts/risk-suggestion.md
src/ai/prompts/report-drafting.md
```

Include prompt version in stored AI review metadata.

---

## 9. Security and Permissions Rules

### 9.1 Roles

Implement at least these roles:

- `admin`
- `methodology_owner`
- `consultant`
- `client_contributor`
- `viewer`

### 9.2 Permission Rules

- Client contributors can only access assigned assessments.
- Client contributors must not see internal Moorhouse notes unless explicitly shared.
- Viewers are read-only.
- Methodology owners can manage methodology templates but should not automatically access every client assessment.
- Admin actions must be audited.

### 9.3 File Handling

- Never trust uploaded filenames.
- Validate file type and size.
- Store original files outside the web root.
- Store extracted text separately from original files.
- Mark documents as `superseded` rather than silently replacing evidence.
- Keep document access assessment-scoped.

---

## 10. API and Service Rules

- Validate all request bodies at the API boundary.
- Keep business logic out of route handlers where practical.
- Use service/domain functions for scoring, report assembly, AI review orchestration, and permissions checks.
- Return consistent error shapes.
- Never expose internal IDs that are not needed by the UI.
- Avoid leaking stack traces in API responses.

Suggested error shape:

```ts
type ApiError = {
  error: {
    code: string;
    message: string;
    details?: unknown;
  };
};
```

---

## 11. UI Rules

- Prioritise clarity over visual novelty.
- Make score definitions visible near scoring controls.
- Always show whether a score is client-entered, Moorhouse-entered, AI-suggested, or human-confirmed.
- Show empty states for missing survey responses, documents, risks, and reports.
- Show loading and error states for document extraction and AI review.
- Use accessible labels for charts and forms.
- Do not rely on colour alone to communicate risk or status.

---

## 12. Report Generation Rules

Reports must include these sections:

1. Executive Summary
2. Health Report
3. Category Scores
4. Strengths
5. Weaknesses
6. Emerging Risks
7. Risk Heat Map
8. Prioritisation Matrix
9. Roadmap: 0-30 days, 30-90 days, 90-365 days
10. Delivery Confidence
11. Document Quality Scores
12. Value for Money Summary

When generating narrative:

- Prefer concise, evidence-backed findings.
- Separate confirmed findings from AI-suggested draft content.
- Do not overstate confidence.
- Preserve Moorhouse reviewer edits.
- Do not overwrite human-authored report sections without explicit user action.

---

## 13. Testing Expectations

### 13.1 Unit Tests

Required for:

- Maturity score validation.
- Category score calculation.
- Overall score calculation.
- Gap classification.
- Document quality score calculation.
- Risk severity calculation.
- Impact x Effort quadrant classification.
- Delivery confidence derivation.
- Permission checks.
- AI output schema validation.

### 13.2 Integration Tests

Required for:

- Create assessment from methodology.
- Submit client survey response.
- Submit Moorhouse expert response.
- Upload document metadata.
- Run mocked AI document review.
- Accept/reject AI finding.
- Generate Markdown report.
- Enforce assessment-level access isolation.

### 13.3 E2E Smoke Tests

At minimum:

1. Consultant creates assessment.
2. User completes survey.
3. User uploads evidence.
4. Mock AI review completes.
5. Consultant accepts selected AI findings.
6. Consultant generates report.
7. Report includes scores, risks, roadmap, and document quality section.

---

## 14. Seed Data Instructions

Seed an initial methodology named `MPAT Core Assurance`. It should include:

- The ten MPAT categories.
- The 1-4 maturity score labels.
- At least three questions per category.
- Expected evidence examples by category.

Do not block the build waiting for perfect PRINCE2/MSP/MoP/HM Government/regulator mapping. Implement methodology extensibility first, then refine content.

---

## 15. Coding Style

Use the conventions of the existing repository. If creating a new repository:

- Use TypeScript for frontend and shared domain logic where possible.
- Enable strict type checking.
- Prefer small pure functions for calculations.
- Prefer explicit types for domain objects.
- Keep components focused and composable.
- Use meaningful names over abbreviations.
- Avoid premature abstraction, but do not duplicate scoring or permission logic.

---

## 16. Git and Change Discipline

For each implementation task:

1. Read the relevant section of `product-spec.md`.
2. Identify affected domain objects, APIs, UI components, and tests.
3. Make the smallest coherent change.
4. Add or update tests.
5. Run lint/typecheck/tests where available.
6. Update docs when behaviour changes.

Do not make large unrelated refactors during feature work.

---

## 17. Suggested First Build Sequence

1. Project scaffold, linting, formatting, test runner.
2. Domain models and validation schemas.
3. Seed methodology and categories.
4. Assessment creation flow.
5. Survey response flow for client and Moorhouse scoring.
6. Scoring and gap dashboard.
7. Document upload metadata and storage abstraction.
8. Mock document extraction pipeline.
9. AI document review interface with mocked provider.
10. Human review of AI findings.
11. Risk register and heat map.
12. Prioritisation matrix.
13. Roadmap editor.
14. Markdown report generator.
15. Permissions and audit hardening.

---

## 18. Done Criteria for Agents

A task is complete only when:

- The requested behaviour works.
- Relevant tests are added or updated.
- Typecheck and lint pass where configured.
- Edge cases are handled.
- User-facing copy is clear and uses MPAT terminology.
- Permissions are respected.
- Assessment data isolation is maintained.
- AI output is validated and reviewable where applicable.
- Documentation is updated if the task changes behaviour or architecture.

---

## 19. Red Flags

Stop and ask for direction, or implement the safer option and document the assumption, if a task requires:

- Exposing one client assessment to another client.
- Treating AI findings as final without human review.
- Removing audit logging for material actions.
- Storing uploaded files in a public location.
- Sending restricted documents to an AI provider without an approved configuration.
- Hard-coding one methodology in a way that prevents future framework support.
- Overwriting human report edits with regenerated AI text.

---

## 20. Local Development Commands

Update this section once the stack is chosen.

Suggested placeholders:

```bash
npm install
npm run dev
npm run lint
npm run typecheck
npm test
npm run test:e2e
```

If using Python services:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest
```

---

## 21. Agent Notes

When in doubt, implement MPAT as a configurable assurance platform rather than a one-off questionnaire. The application should make it easy for Moorhouse to maintain methodologies, compare client and expert perspectives, evidence judgements, and produce high-quality assurance outputs.
