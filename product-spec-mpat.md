# MPAT Technical Product Specification

**Product name:** Moorhouse Project Assurance Tool (MPAT)  
**Primary users:** Moorhouse consultants, project assurance leads, client programme teams, sector SMEs  
**Purpose:** MPAT provides a structured, evidence-led project/programme assurance assessment using selected methodologies, maturity survey scoring, expert-in-the-loop review, AI-assisted document quality assessment, and decision-ready assurance outputs.

---

## 1. Product Overview

MPAT is a web application for assessing the health, maturity, risk profile, and delivery confidence of projects and programmes. Users select an assessment methodology, complete a maturity survey across ten core categories, upload supporting programme artefacts, and receive structured outputs including an executive summary, category health report, risk heat map, improvement roadmap, prioritisation matrix, delivery confidence view, document quality scores, and value-for-money summary.

The application must support both client self-assessment and Moorhouse expert assessment. The gap between those views is a core analytical feature. AI may assist with document review and draft narrative generation, but final assurance judgements should remain traceable and reviewable by Moorhouse users.

---

## 2. Goals and Non-Goals

### 2.1 Goals

1. Provide configurable assurance methodologies, initially including:
   - PRINCE2, MSP, MoP best-practice frameworks.
   - HM Government standards such as Green Book, Orange Book, Magenta Book, and Blue Book.
   - Regulator frameworks, for example Ofgem, Ofwat, Ofcom, NISTA, IPA, and others to be maintained with sector teams.
   - Client-specific governance or delivery frameworks.
2. Support a structured maturity survey across ten standard categories:
   - Governance
   - Business Cases
   - Planning
   - Risk & Dependencies
   - Benefits
   - Finance
   - Resources
   - Quality
   - Change Control
   - Delivery Approach
3. Capture two parallel assessment perspectives:
   - Client self-assessment.
   - Moorhouse expert assessment.
4. Score each maturity question on a 1-4 scale:
   - 1: Not present
   - 2: Inconsistent
   - 3: Consistent
   - 4: Regularly reviewed and updated
5. Allow document uploads for programme artefacts including business cases, PIDs, RAID logs, plans, benefits profiles, financials, governance artefacts, budgets, timelines, benefits forecasts, delivery approaches, and related evidence.
6. Use AI to assist with document quality scoring against:
   - Completeness
   - Clarity
   - Alignment
   - Evidence
   - Consistency
   - Version control
7. Produce structured outputs for assurance decision-making:
   - Executive summary
   - Health report
   - Risk heat map
   - Impact x Effort prioritisation matrix
   - Roadmap across 0-30 days, 30-90 days, and 90-365 days
   - Spider or vertical bar chart comparing current client view with Moorhouse target/expert view
   - Delivery confidence view for time, cost, and benefits likelihood
   - Per-artifact and overall document quality scores
   - Value-for-money summary

### 2.2 Non-Goals for MVP

1. MPAT is not a replacement for Moorhouse professional judgement.
2. MPAT does not automatically certify a programme as compliant with a framework.
3. MPAT does not need to support real-time collaborative editing in MVP.
4. MPAT does not need fully automated ingestion of every document type in MVP; PDF, DOCX, XLSX, CSV, PPTX, and plain text should be prioritised.
5. MPAT does not need to expose client-facing AI reasoning. It should expose concise findings, references, and confidence indicators.

---

## 3. User Personas

### 3.1 Moorhouse Consultant

Needs to configure an assessment, review client inputs, upload evidence, perform expert scoring, challenge assumptions, and generate assurance outputs.

### 3.2 Engagement Lead / Partner

Needs an executive-level view of programme health, key risks, confidence, and recommended actions.

### 3.3 Client Programme Team Member

Needs to complete the survey, provide supporting documents, review outputs, and understand improvement actions.

### 3.4 Sector SME / Methodology Owner

Needs to maintain sector-specific/regulator frameworks, question banks, scoring guidance, and assessment templates.

### 3.5 Admin

Needs to manage users, organisations, permissions, templates, retention policies, audit logs, and AI configuration.

---

## 4. Core User Journeys

### 4.1 Create an Assessment

1. User creates a new client/project assessment.
2. User enters project metadata:
   - Client name
   - Programme/project name
   - Sector
   - Assessment date
   - Assessment owner
   - Confidentiality classification
   - Assessment type
3. User selects methodology.
4. System loads relevant category structure, question bank, scoring rubric, and document expectations.
5. User invites contributors where required.

### 4.2 Complete Client Self-Assessment

1. Client or Moorhouse user opens the survey.
2. User answers questions by category using the 1-4 maturity scale.
3. User adds commentary, evidence references, and confidence level per answer.
4. User saves draft progress.
5. User submits self-assessment.

### 4.3 Complete Moorhouse Expert Assessment

1. Moorhouse user reviews client answers and uploaded evidence.
2. Moorhouse user enters expert scores using the same 1-4 scale.
3. User adds rationale, caveats, and recommendations.
4. System calculates score gaps and highlights material divergence.
5. User finalises the expert assessment.

### 4.4 Upload and Review Documents

1. User uploads programme artefacts.
2. User tags each document by artefact type, category relevance, methodology relevance, and version.
3. System extracts text and metadata where possible.
4. AI assesses document quality using the six quality dimensions.
5. Moorhouse user reviews AI findings, accepts/edits/rejects observations, and confirms final document quality score.

### 4.5 Generate Assurance Outputs

1. User opens the reporting workspace.
2. System compiles survey scores, expert scores, AI document findings, risks, gaps, and recommendations.
3. User edits generated narratives.
4. User exports outputs to Markdown, PDF, PPTX, or DOCX in later phases.

---

## 5. Functional Requirements

### 5.1 Assessment Methodology Management

#### Requirements

- The system shall support multiple methodologies.
- Each methodology shall define:
  - Name and description
  - Version
  - Owner
  - Applicable sectors
  - Categories
  - Questions
  - Scoring guidance
  - Expected evidence types
  - Weightings, where applicable
  - Output narrative templates
- Admins and methodology owners shall be able to create, clone, edit, archive, and version methodologies.
- Assessments shall retain the exact methodology version used at the time of assessment.

#### MVP Methodology Types

- Best practice: PRINCE2, MSP, MoP.
- HM Government standards: Green Book, Orange Book, Magenta Book, Blue Book.
- Regulator frameworks: initially configurable placeholders for Ofgem, Ofwat, Ofcom, NISTA, IPA.
- Client-specific framework: custom question bank and scoring guidance.

### 5.2 Assessment Workspace

#### Requirements

- The system shall provide an assessment dashboard showing:
  - Completion status by category
  - Client score progress
  - Moorhouse expert score progress
  - Uploaded evidence status
  - Outstanding actions
  - Draft/final report status
- Users shall be able to filter by category, respondent, methodology, document, and risk severity.

### 5.3 Maturity Survey

#### Requirements

- Each assessment shall include a structured maturity survey across the ten core categories.
- Each question shall allow:
  - Score from 1 to 4
  - Optional free-text rationale
  - Evidence reference
  - Confidence indicator: Low, Medium, High
  - Answer status: Draft, Submitted, Reviewed, Challenged, Final
- The system shall support separate answer sets for:
  - Client self-assessment
  - Moorhouse expert assessment
- The system shall calculate:
  - Average score by category
  - Overall score
  - Weighted score where methodology requires weightings
  - Gap between client score and Moorhouse expert score
  - Questions with the largest divergence

### 5.4 Evidence and Document Upload

#### Requirements

- Users shall upload documents to an assessment.
- Supported MVP file types:
  - PDF
  - DOCX
  - XLSX
  - CSV
  - PPTX
  - TXT/MD
- Users shall provide or confirm metadata:
  - Document title
  - Artefact type
  - Version
  - Owner
  - Date
  - Relevant categories
  - Confidentiality classification
- The system shall maintain document status:
  - Uploaded
  - Text extracted
  - AI review complete
  - Human reviewed
  - Superseded
  - Excluded
- The system shall preserve original files and extracted text separately.

### 5.5 AI-Assisted Document Review

#### Requirements

- AI shall review uploaded documents against six quality dimensions:
  - Completeness
  - Clarity
  - Alignment
  - Evidence
  - Consistency
  - Version control
- For each dimension, AI shall produce:
  - Score from 1 to 4
  - Concise rationale
  - Evidence snippets or page/section references where available
  - Confidence level
  - Suggested improvement actions
- The system shall produce:
  - Per-document quality score
  - Per-dimension score
  - Overall document quality score for the assessment
- Moorhouse users shall be able to accept, edit, or reject AI findings.
- The final report shall distinguish AI-assisted findings from human-confirmed findings.

#### AI Guardrails

- AI outputs must be treated as draft findings until reviewed.
- AI must cite document sections, pages, sheet names, or slide numbers where possible.
- AI must indicate uncertainty when evidence is weak, missing, contradictory, or not machine-readable.
- AI must not fabricate evidence references.
- AI must not infer sensitive client information beyond what is present in the assessment materials.

### 5.6 Risk Heat Map

#### Requirements

- Users shall create and maintain assurance risks.
- Risks may be generated from:
  - Survey gaps
  - Document quality findings
  - Human-entered risks
  - AI-assisted suggestions
- Each risk shall include:
  - Title
  - Description
  - Category
  - Cause
  - Consequence
  - Likelihood score
  - Impact score
  - Severity
  - Owner
  - Mitigation
  - Due date
  - Status
  - Evidence links
- The system shall render a heat map using Likelihood x Impact.
- Users shall be able to edit risk placement manually.

### 5.7 Prioritisation Matrix

#### Requirements

- The system shall support Impact x Effort prioritisation.
- Each recommendation/action shall include:
  - Title
  - Description
  - Linked category
  - Linked risk or gap
  - Impact score
  - Effort score
  - Priority quadrant
  - Owner
  - Time horizon
- Quadrants shall include:
  - Quick wins: high impact, low effort
  - Major initiatives: high impact, high effort
  - Fill-ins: low impact, low effort
  - Deprioritise/challenge: low impact, high effort

### 5.8 Roadmap Generation

#### Requirements

- The system shall generate a time-phased improvement roadmap using:
  - Survey gaps
  - Risks
  - Document quality issues
  - Prioritised actions
  - Dependency constraints
- Required time horizons:
  - 0-30 days
  - 30-90 days
  - 90-365 days
- Each roadmap action shall include:
  - Objective
  - Action
  - Owner
  - Dependencies
  - Target outcome
  - Success measure
  - Linked assurance category
  - Linked risk/gap
- Users shall be able to edit, reorder, merge, and delete roadmap items.

### 5.9 Health Report

#### Requirements

- The health report shall show:
  - Category scores
  - Strengths
  - Weaknesses
  - Emerging risks
  - Evidence quality
  - Client vs Moorhouse scoring divergence
  - Overall health rating
- The health rating should be calculated but editable by Moorhouse reviewers.
- The report should support narrative generation but require human review before finalisation.

### 5.10 Score Visualisation

#### Requirements

- The system shall display category performance using either:
  - Spider/radar chart
  - Vertical bar chart
- Visualisations shall show:
  - Client current score
  - Moorhouse expert score or target score
  - Category gap
- Visualisations shall be exportable as image assets in later phases.

### 5.11 Delivery Confidence View

#### Requirements

- The system shall assess delivery confidence across:
  - Time likelihood
  - Cost likelihood
  - Benefits likelihood
- Confidence shall be derived from:
  - Relevant category scores
  - Risk severity
  - Evidence/document quality
  - Human expert judgement
- The system shall show rationale and key drivers for each confidence rating.

### 5.12 Value for Money Summary

#### Requirements

- The system shall generate a value-for-money view covering:
  - Efficiency
  - Duplication
  - Over-engineering
  - Under-control
  - Optimisation opportunities
- Findings shall be linked to evidence, scoring gaps, risks, or document quality issues.
- Moorhouse users shall be able to edit generated narrative.

### 5.13 Export and Reporting

#### MVP

- Markdown report export.
- JSON assessment export.
- In-app print-friendly report view.

#### Later Phases

- PDF export.
- PPTX executive pack export.
- DOCX report export.
- Client-branded templates.

---

## 6. Data Model

This model is implementation-oriented and can be mapped to SQL tables or ORM models.

### 6.1 Organisation

```ts
type Organisation = {
  id: string;
  name: string;
  type: 'moorhouse' | 'client';
  sector?: string;
  createdAt: string;
  updatedAt: string;
};
```

### 6.2 User

```ts
type User = {
  id: string;
  organisationId: string;
  name: string;
  email: string;
  role: 'admin' | 'methodology_owner' | 'consultant' | 'client_contributor' | 'viewer';
  createdAt: string;
  updatedAt: string;
};
```

### 6.3 Methodology

```ts
type Methodology = {
  id: string;
  name: string;
  description: string;
  type: 'best_practice' | 'hm_government' | 'regulator' | 'client_specific';
  version: string;
  ownerUserId: string;
  status: 'draft' | 'active' | 'archived';
  scoringScaleId: string;
  createdAt: string;
  updatedAt: string;
};
```

### 6.4 Category

```ts
type Category = {
  id: string;
  methodologyId: string;
  name: string;
  description?: string;
  orderIndex: number;
  weight?: number;
};
```

### 6.5 Question

```ts
type Question = {
  id: string;
  methodologyId: string;
  categoryId: string;
  text: string;
  guidance?: string;
  evidenceExpected?: string[];
  orderIndex: number;
  weight?: number;
  active: boolean;
};
```

### 6.6 Assessment

```ts
type Assessment = {
  id: string;
  organisationId: string;
  clientName: string;
  projectName: string;
  sector?: string;
  methodologyId: string;
  methodologyVersion: string;
  ownerUserId: string;
  status: 'draft' | 'in_progress' | 'review' | 'final' | 'archived';
  confidentiality: 'internal' | 'confidential' | 'restricted';
  assessmentDate: string;
  createdAt: string;
  updatedAt: string;
};
```

### 6.7 SurveyResponse

```ts
type SurveyResponse = {
  id: string;
  assessmentId: string;
  questionId: string;
  respondentType: 'client' | 'moorhouse';
  respondentUserId: string;
  score: 1 | 2 | 3 | 4;
  rationale?: string;
  confidence: 'low' | 'medium' | 'high';
  status: 'draft' | 'submitted' | 'reviewed' | 'challenged' | 'final';
  evidenceDocumentIds: string[];
  createdAt: string;
  updatedAt: string;
};
```

### 6.8 Document

```ts
type EvidenceDocument = {
  id: string;
  assessmentId: string;
  title: string;
  artefactType: string;
  fileName: string;
  mimeType: string;
  storageUri: string;
  extractedTextUri?: string;
  version?: string;
  owner?: string;
  documentDate?: string;
  relevantCategoryIds: string[];
  status: 'uploaded' | 'text_extracted' | 'ai_review_complete' | 'human_reviewed' | 'superseded' | 'excluded';
  uploadedByUserId: string;
  createdAt: string;
  updatedAt: string;
};
```

### 6.9 DocumentQualityReview

```ts
type DocumentQualityReview = {
  id: string;
  documentId: string;
  assessmentId: string;
  source: 'ai' | 'human';
  completenessScore: 1 | 2 | 3 | 4;
  clarityScore: 1 | 2 | 3 | 4;
  alignmentScore: 1 | 2 | 3 | 4;
  evidenceScore: 1 | 2 | 3 | 4;
  consistencyScore: 1 | 2 | 3 | 4;
  versionControlScore: 1 | 2 | 3 | 4;
  overallScore: number;
  findings: DocumentFinding[];
  reviewerUserId?: string;
  confidence?: 'low' | 'medium' | 'high';
  createdAt: string;
  updatedAt: string;
};
```

### 6.10 Risk

```ts
type Risk = {
  id: string;
  assessmentId: string;
  categoryId?: string;
  title: string;
  description: string;
  cause?: string;
  consequence?: string;
  likelihood: 1 | 2 | 3 | 4 | 5;
  impact: 1 | 2 | 3 | 4 | 5;
  severity: number;
  owner?: string;
  mitigation?: string;
  dueDate?: string;
  status: 'open' | 'mitigating' | 'closed' | 'accepted';
  source: 'manual' | 'survey_gap' | 'document_review' | 'ai_suggested';
  evidenceDocumentIds: string[];
  createdAt: string;
  updatedAt: string;
};
```

### 6.11 Recommendation

```ts
type Recommendation = {
  id: string;
  assessmentId: string;
  categoryId?: string;
  linkedRiskIds: string[];
  linkedQuestionIds: string[];
  title: string;
  description: string;
  impact: 1 | 2 | 3 | 4 | 5;
  effort: 1 | 2 | 3 | 4 | 5;
  priorityQuadrant: 'quick_win' | 'major_initiative' | 'fill_in' | 'deprioritise';
  timeHorizon: '0_30_days' | '30_90_days' | '90_365_days';
  owner?: string;
  successMeasure?: string;
  status: 'draft' | 'accepted' | 'rejected' | 'complete';
  createdAt: string;
  updatedAt: string;
};
```

---

## 7. Scoring Logic

### 7.1 Maturity Scale

| Score | Label | Meaning |
|---:|---|---|
| 1 | Not present | No meaningful artefact, process, control, or evidence exists. |
| 2 | Inconsistent | Some evidence exists, but it is incomplete, informal, outdated, or inconsistently applied. |
| 3 | Consistent | Evidence exists and is applied consistently across the programme. |
| 4 | Regularly reviewed and updated | Evidence is complete, consistently used, actively reviewed, updated, and embedded in governance. |

### 7.2 Category Score

For a category with unweighted questions:

```text
category_score = average(question_scores)
```

For weighted questions:

```text
category_score = sum(question_score * question_weight) / sum(question_weight)
```

### 7.3 Client vs Moorhouse Gap

```text
gap = moorhouse_score - client_score
absolute_gap = abs(gap)
```

Gap interpretation:

| Absolute Gap | Interpretation |
|---:|---|
| 0.0-0.4 | Broadly aligned |
| 0.5-0.9 | Minor divergence |
| 1.0-1.4 | Material divergence |
| 1.5+ | Significant divergence requiring review |

### 7.4 Document Quality Score

Each quality dimension is scored 1-4. Overall document quality score:

```text
document_quality_score = average(completeness, clarity, alignment, evidence, consistency, version_control)
```

The system should support configurable weighting later.

### 7.5 Overall Health Rating

MVP suggested calculation:

```text
overall_health_score = weighted_average(category_scores)
```

Suggested labels:

| Score Range | Health Rating |
|---:|---|
| 1.00-1.74 | Critical |
| 1.75-2.49 | Weak |
| 2.50-3.24 | Moderate |
| 3.25-4.00 | Strong |

Moorhouse reviewers must be able to override the calculated label with rationale.

### 7.6 Delivery Confidence

Suggested MVP derivation:

- Time confidence: Planning, Risk & Dependencies, Resources, Change Control, Delivery Approach.
- Cost confidence: Finance, Business Cases, Risk & Dependencies, Governance.
- Benefits confidence: Benefits, Business Cases, Governance, Quality, Delivery Approach.

Confidence output:

| Confidence | Criteria |
|---|---|
| Low | Weak scores, severe risks, or poor evidence quality materially undermine confidence. |
| Medium | Mixed evidence with some material gaps or unmanaged dependencies. |
| High | Strong scores, credible evidence, manageable risks, and clear ownership. |

---

## 8. AI Features

### 8.1 AI Use Cases

1. Extract document summaries.
2. Identify document type and relevant assurance categories.
3. Score document quality dimensions.
4. Suggest risks from evidence gaps or inconsistencies.
5. Draft executive summary text.
6. Draft strengths, weaknesses, and emerging risks.
7. Suggest roadmap actions.
8. Draft value-for-money observations.

### 8.2 Retrieval and Evidence Handling

- Extracted text should be chunked and indexed per assessment.
- AI prompts must retrieve only documents linked to the current assessment.
- AI-generated findings must include citations or references to source artefacts where available.
- AI must be prevented from using data from another client assessment.

### 8.3 AI Review Lifecycle

AI findings should have statuses:

- Suggested
- Accepted
- Edited
- Rejected
- Superseded

Only accepted or edited findings should appear in final reports unless explicitly marked as AI-suggested draft content.

---

## 9. Permissions and Access Control

### 9.1 Roles

| Role | Capabilities |
|---|---|
| Admin | Manage users, organisations, templates, methodologies, settings, and audit logs. |
| Methodology Owner | Create and maintain methodology templates and question banks. |
| Consultant | Create assessments, score, upload documents, review AI findings, generate reports. |
| Client Contributor | Complete assigned self-assessment questions and upload evidence. |
| Viewer | Read-only access to authorised assessments and reports. |

### 9.2 Access Rules

- Users can access only assessments within their authorised organisation/client workspace.
- Client contributors cannot see internal Moorhouse notes unless explicitly shared.
- AI prompts must enforce assessment-level data boundaries.
- All final report changes must be auditable.

---

## 10. Audit, Compliance, and Security Requirements

### 10.1 Audit Events

Log these events at minimum:

- User login/logout where available.
- Assessment created/updated/finalised.
- Methodology created/updated/versioned/archived.
- Survey response created/updated/submitted/reviewed.
- Document uploaded/downloaded/deleted/superseded.
- AI review requested/completed.
- AI finding accepted/edited/rejected.
- Report generated/exported.
- Permission changes.

### 10.2 Security Requirements

- Encrypt files at rest.
- Encrypt traffic in transit.
- Use role-based access control.
- Isolate client assessment data.
- Store AI prompts and outputs only where retention policies permit.
- Provide configurable data retention and deletion policies.
- Avoid sending restricted client data to AI providers unless approved by configuration.

### 10.3 Privacy and Confidentiality

- The system shall label each assessment and document with confidentiality classification.
- The system shall prevent unauthorised sharing across client workspaces.
- Exported reports shall include confidentiality markings.

---

## 11. Suggested Technical Architecture

The exact stack can be chosen by the implementation team. The following architecture is recommended for a Codex-driven build.

### 11.1 Frontend

- Next.js or React application.
- TypeScript.
- Component library: shadcn/ui or equivalent.
- Charts: Recharts, ECharts, or equivalent.
- Forms: React Hook Form plus Zod validation.

### 11.2 Backend

- Next.js API routes, Node.js service, or Python FastAPI service.
- TypeScript or Python domain services.
- REST API for core operations; later GraphQL optional.
- Background jobs for document extraction and AI review.

### 11.3 Data Storage

- PostgreSQL for application data.
- Object storage for original documents and extracted text.
- Vector index for document retrieval within an assessment.
- Redis or queue service for background jobs if needed.

### 11.4 AI Layer

- AI provider abstraction layer.
- Prompt templates under version control.
- Retrieval augmented generation scoped by assessment.
- Structured JSON outputs validated against schemas.
- Human review workflow before final report publication.

### 11.5 Exports

MVP:

- Markdown report generation.
- JSON export.

Later:

- PDF generation service.
- PPTX generation service.
- DOCX generation service.

---

## 12. API Surface

### 12.1 Assessments

```http
POST /api/assessments
GET /api/assessments
GET /api/assessments/{assessmentId}
PATCH /api/assessments/{assessmentId}
POST /api/assessments/{assessmentId}/finalise
```

### 12.2 Methodologies

```http
GET /api/methodologies
POST /api/methodologies
GET /api/methodologies/{methodologyId}
PATCH /api/methodologies/{methodologyId}
POST /api/methodologies/{methodologyId}/versions
POST /api/methodologies/{methodologyId}/archive
```

### 12.3 Survey Responses

```http
GET /api/assessments/{assessmentId}/responses
PUT /api/assessments/{assessmentId}/responses/{questionId}
POST /api/assessments/{assessmentId}/responses/submit
POST /api/assessments/{assessmentId}/responses/review
```

### 12.4 Documents

```http
POST /api/assessments/{assessmentId}/documents
GET /api/assessments/{assessmentId}/documents
GET /api/documents/{documentId}
PATCH /api/documents/{documentId}
DELETE /api/documents/{documentId}
POST /api/documents/{documentId}/extract
POST /api/documents/{documentId}/ai-review
```

### 12.5 Risks and Recommendations

```http
GET /api/assessments/{assessmentId}/risks
POST /api/assessments/{assessmentId}/risks
PATCH /api/risks/{riskId}
DELETE /api/risks/{riskId}

GET /api/assessments/{assessmentId}/recommendations
POST /api/assessments/{assessmentId}/recommendations
PATCH /api/recommendations/{recommendationId}
DELETE /api/recommendations/{recommendationId}
```

### 12.6 Reports

```http
GET /api/assessments/{assessmentId}/report
POST /api/assessments/{assessmentId}/report/generate
PATCH /api/assessments/{assessmentId}/report
GET /api/assessments/{assessmentId}/export/markdown
GET /api/assessments/{assessmentId}/export/json
```

---

## 13. UI Requirements

### 13.1 Main Navigation

- Assessments
- Methodologies
- Documents
- Reports
- Admin

### 13.2 Assessment Screens

1. Assessment dashboard.
2. Survey workspace.
3. Document library.
4. AI findings review.
5. Risk heat map.
6. Prioritisation matrix.
7. Roadmap editor.
8. Report preview/export.

### 13.3 Visual Components

- Category score cards.
- Radar/spider chart.
- Bar chart comparison.
- Risk heat map grid.
- Impact x Effort matrix.
- Roadmap timeline grouped by 0-30, 30-90, 90-365 days.
- Document quality table.
- Delivery confidence cards.

---

## 14. MVP Scope

### 14.1 MVP Must Have

- User roles and basic workspace access.
- Create/edit assessments.
- Select methodology from seeded templates.
- Ten-category maturity survey.
- Client and Moorhouse scoring modes.
- Category and overall score calculations.
- Document upload and metadata capture.
- Text extraction for supported formats where feasible.
- AI-assisted document quality review.
- Human review of AI findings.
- Risk register and heat map.
- Impact x Effort prioritisation.
- Roadmap generation and editing.
- Health report and executive summary generation.
- Radar/bar chart score comparison.
- Markdown and JSON export.

### 14.2 MVP Should Have

- Methodology template editor.
- Evidence linking from survey answers to uploaded documents.
- Confidence indicators on survey answers and AI reviews.
- Audit log viewer for admins.
- Report narrative editing.

### 14.3 MVP Could Have

- PPTX export.
- PDF export.
- DOCX export.
- Collaborative comments.
- Client-branded report templates.

---

## 15. Acceptance Criteria

### 15.1 Assessment Creation

- Given a consultant creates an assessment, when they select a methodology, then the system loads the correct categories, questions, scoring guidance, and expected evidence.
- Given an assessment is created with a methodology version, when the methodology is later updated, then the assessment retains its original methodology version.

### 15.2 Survey Scoring

- Given a user answers all questions in a category, when the category is viewed, then the category average is calculated correctly.
- Given both client and Moorhouse scores exist, when the dashboard is viewed, then the score gap is shown by question and category.

### 15.3 Document Review

- Given a supported document is uploaded, when extraction runs, then the system stores the original file and extracted text.
- Given AI document review completes, when a consultant views the document, then each quality dimension has a score, rationale, confidence level, and source reference where available.
- Given a consultant rejects an AI finding, then it must not appear in the final report.

### 15.4 Reporting

- Given an assessment has survey scores and reviewed findings, when the report is generated, then the report includes executive summary, health report, risk heat map, prioritisation matrix, roadmap, delivery confidence, document quality, and value-for-money sections.
- Given the report is exported as Markdown, then all final human-reviewed content appears in the export.

### 15.5 Security

- Given a client contributor logs in, then they can only access assessments assigned to them.
- Given an AI review is run, then retrieval must be limited to documents within the current assessment.

---

## 16. Seed Data

### 16.1 Categories

Seed every methodology with the ten MPAT core categories:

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

### 16.2 Example Questions

Each category should start with 3-5 seed questions. Examples:

#### Governance

- Is there a clear governance structure with defined roles, responsibilities, and decision rights?
- Are governance meetings operating at the right cadence with clear inputs, outputs, and escalation routes?
- Are key decisions recorded, tracked, and communicated?

#### Business Cases

- Is there a current business case with clear strategic alignment and investment rationale?
- Are costs, benefits, risks, and assumptions documented and actively reviewed?
- Is there evidence of approval and ongoing business case ownership?

#### Planning

- Is there an integrated plan covering milestones, dependencies, critical path, and delivery controls?
- Is the plan baselined and actively maintained?
- Are slippages identified and escalated promptly?

#### Risk & Dependencies

- Is there a current RAID log with clear ownership and mitigations?
- Are dependencies actively tracked across teams, suppliers, and governance forums?
- Are material risks escalated and managed according to tolerance?

#### Benefits

- Are benefits defined, baselined, owned, and measurable?
- Is there a benefits realisation plan?
- Are forecast and realised benefits actively tracked?

#### Finance

- Is there a clear budget baseline and forecast?
- Are actuals, forecasts, and variances tracked and explained?
- Are financial controls proportionate to programme complexity?

#### Resources

- Is there a resource plan aligned to delivery milestones?
- Are critical skills and capacity constraints understood?
- Are supplier and internal resource dependencies managed?

#### Quality

- Are quality criteria and acceptance standards defined?
- Are quality reviews embedded in delivery governance?
- Are issues from quality reviews tracked to closure?

#### Change Control

- Is there a documented change control process?
- Are changes assessed for impact on scope, time, cost, risk, and benefits?
- Are approved changes reflected in baselines and reporting?

#### Delivery Approach

- Is the delivery approach clearly defined and appropriate for the programme context?
- Are delivery methods, controls, and ceremonies consistently applied?
- Is delivery performance reviewed and adapted over time?

---

## 17. Implementation Notes for Codex

- Build domain models and scoring logic before UI polish.
- Keep scoring functions pure and heavily unit-tested.
- Keep AI prompts, schemas, and validators in a dedicated module.
- Do not allow unvalidated AI JSON into the database.
- Separate draft AI outputs from human-confirmed outputs.
- Use feature flags for AI review and export formats.
- Prefer small, composable components for survey, scoring, charts, and reports.
- Ensure uploaded file handling is abstracted behind a storage service.
- Ensure assessment ID is always part of AI retrieval filters.

---

## 18. Open Questions

1. Which stack should be used for the first build: Next.js full stack, Python FastAPI plus React, or another architecture?
2. Which AI provider and data handling policy are approved for client documents?
3. What authentication mechanism should be used: Microsoft Entra ID, Google Workspace, email magic link, or username/password?
4. Which export format is most important after Markdown: PDF, PPTX, or DOCX?
5. Should clients directly access MPAT, or should Moorhouse consultants complete client responses on their behalf in MVP?
6. Are methodology templates centrally governed by Moorhouse, sector-specific owners, or engagement teams?
7. What confidentiality classifications are required by Moorhouse policy?
8. Should scoring weights differ by methodology or sector?

---

## 19. Definition of Done

A feature is done when:

- It satisfies the relevant acceptance criteria.
- It has unit tests for scoring, validation, and permissions logic.
- It has integration tests for critical API paths.
- It handles loading, empty, error, and permission-denied states.
- It is documented in the README or relevant module docs.
- It does not expose data across assessment boundaries.
- It preserves auditability for material user and AI actions.
