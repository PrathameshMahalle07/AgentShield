# AgentShield

### Local-First Security Gateway for AI Agents

**Don't just trust what an AI agent wants to do. Verify what it's allowed to do.**

AgentShield is a local-first security engineering prototype designed to control and secure AI-agent tool execution. It operates between an AI agent and the tools it wants to use, enforcing deterministic authorization, policy validation, provenance checks, risk assessment, and human approval before protected actions are dispatched.

An AI model can propose an action. **AgentShield decides whether that action is authorized.**

---

## Why AgentShield?

AI agents can interact with files, APIs, databases, emails, and external services. But what happens when an agent encounters malicious instructions hidden inside an email, document, or webpage?

AgentShield addresses this challenge by introducing an independent security enforcement layer between agent reasoning and tool execution.

Instead of relying entirely on prompt-injection detection, AgentShield uses trusted host identity, task permissions, deterministic policies, and a controlled execution gateway.

## Core Architecture

```mermaid
flowchart TD
    A["AI Agent"] --> B["Proposed Tool Action"]
    B --> C["Task Authorizer"]
    C --> D["Data Provenance"]
    D --> E["Policy Engine"]
    E --> F["Risk Governor & Content Scanner"]
    F --> G{"Policy Decision"}
    G -->|BLOCK| H["Reject & Audit"]
    G -->|REVIEW| I["Human Approval"]
    G -->|ALLOW| J["Execution Gateway"]
    I -->|Approved| J
    I -->|Rejected| H
    J --> K["Registered Tool Handler"]
    K --> L["Output Protection"]
    L --> M["Audit Engine"]
```

**Core principle:** Security enforcement happens outside the model's decision-making process.

## Key Security Features

| Component | Responsibility |
|---|---|
| Task Authorization | Permissions bound to identity, session, task, and action |
| Data Provenance | Tracks source references, trust, sensitivity, and task scope |
| Policy Engine | Deterministic ALLOW, REVIEW, or BLOCK decisions |
| Risk Governor | Risk scoring, rate limits, and quarantine |
| Content Scanner | Inspection of potentially unsafe content |
| Human Approval | Action-bound, single-use approval mechanisms |
| Execution Gateway | Final policy validation and controlled tool dispatch |
| Idempotency Ledger | Helps prevent unintended repeated side effects |
| Audit Engine | Audit records and integrity checkpoints |

## Defense-in-Depth

- Exact action authorization instead of unrestricted agent permissions.
- Task- and identity-bound data provenance.
- Fail-closed behavior when critical security checks fail.
- Revalidation immediately before tool execution.
- Approval tokens bound to the exact authorized action.
- SQLite-backed idempotency and audit options.
- Output scanning, redaction, and provenance tracking.

## Technology Stack

**Security Engine**
- Python 3.11+
- Deterministic policy enforcement
- SQLite persistence
- HMAC-SHA256 integrity mechanisms

**Dashboard and Local Playground**
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Express

**Testing and Verification**
- Python unittest
- Ruff
- Bandit
- Mypy
- npm audit
- Adversarial evaluation
- Performance benchmarks

## Project Structure

```text
AgentShield/
│
├── security_engine/
│   ├── task_authorizer.py
│   ├── data_provenance.py
│   ├── policy_engine.py
│   ├── risk_governor.py
│   ├── content_scanner.py
│   ├── execution_gateway.py
│   ├── approval.py
│   ├── audit_engine.py
│   ├── api_bridge.py
│   └── sqlite_*.py
│
├── src/
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── tests/
├── examples/
├── benchmarks/
│
├── THREAT_MODEL.md
├── SECURITY.md
├── HARDENING_REPORT.md
├── pyproject.toml
└── package.json
```

## Getting Started

### Prerequisites

- Python 3.11 or newer
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/PrathameshMahalle07/AgentShield.git
cd AgentShield
```

### 2. Install frontend dependencies

```bash
npm ci
```

### 3. Run the local playground

```bash
npm run dev
```

The local demo server binds to `127.0.0.1`.

### 4. Run the security test suite

```bash
python -m unittest discover -s tests -t . -v
```

### 5. Run adversarial evaluation

```bash
python -m security_engine.adversarial_eval
```

### 6. Run performance benchmarks

```bash
python benchmarks/perf_benchmark.py
```

### 7. Build the frontend

```bash
npm run build
```

## Security Testing

AgentShield includes tests covering important security boundaries, including:

- Task authorization and permission isolation.
- Provenance validation and cross-task isolation.
- Approval verification and replay prevention.
- Audit integrity and tamper resistance.
- Gateway enforcement and dispatch protection.
- SQLite persistence and idempotency.
- Adversarial input handling.

## Intended Use Cases

- AI-agent tool authorization.
- Secure execution gateways.
- Prompt-injection defense in agent workflows.
- Protection against unauthorized tool calls.
- Human-in-the-loop agent execution.
- Security monitoring and auditability.

## Security Scope and Limitations

AgentShield is an experimental security engineering prototype, not a production security certification.

Important limitations:

- Content scanning is heuristic and cannot guarantee detection of every prompt injection.
- Provenance accuracy depends on trusted ingestion adapters.
- Production authentication and real tool integrations must be implemented by the host application.
- SQLite persistence is intended for single-host use, not distributed coordination.
- External side effects may require reconciliation after an uncertain execution outcome.
- The local playground uses synthetic demonstrations and does not connect real tools.

For detailed security assumptions and verification evidence, see:

- [Threat Model](THREAT_MODEL.md)
- [Security Policy](SECURITY.md)
- [Hardening Report](HARDENING_REPORT.md)

## Project Direction

The long-term direction is to make AgentShield an independent security layer that can integrate with AI-agent frameworks and applications.

The goal is simple:

**Let AI agents reason freely, but never let them execute actions without authorization.**

---

## Author

**Prathamesh Mahalle**

AI & Data Science Student | AI Security and Agent Systems

- GitHub: [@PrathameshMahalle07](https://github.com/PrathameshMahalle07)
- LinkedIn: [Prathamesh Mahalle](https://linkedin.com/in/prathamesh-mahalle-91005837b)

---

<p align="center">
  <b>AgentShield — Security Between Intelligence and Execution.</b>
</p>
