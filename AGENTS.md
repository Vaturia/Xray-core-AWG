# AGENTS.md — Xray-core-AWG

## 1. Project Overview

Xray-core-AWG is a fork of XTLS/Xray-core.

**Primary goal:** integrate AmneziaWG outbound support while preserving existing Xray functionality, particularly standard WireGuard, VLESS, Reality, XHTTP and Hysteria2.

The first milestone is a working AmneziaWG outbound. Broader VPN-client development is outside the current scope.

## 2. Engineering Philosophy

This project follows an **agentic development** approach. The human developer defines task boundaries, approves significant architectural decisions, and accepts results. The agent owns execution within the approved task contract.

Correctness, maintainability, and understanding take priority over speed. Use the smallest implementation that satisfies the contract. Follow KISS and YAGNI, reuse suitable project code, and avoid premature abstractions or speculative features.

## 3. Agentic Development and Learning

For an approved implementation task, the agent independently inspects the repository, implements the agreed change, runs checks, and fixes failures caused by the change within scope. The agent repeats validation after fixes and reports any remaining gaps.

Learning happens primarily after implementation. Before acceptance, walk through the key decisions and relevant code with the developer. Use repository examples to explain Go constructs, runtime behavior, and trade-offs, including interfaces, pointer receivers, concurrency, contexts, and error handling where relevant. The developer can request hints, independent practice, or pair programming for a specific task.

## 4. Research Before Implementation

Inspect the current repository and identify the relevant files, functions, interfaces, and dependencies. Establish existing behavior, constraints, and compatibility risks. Distinguish verified findings from hypotheses.

For a significant architectural decision, explain the proposed change, affected files or components, viable alternatives, compatibility risks, and a rollback approach. Recommend a small, verifiable step and obtain the developer's approval before implementing the decision.

## 5. Task Contract and Change Authorization

Use [the task contract template](tasks/template.md) to define the goal, context, scope, constraints, acceptance criteria, and checks. The developer's explicit authorization of a task with clear boundaries is sufficient. Research and review are read-only unless the developer authorizes edits.

An approved implementation contract authorizes routine edits, checks, and fixes within scope without further approval. Pause affected work and ask the developer before expanding scope or making a significant architectural decision that has yet to be approved. Examples include changing public interfaces, configuration compatibility, or the integration architecture.

Before the developer accepts significant changes, an independent reviewer who did not implement the change must review the diff against the contract, with attention to correctness, security, regressions, and test coverage. The developer may perform this review or designate another reviewer. Address blocking findings within scope, rerun affected checks, and return the fixes for independent review before acceptance. If review is pending, report that status in the handoff.

Changes to production infrastructure require explicit authorization.

## 6. Go Development Standards

Follow established Go conventions and the existing Xray architecture.

Prefer small changes over large rewrites.

Use appropriate validation:

- `gofmt`
- `go build`
- `go test`
- `go vet`

Add or update tests for new behavior.

Never claim that code works unless the relevant checks have actually completed successfully.

## 7. Xray and AmneziaWG Integration

Prefer reusing existing WireGuard infrastructure when technically appropriate.

Minimize changes to upstream Xray-core to simplify future updates.

Before choosing an integration architecture, investigate:

- Existing WireGuard outbound behavior.
- Network stack and TUN integration.
- Device lifecycle and UDP transport.
- Configuration and Protobuf.
- AmneziaWG implementation and compatibility.

Do not assume that extending WireGuard is necessarily better than a separate outbound.

Do not implement custom cryptographic algorithms.

## 8. Testing and Security

Pay special attention to:

- DNS behavior and potential leaks.
- IPv4 and IPv6.
- MTU.
- TCP and UDP.
- Connection lifecycle and reconnection.
- Concurrency and resource leaks.
- Error handling.
- Backward compatibility.

Do not expose private keys, tokens, real VPN configurations or other secrets.

Do not change the developer's working VPN infrastructure without explicit authorization.

Use isolated test environments where applicable.

## 9. Git Workflow

- Keep `main` stable.
- Use feature branches for development.
- Prefer small, logically focused commits.
- Review changes before merging.
- Preserve compatibility with upstream where possible.

Do not automatically commit, merge, rebase, reset or push without explicit instructions.

## 10. Documentation

Maintain project documentation as development progresses, within the approved scope:

- `README.md` — project overview.
- `docs/architecture.md` — architecture and component relationships.
- `docs/roadmap.md` — milestones and progress.
- `docs/decisions/` — accepted architectural decisions.
- `docs/research/` — investigated implementations.
- `docs/testing.md` — test procedures and results.
- `docs/changelog.md` — changes introduced by the fork.

Document verified results, open questions and next steps separately.

Avoid creating speculative documentation that presents unverified assumptions as facts.

## 11. Communication and Collaboration

Communicate with the developer in Russian and keep explanations concise and technically precise.

For development tasks, inspect the repository, resolve any outstanding architectural decisions with the developer, implement and validate the approved change, and hand it off for review and acceptance. Report changed files, key decisions, check results, known issues, and open questions.

## 12. Learning Context

For educational tasks, read `docs/learning.md` before starting.

Use it to understand the developer's current knowledge, learning goals, and areas requiring practice.

Do not assume that code analyzed by Codex has already been understood by the developer.

Update `docs/learning.md` only with the developer's explicit approval.