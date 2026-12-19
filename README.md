<p align="center">
  <img src="timestone-sticker.png" alt="Timestone visual — a figure examining possible paths" width="520">
</p>

<h1 align="center">TIMESTONE</h1>

<p align="center">
  <strong>Human judgment at the right moment.</strong><br>
  A human decision layer for AI agents.
</p>

<p align="center">
  <a href="#the-idea">The idea</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#the-decision-panel">The decision panel</a> ·
  <a href="#design-principles">Principles</a> ·
  <a href="#project-status">Status</a>
</p>

---

AI agents can plan, write, inspect, and execute. But when an important choice has more than one reasonable path, guessing is not good enough.

**Timestone gives an agent a way to pause, explain the decision, and ask a person to choose.** The agent receives that choice and continues its work.

It does not replace the agent. It does not take over the workflow. It steps in only when human judgment is useful.

## The idea

The name takes inspiration from the Time Stone: the ability to look across possible paths before choosing one.

Timestone applies that idea to agent decisions:

**The agent explores the options. Timestone makes the trade-offs clear. A human chooses the path. The agent carries on.**

## The problem

An agent working on a real task will eventually meet decisions like:

- Should I delete these files or investigate their references first?
- Should I modify the existing service or introduce a separate one?
- Which approach best fits the current architecture?
- Is this deployment change safe to proceed with?
- The requirement is ambiguous. Which interpretation should I follow?

A generic approval prompt often reduces this to **Allow / Deny**. That leaves the person to reconstruct the context and understand the consequences themselves.

Timestone is designed to show the decision, not just ask for permission.

## How it works

```text
┌──────────────────────┐
│       AI AGENT       │
│   working normally   │
└──────────┬───────────┘
           │ reaches a meaningful decision
           ▼
┌──────────────────────┐
│      TIMESTONE       │
│   builds a request   │
└──────────┬───────────┘
           ▼
┌─────────────────────────────────────┐
│            HUMAN DECISION           │
│                                     │
│  Situation → What is happening?     │
│  Task      → What must be done?     │
│  Actions   → What are the options?  │
│  Results   → What follows from each?│
└──────────┬──────────────────────────┘
           │ human selects an action
           ▼
┌──────────────────────┐
│   DECISION RETURNED  │
│  choice + optional   │
│       guidance       │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│       AI AGENT       │
│    resumes the task  │
└──────────────────────┘
```

The agent remains responsible for execution. Timestone handles the human decision moment and returns a structured response to the waiting agent.

## The decision panel

Every request is organised around four questions.

| Section | What the person needs to understand |
|---|---|
| **Situation** | What is happening right now? Include the relevant context. |
| **Task** | What outcome is the agent trying to achieve? |
| **Actions** | What are the genuinely different ways forward? |
| **Results** | What are the likely consequences, risks, costs, and trade-offs of each action? |

A person can inspect an option, understand its consequences, choose an action, and optionally add guidance.

The interface should make the decision understandable without making the person read the agent's entire internal trace.

## Example: a code-level implementation decision

Imagine you ask your coding agent:

> Add live notifications when a user receives a new message.

The agent inspects the repository and finds a **FastAPI backend**, a **React frontend**, and an existing `Notification` SQLAlchemy model. It discovers that notifications are stored in PostgreSQL, but the browser has no way to receive new ones immediately.

The agent needs to choose how the backend will deliver new notifications to the frontend. Timestone pauses the agent and presents the decision.

### Situation

The backend can store notifications, but the frontend cannot receive them instantly. The current application uses FastAPI, React, and PostgreSQL.

### Task

Implement live notification delivery using the existing stack.

### Actions

| Option | Implementation approach |
|---|---|
| **A — Server-Sent Events (SSE)** | FastAPI `StreamingResponse` endpoint + React `EventSource` client |
| **B — WebSockets** | FastAPI WebSocket endpoint + connection manager + React WebSocket client |
| **C — Polling** | HTTP endpoint + React polling hook |

### Results — What happens if this option is chosen?

#### A — Server-Sent Events (SSE)

**Benefits**
- The server can push notifications to the browser over a single long-lived HTTP connection.
- Updates arrive quickly without repeated polling requests.
- The browser's native `EventSource` supports automatic reconnection in common disconnect scenarios.

**Defects and risks**
- Communication is one-way. If the feature later needs frequent two-way real-time interaction, SSE may no longer be sufficient.
- Long-lived connections need appropriate proxy and server timeout settings.
- Authentication needs attention because the browser's native `EventSource` API does not support arbitrary request headers.

#### B — WebSockets

**Benefits**
- A persistent, two-way connection lets the server send notifications and the client send real-time messages over the same channel.
- It leaves room for future interactive features such as live presence, acknowledgements, or collaborative updates.

**Defects and risks**
- The application must manage connection state, disconnects, reconnection, and stale connections.
- If the backend runs multiple workers or instances, keeping connections only in process memory can cause delivery gaps.
- A shared broker or coordination mechanism may be needed as the application scales.

#### C — Polling

**Benefits**
- Uses ordinary HTTP requests and is straightforward to deploy, inspect, test, and debug.
- Avoids maintaining persistent connections.
- Can work with the application's existing request and authentication flow.

**Defects and risks**
- Notifications only appear after the next polling request, so delivery is not truly immediate.
- Short polling intervals create repeated requests even when there are no new notifications.
- Longer polling intervals reduce load but make updates feel slower.

### Human decision

The developer compares the consequences and chooses **A — SSE**. They add:

> Use the existing authentication approach. Keep this limited to notification delivery; don't add another infrastructure service.

Timestone returns the selected action and note to the agent. The agent checks that the choice is still applicable, then resumes coding.

**The distinction matters:** Actions describe the available implementation paths. Results explain what is likely to happen after choosing each path — the benefits, defects, trade-offs, and risks. The file-by-file implementation plan comes after the human's decision, when the agent resumes coding.

## What Timestone is — and is not

**Timestone is:**
- A lightweight human decision layer for existing AI agents.
- A structured way to present context, alternatives, and consequences.
- A pause-and-resume interaction, not a new agent runtime.
- Designed to work alongside agent tools and protocols.

**Timestone is not:**
- An AI agent or agent framework.
- A workflow automation platform.
- A dashboard that monitors every agent action.
- A blanket approval prompt for every tool call.
- An autonomous system that chooses on the person's behalf.

## Design principles

1. **Ask at the right moment.** Routine work should keep moving. Interrupt when a decision genuinely benefits from human judgment.
2. **Explain before asking.** A person should not have to guess why the agent paused.
3. **Show meaningful alternatives.** Options must represent distinct paths, not cosmetic variations.
4. **Make consequences visible.** Include risks, costs, reversibility, and uncertainty. Do not present guesses as facts.
5. **Keep the human in control.** The person chooses; the agent executes within its own permissions.
6. **Fail safely.** Cancellation, timeout, or a disconnected interface must never be interpreted as approval.
7. **Stay lightweight.** Integrate with existing agents instead of building another orchestration platform.

## Project status

**Early-stage project — product concept and interaction contract.**

The first milestone is deliberately narrow:

- One working integration with an existing agent.
- Explicit decision requests from that agent.
- The Situation / Task / Actions / Results interface.
- Human selection and optional written guidance.
- A structured response returned to the waiting agent.
- A demonstrable pause → decide → resume cycle.

Automatic decision detection, multiple integrations, hosted services, accounts, and analytics are out of scope until the first end-to-end flow works.

No integrations or performance claims are being presented as shipped today.

## Contributing

The most useful contribution is one that helps prove the core interaction with a real agent. Keep proposals focused: make a decision clearer, safer, or easier to return to the agent.

Ideas, issues, and focused pull requests are welcome.

---

<p align="center">
  <strong>TIMESTONE</strong><br>
  Human judgment at the right moment.
</p>
