---
name: system-design-note
description: Create, complete, or revise repository Markdown notes for high-level design (HLD), low-level design (LLD), and database topics (DB). Use for design and database interview notes, including walkthroughs, Mermaid diagrams, and explanations of existing implementations. Use dsa-note for standalone algorithms problem write-ups.
---

# System Design Note

Create an interview study note that explains the problem, walks through the design, and connects the diagrams and examples to the behavior of the system.

## Follow the repository examples

Read the target note or supplied material first, then consult the closest repository example.

| Note type | Repository example | What to borrow |
| --- | --- | --- |
| LLD | [LLD for Splitwise](<../../../System Design/LLD for Splitwise.md>) | Class responsibilities, core invariants, a worked operation, commented code, and a test run |
| HLD | [Distributed Rate Limiter and API Gateway](<../../../System Design/Distributed Rate Limiter and API Gateway.md>) or [Idempotent Payment Gateway](<../../../System Design/Idempotent Payment Gateway.md>) | Architecture overview, request lifecycle, failure behavior, and trade-offs |
| DB | [Database Indexes](../../../DB/Index.md) | Motivation, visual explanation of internals, concrete query or data examples, and practical trade-offs |

Use the examples for structure and level of detail. Derive technical claims from the current topic and verify them against the design, code, or database behavior being documented.

## Write the note

1. Edit the requested Markdown file in place or create it in the relevant folder if the task is a new note. Follow the existing title and section conventions. Preserve the author's design and wording where practical, and keep narrow edits scoped to the requested change.
2. Open with the problem and a concrete scenario. For a system, identify the relevant functional and non-functional requirements. For a database concept, show the query, workload, or storage problem that motivates it. Label any assumed numbers or constraints that drive the design.
3. Give an overview before explaining the internals. State what each important component or class owns, then walk through the main operation with a concrete input, intermediate steps, and an outcome. State the key invariants and explain how the design maintains them. Use compact tables for responsibilities, interfaces, decisions, or failure cases when they improve scanning.
4. Describe choices in terms of what they buy and what they cost for this workload. Add a short interview recap, practical follow-ups, or things to revisit when they capture insights that are worth retaining.

## Choose the depth for the topic

### High-level design

Start with requirements and system boundaries, then show architecture and component responsibilities. Cover APIs and data ownership where they shape the design. Trace the main request and any meaningful retries or asynchronous steps. Explain consistency, failure and recovery behavior, and scaling limits with concrete scenarios. Tie design choices to the stated requirements.

### Low-level design

Show the classes, relationships, responsibilities, and public interfaces. Explain the core state and its invariants before the operation flow and code. If a design pattern is used, show the behavior or extension point it enables. When the note includes an implementation, preserve the existing language and behavior except for requested or explained fixes. Add comments at validation boundaries, non-obvious branches, and state changes. Use a worked example or a test run with expected results. Include relevant operation costs and space usage.

### Databases

Explain the mechanism through a query, schema, storage layout, or access path. Show what the engine reads, writes, locks, or maintains when relevant, and explain when the approach helps and what it costs. Name the engine and version when claims depend on them. Distinguish planner estimates from measured execution time, and label illustrative results separately from actual output.

## Use Mermaid to explain behavior

Add fenced Mermaid diagrams to substantial notes where they clarify structure, decisions, or event order. Place a diagram next to the explanation it supports.

- Use a `flowchart` for high-level architecture, decision logic, request routing, query plans, or storage access paths.
- Use a `sequenceDiagram` for calls across components, database interactions, retries, and error branches. Label alternative outcomes when they matter.
- Use a `classDiagram` for LLD responsibilities and relationships, an `erDiagram` for schema relationships, or a `stateDiagram-v2` for lifecycle transitions.

Keep each diagram focused on one idea. Use readable labels, show the direction of calls or state transitions, and match names and behavior in prose, code, and diagrams. A focused edit may only require updating the diagrams affected by the change.

## Validate before finishing

- Trace the worked example through the design and check that failure branches, state changes, and results agree across the note.
- Check Mermaid syntax and render the diagrams when a renderer is available. Check code or SQL with available tooling when the task adds or changes it. Distinguish checks you ran, examples with expected results, and anything you could only inspect.
- Verify that claims about guarantees, complexity, and performance match the implementation or the stated assumptions. Use primary documentation for engine- or version-specific facts that need verification.
