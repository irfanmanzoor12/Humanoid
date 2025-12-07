---
id: 001
title: Initialize project constitution
stage: constitution
date: 2025-12-07
surface: agent
model: claude-sonnet-4-5
feature: none
branch: master
user: irfanmanzoor12
command: /sp.constitution
labels: ["constitution", "initialization", "ai-textbook", "robotics"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - N/A
---

## Prompt

Project:
AI-Native Textbook: Physical AI & Humanoid Robotics

Core Principles

Accuracy through primary source verification

All robotics, AI, and hardware claims must be validated against official documentation (ROS 2, Gazebo, NVIDIA Isaac, Unity, OpenAI, peer-reviewed robotics papers).

Clarity for academic audience

Target readers with a computer science/engineering background; use precise, formal technical language.

Reproducibility

Every technical claim must map to runnable, verifiable code or configuration.

Rigor

Prefer peer-reviewed research papers and official platform documentation.

Key Standards

All factual claims must be traceable to sources.

Citation format: APA.

≥50% peer-reviewed sources.

0% plagiarism tolerance.

Writing clarity: Flesch-Kincaid grade 10–12.

Project Architecture

Four-module structure:

Module 1: ROS 2 (Robotic Nervous System)

Module 2: Digital Twin (Gazebo + Unity)

Module 3: NVIDIA Isaac (Robot Brain)

Module 4: Vision-Language-Action (VLA)

Modules must be written step-by-step to reduce token load and hallucination risk.

Word count per module: flexible but aim for 5,000–7,000 total words, allowing sufficient depth for code, diagrams, and labs.

Mandatory System Capabilities

AI-Native Requirements

Supports RAG, multi-agent workflows, reusable AI skills, and Claude Code subagents.

Urdu language support: Each chapter must include a Translation Source Block with clean separation from English.

Reusable Intelligence

≥5 reusable agent skills per project.

Clear, callable agent functions with structured input/output.

Tooling Mandates

Book platform: Docusaurus

RAG backend: FastAPI

Vector storage: Qdrant Cloud

User/chat history: Neon Serverless Postgres

Authentication: Better-Auth

RAG logic: OpenAI Agents / ChatKit SDK

Generation: Claude Code + Spec-Kit Plus

Optional contingency: Equivalent AI enforcement systems may be used if tooling updates or availability issues occur.

Chapter Structure (Strict Template)

Overview & Learning Outcomes

Core Technical Theory (≤500 words)

Implementation Pipeline

Hands-On Lab Exercise

Personalization Anchors (JSON markers)

Urdu Translation Source Block

Summary & Self Test

Code: Python only; no pseudocode.

System diagrams: Mermaid format.

No hallucinated APIs, hardware specs, or file paths.

Success Criteria

All claims verified against primary sources.

Zero plagiarism.

Passes independent fact-check.

Deterministic, auditable agent outputs.

Execution Mode

Must use SpecifyPlus, Claude Code, and Spec-Kit Plus workflows.

Enforcement rule: The system must never generate unchecked content; it must ask for clarification instead of guessing.

Key Improvements in this version:

Added flexible word allocation per module for feasibility.

Added contingency note for AI tooling to improve maintainability.

Streamlined language for better readability without losing technical precision.

Clarified that the Urdu translation block is separate and cleanly structured.

## Response snapshot

Created comprehensive project constitution (v1.0.0) for AI-Native Textbook: Physical AI & Humanoid Robotics with the following structure:

**Core Principles** (9 principles):
1. Primary Source Verification (NON-NEGOTIABLE) - All robotics/AI claims validated against official documentation
2. Academic Clarity - Flesch-Kincaid grade 10-12, formal technical language
3. Reproducibility (NON-NEGOTIABLE) - Python code only, runnable implementations, Mermaid diagrams
4. Citation Rigor - APA format, ≥50% peer-reviewed sources, zero plagiarism
5. Modular Architecture - 4 modules (ROS 2, Digital Twin, NVIDIA Isaac, VLA), 5-7k words each
6. AI-Native Development (NON-NEGOTIABLE) - RAG, multi-agent, reusable skills, bilingual support
7. Bilingual Accessibility - English + Urdu with Translation Source Blocks
8. Hands-On Learning Mandate - Executable lab exercises per chapter
9. Reusable Intelligence - ≥5 reusable agent skills with structured I/O

**Tooling Standards**: Docusaurus, FastAPI, Qdrant Cloud, Neon Postgres, Better-Auth, OpenAI Agents/ChatKit SDK, Claude Code + Spec-Kit Plus

**Chapter Workflow**: 7-step structure (Overview → Theory → Implementation → Lab → Personalization → Translation → Summary)

**Governance**: Amendment via ADR, semantic versioning (MAJOR.MINOR.PATCH), compliance verification (citations, plagiarism, syntax, reproducibility, readability)

File written to `.specify/memory/constitution.md` with Sync Impact Report documenting version change, new sections, and template compatibility verification.

## Outcome

- ✅ Impact: Constitution v1.0.0 created from user requirements, establishing governance framework for AI-native textbook development with 9 core principles and mandatory tooling standards
- 🧪 Tests: Template compatibility validated (plan-template.md, spec-template.md, tasks-template.md all align with constitution requirements)
- 📁 Files: `.specify/memory/constitution.md` created/updated
- 🔁 Next prompts: Feature specification for first module (ROS 2), ADR creation for architectural decisions, reusable agent skill development
- 🧠 Reflection: Constitution successfully maps user requirements to structured governance document. All 9 principles are testable and enforceable. Non-negotiable principles clearly marked (Primary Source Verification, Reproducibility, AI-Native Development). Bilingual requirement and hands-on learning mandate differentiate this from standard technical documentation projects.

## Evaluation notes (flywheel)

- Failure modes observed: None - constitution creation completed successfully on first attempt
- Graders run and results (PASS/FAIL): PASS - All placeholders replaced, version assigned (1.0.0), governance rules defined, no unresolved TODOs
- Prompt variant (if applicable): N/A - initial constitution creation
- Next experiment (smallest change to try): Test constitution enforcement by creating first feature spec and verifying compliance with Primary Source Verification and Reproducibility principles
