# ABAP Guardian — Enterprise Code Review & Clean ABAP Skill

<div align="center">
  <p><strong>Enterprise-grade ABAP code review methodology, ATC quality gates, Clean ABAP compliance, strict behavioral guardrails, and automated 11-suite evaluation harness.</strong></p>

  <p>
    <a href="https://github.com/kallolchakraborty/ABAP-guardian/actions"><img src="https://img.shields.io/github/actions/workflow/status/kallolchakraborty/ABAP-guardian/quality-checks.yml?branch=main" alt="Quality Checks"></a>
    <a href="https://github.com/kallolchakraborty/ABAP-guardian/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
    <a href="https://github.com/kallolchakraborty/ABAP-guardian"><img src="https://img.shields.io/badge/platform-sap--abap-blue" alt="Platform"></a>
  </p>
</div>

## Overview

**ABAP Guardian** provides an enterprise-ready, automated, and deterministic methodology for reviewing SAP ABAP source code and powering agentic coding workflows. Designed for high-stakes production environments, this skill enforces SAP's Clean ABAP style guides, modern syntax paradigms (ABAP 7.4+, RAP, CDS), performance benchmarks, and strict security standards.

It equips AI agents with a rigid **4-Step Quality Gate Workflow**, explicit **Behavioral & Quality Guardrails**, and a native **11-Suite Evaluation Harness** modeled after ISO/IEC 25010 software quality benchmarks.

---

## 🚀 Key Features & Capabilities

- 🛡️ **Security & Compliance**: Mandates explicit `AUTHORITY-CHECK` calls, CDS Data Control Language (DCL) access rules, and SQL injection prevention via `CL_ABAP_DYN_PRG`.
- ⚡ **High-Performance OpenSQL**: Detects critical anti-patterns such as `SELECT` inside a `LOOP`, un-checked `FOR ALL ENTRIES`, and missing table buffering/indexes.
- 🧹 **Clean ABAP & Architecture**: Enforces Object-Oriented ABAP (`CL_`, `IF_`), Dependency Injection via interface constructor parameters, small single-purpose methods, class-based exceptions (`CX_`), and elimination of legacy procedural constructs (`FORM`, `FUNCTION`).
- 🛑 **Strict Behavioral Guardrails**: Implements hard agent rules preventing step-skipping, hallucinated SAP APIs, un-scoped non-ABAP reviews, and incomplete output (mandatory Before/After refactoring blocks for `[CRITICAL]` issues).
- 🏗️ **Modern SAP Frameworks**: Built-in support for Core Data Services (CDS Views/Entities) and RESTful Application Programming (RAP) Behavior Implementations.
- 🧪 **Testing & Testability**: Mandates ABAP Unit (`FOR TESTING`) coverage, interface mocking via `cl_abap_testdouble`, Test Seams (`TEST-SEAM`), and OpenSQL test environments (`cl_osql_test_environment`).
- 🔄 **Version Control & CI/CD**: Reviews `.abapgit.xml` serialization hygiene, transport-vs-git alignment, trunk-based branching, and abaplint/ATC pipeline gates.
- 📊 **Automated 11-Suite Evaluation**: Includes an embedded Python testing suite (`scripts/run_evals.py`) to validate trigger recall, behavioral guardrails, anti-vagueness, reference integrity, domain coverage, and context budget efficiency.

---

## 🔄 The 4-Step Review Methodology

When triggered, the AI agent executes a non-negotiable 4-step sequence:

```mermaid
graph TD
    A[Step 1: Context & Triage] -->|Check Red Flags| B[Step 2: Architecture & Clean ABAP]
    B -->|Verify OO & RAP/CDS| C[Step 3: Performance & Security]
    C -->|Check OpenSQL & Authority| D[Step 4: Actionable Reporting]
    D -->|Generate Structured Markdown Table & Refactoring Blocks| E[PR Comment / Output]
```

### 1. Step 1 — Context & Quality Gate Triage (MANDATORY)
Identify the program/class type (RAP BDEF, CDS View, Report, OO Class) and check immediately for critical **Red Flags** (e.g., `SELECT` inside a `LOOP`, unvalidated dynamic SQL, missing `AUTHORITY-CHECK`). Handles partial/incomplete snippets gracefully.

### 2. Step 2 — Architecture & Clean ABAP Analysis
Verify separation of concerns, OO encapsulation, Dependency Injection via `IF_` interfaces, method length (<50 lines), English naming conventions, and class-based exception handling (`CX_`).

### 3. Step 3 — Performance & Security Deep-Dive
Audit database queries (`FOR ALL ENTRIES` non-initial checks, field list truncation), buffer usage, memory cleanup, `AUTHORITY-CHECK` statements, `CL_ABAP_DYN_PRG` input sanitization, and ABAP Unit test doubles (`cl_abap_testdouble`).

### 4. Step 4 — Actionable Reporting
Formats feedback using a standardized Markdown findings table grouped by severity:

| Line # | Severity | Category | Description | Recommendation |
| :---: | :---: | :---: | :--- | :--- |
| e.g. 12 | `[CRITICAL]` | Security | Missing `AUTHORITY-CHECK` | Add authorization check before query |

Followed by mandatory **Before & After Refactoring Code Blocks** for any identified issues:
- **`[CRITICAL]`**: Security vulnerabilities (SQL injection), missing authority checks, or severe performance bottlenecks (`SELECT` in `LOOP`).
- **`[WARNING]`**: Architectural flaws (procedural `FORM`s, hardcoded dependencies), missing unit tests, or deprecated syntax.
- **`[OPTIMIZATION]`**: Clean ABAP formatting, naming conventions, and modern syntax improvements (`DATA(...)`, `VALUE #(...)`).

---

## 🧪 Evaluation Harness (v3.0 Strict Enterprise Suite)

The skill includes an upgraded, high-rigor test harness in `skills/abap-code-review/scripts/run_evals.py` featuring **29 automated assertions** across 11 evaluation suites.

| Suite | Focus Area | Description | Assertions |
| :--- | :--- | :--- | :---: |
| **Suite 1** | Frontmatter & Metadata | Validates YAML syntax, author attribution (`Kallol Chakraborty`), Anthropic tags, and strict domain scope. | 5 |
| **Suite 2** | Prompt Trigger Recall | Stress-tests 10 positive ABAP intent prompts vs. 8 negative non-SAP intent exclusions. | 2 |
| **Suite 3** | Structural Integrity | Verifies 4-step process, completion gates, severity levels, and mandatory findings table columns. | 4 |
| **Suite 4** | Content Coverage Matrix | Validates presence of all 15 enterprise ABAP concepts (`AUTHORITY-CHECK`, `FOR ALL ENTRIES`, `CL_ABAP_DYN_PRG`, `cl_abap_testdouble`, `SQL Injection`, `Dependency Injection`, `ABAP Cloud`, `CDS View Entity`, `GROUP BY`, `DCL`, etc.). | 1 |
| **Suite 5** | Anti-Vagueness Audit | Ensures zero weak/hedging words (`maybe`, `try to`, `could`) and checks for mandatory imperatives. | 2 |
| **Suite 6** | Reference Integrity | Checks that all internal reference markdown links exist and contain rich documentation (>200 chars). | 2 |
| **Suite 7** | Code Snippet Contrast AST | Validates at least 5 balanced `[BAD]` vs `[GOOD]` contrast refactoring pairs with authentic ABAP syntax tokens. | 3 |
| **Suite 8** | Redundancy Detection | Guarantees zero duplicate instruction lines in `SKILL.md`. | 1 |
| **Suite 9** | Cognitive Load Scannability | Verifies no prose paragraphs exceed 100 words and checks for structured list formatting (≥15 bullet items). | 2 |
| **Suite 10**| Token Budget & Latency | Confirms `SKILL.md` is under 2,500 tokens, total payload is under 5,000 tokens, and test latency is <50ms. | 2 |
| **Suite 11**| Behavioral Guardrails | Validates presence of explicit `## Behavioral Guardrails`, ≥3 `NEVER` directives, strong `MUST NOT` prohibitions, output completeness gates, and non-ABAP scope rejection. | 5 |

### Running the Evals

To execute the test suite from your terminal:

```bash
# Validate structural metadata, links, and static guardrails
python3 skills/abap-code-review/scripts/validate_skill.py

# Run all 29 rigorous evaluation assertions
python3 skills/abap-code-review/scripts/run_evals.py
```

**Expected Output (v3.0 Suite):**

| Status | Suite | Assertion Description | Detail / Score |
| :---: | :--- | :--- | :--- |
| ✅ PASS | Suite 1 | 1.1 Trigger phrase ('Use when…') present | `'use when reviewing abap c'` |
| ✅ PASS | Suite 1 | 1.2 Description contains high-signal domain keywords | `Found 6/7 keywords` |
| ✅ PASS | Suite 1 | 1.3 Author is set to 'Kallol Chakraborty' | `Author: 'Kallol Chakraborty'` |
| ✅ PASS | Suite 1 | 1.4 Tags exist and include key SAP domains | `['abap', 'code-review', ...]` |
| ✅ PASS | Suite 1 | 1.5 Scope isolation (No non-ABAP skills linked) | `['requesting-code-review']` |
| ✅ PASS | Suite 2 | 2.1 Positive prompt mapping recall (10 ABAP intents) | `Recall: 10/10` |
| ✅ PASS | Suite 2 | 2.2 Negative prompt exclusion precision (8 Non-SAP intents) | `Precision: 8/8` |
| ✅ PASS | Suite 3 | 3.1 4-Step Process explicitly defined | `Found 4-step header` |
| ✅ PASS | Suite 3 | 3.2 Completion criteria for all 4 steps | `Found 5 gates` |
| ✅ PASS | Suite 3 | 3.3 Output severity levels defined ([CRITICAL], [WARNING], [OPTIMIZATION]) | `All 3 severities exist` |
| ✅ PASS | Suite 3 | 3.4 Mandatory Markdown Report Table schema specified | `Table columns present` |
| ✅ PASS | Suite 4 | 4.1 All 15 Enterprise ABAP concepts covered | `Covered all 15 concepts` |
| ✅ PASS | Suite 5 | 5.1 Anti-Vagueness (Zero weak/hedging words) | `Strictly imperative` |
| ✅ PASS | Suite 5 | 5.2 High-assertiveness mandatory language used | `['must', 'mandatory', 'always']` |
| ✅ PASS | Suite 6 | 6.1 All referenced MD files exist | `All 4 links valid` |
| ✅ PASS | Suite 6 | 6.2 Reference files non-trivial (>200 chars) | `All reference files rich` |
| ✅ PASS | Suite 7 | 7.1 Refactoring examples directory present | `Files found: 1` |
| ✅ PASS | Suite 7 | 7.2 Balanced [BAD] vs [GOOD] contrast pairs (≥5 pairs) | `7 [BAD], 7 [GOOD]` |
| ✅ PASS | Suite 7 | 7.3 Authentic ABAP syntax tokens present in code blocks | `Syntax validated` |
| ✅ PASS | Suite 8 | 8.1 Zero duplicate instructions in SKILL.md | `Clean instruction graph` |
| ✅ PASS | Suite 9 | 9.1 Low cognitive load (No prose paragraphs >100 words) | `Long paragraphs: 0` |
| ✅ PASS | Suite 9 | 9.2 Structured list formatting for scannability | `Found 38 bullet items` |
| ✅ PASS | Suite 10 | 10.1 SKILL.md optimal token size (<2,500 tokens) | `Tokens: ~1980` |
| ✅ PASS | Suite 10 | 10.2 Total skill payload under context budget (<5,000 tokens) | `Total tokens: ~3827` |
| ✅ PASS | Suite 11 | 11.1 '## Behavioral Guardrails' section present | `Section header found` |
| ✅ PASS | Suite 11 | 11.2 ≥3 NEVER directives enforced | `Found 10 NEVER directive(s)` |
| ✅ PASS | Suite 11 | 11.3 MUST NOT / MUST NEVER prohibitions present (≥2) | `Found 2 strong prohibition(s)` |
| ✅ PASS | Suite 11 | 11.4 Output completeness gate (Before/After requirement) documented | `Before/After requirement found` |
| ✅ PASS | Suite 11 | 11.5 Scope rejection instruction for non-ABAP code present | `Scope rejection found` |

> **Final Evaluation Score**: `29/29` — **ALL 29 RIGOROUS ASSERTIONS PASSED** 🎉 *(Execution Latency: 2.65 ms)*

---

## 📁 Repository Structure

```text
ABAP Code Review Skill/
├── skills/
│   └── abap-code-review/                         # Canonical Anthropic Skill entrypoint
│       ├── SKILL.md                              # Core agent instruction orchestrator & YAML metadata
│       ├── references/                           # Progressive disclosure reference manuals
│       │   ├── clean-abap-and-architecture.md    # OO principles, Dependency Injection, RAP, CDS, and layer separation
│       │   ├── modern-syntax-and-performance.md    # OpenSQL optimization, constructor expressions, table expressions
│       │   ├── security-and-testing.md           # Authority checks, DCL, dynamic SQL safety, cl_abap_testdouble
│       │   └── version-control-and-cicd.md       # abapGit serialization, transport-vs-git, branching, abaplint/ATC gates
│       ├── examples/                             # Production refactoring patterns
│       │   └── enterprise-refactoring.md         # Bad vs. Good refactoring code pairs (SQL injection, Authority checks, Subroutines)
│       └── scripts/                              # Automated validation & evaluation harness
│           ├── validate_skill.py                 # Structure, frontmatter, & reference link validator
│           └── run_evals.py                      # High-rigor 11-suite evaluation harness
├── .agents/skills/abap-code-review/              # Agentic IDE compatibility layer (symlinked to skills/)
└── README.md                                     # Main documentation (this file)
```

---

## 🛠️ Usage Guidelines

### How AI Agents Use This Skill

1. **Automatic Discovery**: In supported agentic IDEs, any workspace containing `.agents/skills/abap-code-review/` will automatically discover and load the `abap-code-review` skill.
2. **Triggering**: Prompt the agent with requests such as:
   - *"Review this ABAP class `ZCL_PALLET_OPTIMIZER` for performance and security."*
   - *"Check if this OpenSQL query violates Clean ABAP guidelines."*
   - *"Refactor this procedural subroutine into a modern OO ABAP method."*

---

## Contributing

Contributions welcome. Please ensure that all modifications pass the rigorous `run_evals.py` harness prior to submitting any pull requests.

- Report issues or suggest features via GitHub Issues.
- Submit updates to the evaluation matrices if new Clean ABAP standards are published by SAP.

---

**Maintained by**: Kallol Chakraborty · **Repository**: [github.com/kallolchakraborty/ABAP-guardian](https://github.com/kallolchakraborty/ABAP-guardian)
