---
layout: post
title:  "AI in Tasks"
date:   2026-12-1 17:30:00 -0600
categories: UML
---

## When to use AI

AI can be useful for work that is time-consuming, repetitive, or difficult to begin. It can suggest test cases, summarize requirements, draft documentation, explain unfamiliar code, search for inconsistencies, and propose several approaches to a new feature. Used as a tool for exploration and drafting, AI can help a developer move faster without replacing the developer's judgment.

The codebase should not be assumed to be safe merely because an AI tool is involved. Giving an assistant unrestricted access can expose credentials or private data, and an incorrect suggestion can modify the wrong file or introduce a subtle regression. A safer approach is to provide the smallest amount of context needed for the task and to keep access separate from production data and deployment credentials.

AI is also a poor fit for decisions that require guaranteed correctness or accountability. It should not approve its own work, decide which security controls are sufficient, or publish changes without review. The final responsibility remains with the developer and team that own the software.

## Choosing a good task

A useful task for AI has clear inputs, clear expected behavior, and a result that can be checked. Writing unit tests for a pure function, summarizing a log file, identifying places in a document that need updates, or converting example data into fixtures are good examples. These tasks have boundaries, and errors can be noticed through tests or a short review.

Tasks should be more limited when they involve an architecture, business rules, or sensitive information. Instead of asking an assistant to redesign an entire application, it is more predictable to ask for a comparison of two approaches, a review of one module, or a proposed implementation for a small component. The developer can then choose a direction and verify the result.

AI is especially useful as a second pass. It can examine a diff for an edge case, look for inconsistent naming, or explain a confusing section of code. The developer should still inspect the original implementation, because a generated explanation may hide uncertainty or make an incorrect assumption sound plausible.

## How I use AI

I use AI for test cases, finding errors, draft documentation, and other repetitive tasks. Test case generation is particularly effective because AI can quickly suggest normal inputs, boundary values, invalid inputs, and possible state combinations. These suggestions are not automatically correct or complete, so I use them as a starting list and add or remove cases based on the code's real behavior.

I also use AI to search for potential mistakes in code I have already written. An assistant may identify a missing null check, an exception that is not handled, or a path that has not been tested. However, I validate every finding by reading the relevant code and running tests. Without that validation, AI could spend time fixing a harmless pattern or introduce a more serious problem.

For documentation, AI can turn implementation notes into a first draft or identify terms that are no longer accurate. It still needs a human to confirm that setup steps work, examples match the application, and no private configuration has been included.

## Keeping AI from becoming too risky

I do not give AI access to important files or production credentials. For a task that does not require the entire repository, I provide only the relevant files or a focused code excerpt. I also keep secrets outside of prompts and tool configurations, since pasted credentials can spread beyond the project session.

Changes should be isolated and reviewed before they become part of the application. Using a branch, a diff, or a pull request makes it possible to see exactly what changed. Automated tests, linters, type checks, and a code review provide independent evidence that the change is reasonable.

The safest workflow is to treat AI-generated code like code from an unfamiliar contributor:

1. State the requirement and relevant constraints.
2. Share only the necessary context.
3. Review the proposed change line by line.
4. Run focused tests and the project's normal checks.
5. Inspect the diff for unintended files or dependencies.
6. Integrate it only after the result is understood.

## A practical limit

AI can make a developer faster, but it does not remove the need to understand the system. A person still has to decide what should be built, interpret the requirements, recognize when context is missing, and take responsibility for the deployed result. The best use of AI is to reduce mechanical work while preserving that human judgment.