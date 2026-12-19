# Academia OS Domain Model

## Core aggregates
- Institution: Institution, Campus, AcademicUnit, Department, ResearchCenter, Program.
- People: Person, Learner, FacultyMember, Researcher, StaffMember, ExternalCollaborator, Role, Affiliation.
- Research: ResearchProject, ResearchQuestion, Hypothesis, Protocol, Experiment, Dataset, AnalysisRun, ResearchArtifact, Manuscript, Publication.
- Learning: AcademicProgram, Course, Module, LearningOutcome, Competency, CurriculumMap, Assessment, Rubric, Submission, MasteryEvidence.
- Governance: Policy, EthicsApplication, ConsentRecord, Approval, RiskAssessment, Incident, AuditEvent.
- Innovation: InventionDisclosure, IPAsset, Partnership, License, Startup, TechnologyTransfer, ImpactCase.
- Shared platform: Agent, Tool, Model, Workflow, Run, ContextPackage, MemoryRecord, KnowledgeEntity, Evaluation, Trace, UsageRecord.

## Relationship rules
- Every project and course belongs to an institution and academic unit.
- Every restricted dataset has an owner/steward, classification and access policy.
- Research activity references approved protocol and ethics state where applicable.
- Learning activities map to outcomes and assessment criteria.
- Agent runs are attributable to a principal, tenant, purpose, agent version and policy decision.
- Evidence and outputs retain provenance and version history.

## Event examples
ResearchProjectCreated; ProtocolSubmitted; EthicsDecisionRecorded; DatasetRegistered; AnalysisRunCompleted; ManuscriptSubmitted; PublicationDeposited; CoursePublished; AssessmentReleased; LearningOutcomeReviewed; InventionDisclosed; ImpactEvidenceRecorded.
