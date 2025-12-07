<!--
Sync Impact Report:
- Version change: [initial] → 1.0.0
- New constitution created from user requirements
- Modified principles: N/A (initial version)
- Added sections:
  * Core Principles (9 principles mapped from user requirements)
  * Tooling and Infrastructure Standards
  * Chapter Development Workflow
  * Governance
- Removed sections: N/A (initial version)
- Templates requiring updates:
  ✅ plan-template.md - reviewed, aligns with verification and tooling requirements
  ✅ spec-template.md - reviewed, aligns with user scenario and requirements approach
  ✅ tasks-template.md - reviewed, aligns with incremental development approach
- Follow-up TODOs: None
-->

# AI-Native Textbook: Physical AI & Humanoid Robotics Constitution

## Core Principles

### I. Primary Source Verification (NON-NEGOTIABLE)

All robotics, AI, and hardware claims MUST be validated against official documentation before inclusion. Accepted authoritative sources include:

- Official platform documentation (ROS 2, Gazebo, NVIDIA Isaac, Unity)
- Peer-reviewed robotics research papers
- Official API documentation (OpenAI, etc.)
- Vendor-provided hardware specifications

**Rationale**: Hallucinated technical content in educational material causes direct harm to learners and undermines credibility. Primary source verification is the only acceptable defense against AI-generated misinformation.

**Enforcement**: Every technical claim must include traceable citation. Agent outputs claiming "based on documentation" without specific source reference MUST be rejected and regenerated with explicit verification.

### II. Academic Clarity

Target audience has computer science/engineering background at undergraduate or graduate level. All content MUST use precise, formal technical language appropriate for this audience.

**Writing standards**:
- Flesch-Kincaid readability: grade 10-12
- Technical terminology defined on first use
- No colloquialisms or informal language
- Mathematical notation follows standard conventions (IEEE, ACM)

**Rationale**: Academic rigor requires precision. Ambiguous language leads to misunderstanding of critical robotics and AI concepts.

### III. Reproducibility (NON-NEGOTIABLE)

Every technical claim MUST map to runnable, verifiable code or configuration. No theoretical-only content permitted without accompanying implementation.

**Requirements**:
- Python code only (no pseudocode)
- All code snippets must be syntactically valid
- System diagrams use Mermaid format (machine-readable, version-controllable)
- Configuration examples must be complete and executable
- No hallucinated APIs, file paths, or library methods

**Rationale**: Textbook users must be able to reproduce results. Non-reproducible content breaks trust and prevents hands-on learning.

**Test**: Before publication, all code must pass automated syntax validation and reference checks.

### IV. Citation Rigor

All factual claims must be traceable to authoritative sources.

**Standards**:
- Citation format: APA style
- Minimum 50% peer-reviewed sources per chapter
- Zero tolerance for plagiarism (automated detection required)
- Web sources must include access date and archived URL where possible

**Rationale**: Academic integrity demands proper attribution. Citation quality directly reflects content trustworthiness.

### V. Modular Architecture

Project organized into four independent modules to manage complexity and reduce token load:

1. **Module 1**: ROS 2 (Robotic Nervous System)
2. **Module 2**: Digital Twin (Gazebo + Unity)
3. **Module 3**: NVIDIA Isaac (Robot Brain)
4. **Module 4**: Vision-Language-Action (VLA)

**Requirements**:
- Each module 5,000-7,000 words (flexible allocation based on complexity)
- Modules written sequentially to maintain context coherence
- Cross-module dependencies explicitly documented
- Each module independently testable

**Rationale**: Sequential module development reduces hallucination risk and improves content coherence by maintaining focused context per generation session.

### VI. AI-Native Development (NON-NEGOTIABLE)

The textbook itself must be built using AI-native workflows and serve as demonstration of best practices.

**Capabilities required**:
- RAG (Retrieval-Augmented Generation) for content accuracy
- Multi-agent workflows for specialized tasks
- Reusable AI skills (minimum 5 per project)
- Claude Code subagent integration
- Bilingual support (English + Urdu with clean separation)

**Rationale**: An AI textbook created without AI-native methods lacks credibility. The development process must exemplify the techniques being taught.

### VII. Bilingual Accessibility

Each chapter MUST include complete Urdu translation in dedicated section.

**Requirements**:
- Translation Source Block clearly separated from English content
- Technical terminology transliterated where no Urdu equivalent exists
- Urdu text must maintain technical precision (reviewed by bilingual subject matter expert when possible)
- JSON markers for programmatic language switching

**Rationale**: Expanding access to physical AI education to Urdu-speaking students (200+ million speakers) advances educational equity.

### VIII. Hands-On Learning Mandate

Every chapter MUST include executable lab exercise.

**Lab requirements**:
- Clear learning outcomes stated upfront
- Step-by-step implementation instructions
- Expected output specified
- Common errors and troubleshooting guidance
- Validation criteria (how student knows they succeeded)

**Rationale**: Physical AI and robotics cannot be learned passively. Hands-on exercises convert theoretical knowledge into practical skills.

### IX. Reusable Intelligence

Development artifacts must create reusable AI capabilities.

**Requirements**:
- Minimum 5 reusable agent skills per project
- Clear, callable agent functions with structured I/O contracts
- Skills documented with usage examples
- Skills tested independently before integration

**Rationale**: AI-native development requires building reusable intelligence assets. Each project should compound existing capabilities rather than starting from scratch.

## Tooling and Infrastructure Standards

**Enforcement**: These tools are mandatory unless equivalent alternatives approved through ADR process.

### Content Platform
- **Book platform**: Docusaurus
- **Rationale**: Open source, React-based, optimized for technical documentation with built-in versioning

### AI Infrastructure
- **RAG backend**: FastAPI
- **Vector storage**: Qdrant Cloud
- **User/chat history**: Neon Serverless Postgres
- **Authentication**: Better-Auth
- **RAG logic**: OpenAI Agents / ChatKit SDK
- **Generation**: Claude Code + Spec-Kit Plus

**Contingency**: Equivalent AI enforcement systems may substitute if tooling updates create breaking changes. Substitution requires documented ADR with migration plan.

### Development Process
- **Workflow system**: SpecifyPlus + Claude Code + Spec-Kit Plus
- **Quality gate**: AI MUST ask for clarification instead of generating unchecked content when requirements are ambiguous

## Chapter Development Workflow

Each chapter MUST follow this structure:

1. **Overview & Learning Outcomes** - Clear, measurable objectives
2. **Core Technical Theory** - Maximum 500 words (concise, focused)
3. **Implementation Pipeline** - Architecture and integration approach
4. **Hands-On Lab Exercise** - Executable, testable, reproducible
5. **Personalization Anchors** - JSON markers for customization
6. **Urdu Translation Source Block** - Complete translation, cleanly separated
7. **Summary & Self Test** - Knowledge validation

**System diagrams**: Mermaid format only (no image files)
**Code**: Python only (no pseudocode)
**APIs**: No hallucinated endpoints, libraries, or parameters permitted

## Governance

### Amendment Process

1. Proposed changes documented as ADR (Architecture Decision Record)
2. Impact analysis on existing content and workflows
3. Migration plan for affected chapters/modules
4. Version increment per semantic versioning
5. Stakeholder review (technical + educational perspective)

### Compliance Verification

All content MUST pass:
- Primary source verification (citation check)
- Plagiarism detection (automated scan)
- Code syntax validation (automated)
- Reproducibility test (manual execution of labs)
- Readability analysis (Flesch-Kincaid grade 10-12)

### Version Semantics

**MAJOR.MINOR.PATCH** format:
- **MAJOR**: Backward incompatible changes to core principles or architecture
- **MINOR**: New principle added, existing principle expanded, new tooling requirements
- **PATCH**: Clarifications, wording improvements, typo fixes

### Enforcement

- All PRs/reviews must verify compliance with these principles
- Complexity violations (e.g., adding non-approved tools) require ADR justification
- Constitution supersedes all other development guidance
- Non-negotiable principles (marked NON-NEGOTIABLE) cannot be waived

**Version**: 1.0.0 | **Ratified**: 2025-12-07 | **Last Amended**: 2025-12-07
