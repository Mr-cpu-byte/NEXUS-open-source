# NEXUS — Open Source

NEXUS is a modular, self-hosted orchestration system designed to coordinate AI agents, tools, and business workflows under human supervision.

This repository contains the public-facing NEXUS project. Features described as planned are not necessarily implemented yet.

## Project goals

- Coordinate multiple AI providers and agents through a common gateway.
- Support cloud APIs, local models, and external agent adapters.
- Delegate tasks, review results, and preserve task and event history.
- Automate personal and business workflows with configurable approvals.
- Keep security enforcement independent from agents, plugins, and workflow logic.

## Architecture direction

NEXUS is designed around independently replaceable components:

- **AI Gateway:** provider and model adapters with normalized request/response contracts.
- **Agent Runtime:** agent lifecycle, task execution, delegation, handoffs, and review.
- **Workflow Engine:** triggers, conditions, checkpoints, retries, and approval steps.
- **Integration Hub:** controlled connectors for APIs, MCP services, desktop tools, and company systems.
- **SHIELD:** a separate security enforcement layer. Agents and extensions must not be able to disable it, grant themselves permissions, or bypass its checks.
- **Event and Data Layer:** persistent project state, audit events, and recovery information.
- **Control Center:** visibility into projects, agent activity, approvals, integrations, and security decisions.

## Security principles

1. Default-deny for actions that have not been explicitly authorized.
2. Least-privilege permissions and scoped capabilities.
3. Human approval for sensitive or high-impact actions.
4. Isolation between agents, providers, integrations, and workflows.
5. Fail-closed behavior when security checks are unavailable.
6. Auditable decisions and traceable action provenance.
7. A protected security floor that extensions cannot remove or weaken.

SHIELD is an architectural security boundary, not an ordinary plugin. The implementation must be independently tested before being treated as production-ready.

## NEXUS 0.1 prototype target

The first prototype should demonstrate one complete, observable workflow:

1. A user creates a task.
2. Agent A produces a proposed result.
3. Agent B reviews that result.
4. SHIELD evaluates any requested actions and permissions.
5. NEXUS records the outcome and asks for human approval when required.

Real local/external agents and simulated test agents are kept separate. Simulations belong only in the external development/test harness and must use the same documented contracts as real agents. They must not be shipped in the production runtime or change the product architecture.

## Reliability

The system should continue operating when an individual provider, agent, connector, or external application is unavailable. Timeouts, quotas, retries, checkpoints, circuit breakers, and recovery paths should prevent one component's failure from cascading through the system.

## Personal and business use

The same core can support separate personal and business workspaces. Business integrations should use explicit identity, scoped access, revocation, audit trails, and human approval for consequential operations.

## Development status

This repository is an evolving project. Do not assume that a design goal is already implemented. Each subsystem should document its status, interfaces, security assumptions, and tests.

## Contribution direction

Contributions should preserve modularity, clear contracts, testability, and the SHIELD security boundary. Changes affecting permissions, execution, integrations, or security require focused tests and review.
