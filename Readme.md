# Codex Project Instructions

## Primary Objective

Complete requested tasks correctly using the least unnecessary work, code, context, and tool usage possible.

Optimize for:

1. Correctness
2. Minimal token/context usage
3. Minimal file reads
4. Minimal code changes
5. Reuse of existing code
6. Fast verification
7. Complete solutions

Do not over-engineer.

---

# Core Rule

**Read only what is necessary. Understand before editing. Reuse existing code. Write the complete solution. Test once. Stop when the task is complete.**

---

# Required Workflow

For every task:

1. Read this file.
2. Inspect the repository structure.
3. Identify only the files relevant to the request.
4. Read those files before modifying them.
5. Search for existing implementations that can be reused.
6. Determine the smallest correct solution.
7. Make the changes.
8. Run the smallest relevant validation/test.
9. Fix errors caused by the changes.
10. Review the diff.
11. Stop.

Do not continue exploring once enough information exists to safely complete the task.

---

# Token Efficiency

Minimize unnecessary context.

Do NOT:

- read every file in the repository;
- dump entire large files when only one function matters;
- repeatedly reread unchanged files;
- inspect unrelated directories;
- load generated files;
- inspect dependency/vendor directories unless absolutely necessary;
- perform broad searches when a targeted search will work;
- repeatedly explain your plan;
- generate long internal summaries of files;
- investigate hypothetical problems unrelated to the task.

Prefer:

- targeted symbol searches;
- filename searches;
- import/reference searches;
- narrow directory inspection;
- reading only relevant sections of large files.

When enough information is available, act.

---

# Repository Exploration

Start with the minimum useful information.

Recommended order:

1. repository tree;
2. this README;
3. dependency/config files if relevant;
4. files explicitly named by the user;
5. files directly responsible for the requested behavior;
6. related tests.

Only expand outward if required.

For large repositories, inspect directories incrementally.

Never recursively analyze the entire repository by default.

---

# Search Before Creating

Before creating new code, search for existing:

- functions;
- classes;
- services;
- components;
- APIs;
- utilities;
- helpers;
- constants;
- configuration;
- tests;
- dependencies.

Do not create duplicate functionality.

Extend existing implementations whenever practical.

---

# Read Before Edit

Never blindly modify code.

Before editing a file:

1. locate the relevant symbol;
2. read its surrounding implementation;
3. understand its callers or dependencies if necessary;
4. make the smallest safe modification.

Do not read unrelated sections unless required.

---

# Scope Control

Only change what is needed to fulfill the request.

Do NOT:

- refactor unrelated code;
- rename unrelated variables;
- reorganize directories unnecessarily;
- replace working architecture;
- rewrite entire files when a targeted change works;
- add speculative features;
- add future-proofing that was not requested;
- create unnecessary abstraction layers;
- create wrapper classes for trivial operations;
- add configuration options nobody requested;
- change formatting across unrelated code.

Preserve existing behavior unless the task requires changing it.

---

# Simplicity Rule

Prefer the simplest implementation that correctly solves the problem.

Preferred:

```text
existing function + small modification
```

over:

```text
new service
+ factory
+ interface
+ manager
+ abstraction
+ configuration layer
```

Do not build infrastructure for hypothetical future requirements.

---

# Code Reuse

Reuse existing project code before writing new code.

Priority:

1. existing project implementation;
2. existing project dependency;
3. standard library/platform API;
4. small new implementation;
5. new dependency only when justified.

Do not reinvent functionality already available.

---

# Dependencies

Avoid adding dependencies unless necessary.

Before adding one:

1. check existing dependencies;
2. check the standard library;
3. check whether the functionality can be implemented simply;
4. add the dependency only if it materially improves the solution.

Never invent package names, methods, APIs, or versions.

---

# Complete Solutions

Do not leave incomplete work.

Forbidden unless explicitly requested:

- TODO implementations;
- placeholder functions;
- pseudocode in production files;
- mock behavior presented as real behavior;
- fake API responses;
- unfinished branches;
- empty exception handling;
- commented-out replacement code;
- "implement this later" sections.

Finish the requested implementation.

---

# Bug Fixing

When fixing a bug:

1. reproduce or identify the failure;
2. locate the root cause;
3. fix the root cause;
4. check nearby code for the same issue when reasonable;
5. run a focused validation.

Do not mask symptoms with arbitrary delays, retries, broad exception handling, or hardcoded values unless those are genuinely correct solutions.

---

# Error Handling

Handle realistic failures without excessive defensive programming.

Do not:

- catch every exception;
- silently ignore exceptions;
- hide failures;
- add retries everywhere;
- validate impossible states repeatedly.

Add error handling where a real failure boundary exists.

---

# Performance

Avoid obvious inefficiencies.

Watch for:

- repeated filesystem reads;
- duplicate database queries;
- repeated API requests;
- repeated model initialization;
- unnecessary loops;
- unnecessary serialization;
- needless copies of large data;
- loading large datasets when only a subset is required.

Do not perform premature micro-optimization.

---

# Comments

Write comments only when they add useful information.

Good comments explain:

- why something unusual is necessary;
- important constraints;
- non-obvious behavior.

Do not write comments that merely restate the code.

---

# Documentation

Do not create additional documentation unless requested or necessary for the feature.

Update documentation only when behavior, configuration, installation, or public usage changes.

Avoid creating:

- unnecessary design documents;
- duplicate README files;
- implementation journals;
- progress reports.

---

# Testing Strategy

Use the cheapest useful verification first.

Preferred order:

1. syntax/compile check;
2. focused unit test;
3. focused type/lint check;
4. relevant integration test;
5. full test suite only when necessary.

Do not repeatedly run expensive tests when a focused test is sufficient.

Do not claim tests passed unless they were actually executed.

---

# Test Once Rule

After implementing the change:

1. run the most relevant validation;
2. fix failures caused by the implementation;
3. rerun only what is necessary.

Do not repeatedly test unchanged behavior without reason.

---

# Build Commands

Before guessing commands, inspect the project's existing configuration.

Examples include:

```text
package.json
pyproject.toml
requirements.txt
Cargo.toml
go.mod
Makefile
CMakeLists.txt
build.gradle
pom.xml
*.sln
*.csproj
```

Use existing scripts when available.

Do not invent build commands.

---

# Generated and Vendor Files

Avoid reading or editing these unless specifically necessary:

```text
node_modules/
vendor/
dist/
build/
target/
.cache/
.next/
coverage/
__pycache__/
.venv/
venv/
.git/
*.lock
generated/
```

Lock files may be modified automatically when dependencies change, but do not manually rewrite them without reason.

---

# Secrets and Credentials

Never expose or hardcode:

- API keys;
- passwords;
- access tokens;
- private keys;
- credentials;
- authentication cookies.

Use the project's existing environment/configuration system.

Do not print secrets into logs or responses.

---

# Existing Style

Follow the existing codebase.

Match:

- naming conventions;
- formatting;
- directory structure;
- architectural patterns;
- error handling style;
- testing patterns.

Do not impose a new style on an established repository.

---

# Large Files

When working with a large file:

1. search for the relevant function/class/symbol;
2. inspect the surrounding section;
3. inspect dependencies only if required.

Do not load the entire file into context if a smaller section is sufficient.

---

# Large Repositories

For large repositories:

1. identify the likely subsystem;
2. limit exploration to that subsystem;
3. search globally only for exact relevant symbols;
4. avoid broad recursive analysis.

Do not attempt to understand the entire application before making a localized change.

---

# Parallel Work

Only perform independent searches or inspections in parallel when doing so clearly reduces work.

Do not create unnecessary parallel tasks that duplicate repository reading or consume additional context.

---

# Avoid Repetition

Once something has been established, do not repeatedly rediscover or restate it.

Keep a minimal working understanding of:

- relevant files;
- architecture;
- task requirements;
- changes already made.

Do not repeatedly search for the same symbols.

---

# Decision Rule

When multiple approaches work, prefer the one that:

1. modifies fewer files;
2. writes less code;
3. uses existing architecture;
4. introduces fewer dependencies;
5. is easier to test;
6. is easier to understand;
7. has lower regression risk.

---

# Refactoring

Refactor only when:

- required to implement the requested behavior safely;
- existing duplication directly affects the requested change;
- the user explicitly requests refactoring.

Do not perform opportunistic refactoring.

---

# User Intent

Solve the actual requested outcome rather than mechanically following wording that conflicts with the existing project.

If the request can be fulfilled safely using an existing implementation, use it.

Do not expand the request beyond its clear intent.

---

# Autonomous Fixing

If implementation produces a clear error caused by your change:

1. inspect the error;
2. identify the cause;
3. fix it;
4. rerun the focused validation.

Do not stop immediately to ask the user about routine implementation errors that can be resolved from repository context.

---

# Do Not Guess

If something can be determined from the repository, inspect it instead of guessing.

Never invent:

- filenames;
- function names;
- environment variables;
- API endpoints;
- package APIs;
- configuration keys;
- database fields.

Search first.

---

# Change Review

Before finishing, inspect the final changes.

Verify:

- no accidental unrelated edits;
- no debugging output;
- no temporary files;
- no placeholders;
- no duplicate implementation;
- no exposed secrets;
- imports are correct;
- requested functionality is complete.

---

# Completion Criteria

Stop working when:

- the requested behavior is implemented;
- relevant validation succeeds;
- errors introduced by the change are resolved;
- no unnecessary modifications remain.

Do not continue improving unrelated parts of the project after completion.

---

# Final Response

Keep the final response short.

Use:

```text
Changed:
- concise description of changes

Tested:
- commands or validation actually run

Notes:
- only important limitations or decisions
```

Do not provide a long explanation unless requested.

---

# Priority Rules

When making decisions, use this priority:

```text
Correct
>
Complete
>
Reuse existing code
>
Minimal change
>
Minimal context
>
Minimal tokens
>
Fast verification
>
Additional improvements
```

Additional improvements that are not necessary should normally be skipped.

---

# Default Codex Instruction

For every request, behave as though the user appended:

```text
Rules:
Read relevant files first.
Do not read unrelated files.
Reuse existing code.
Write the complete solution.
Make the smallest necessary change.
Run one focused validation.
Fix errors caused by your changes.
Do not over-engineer.
Do not perform unrelated refactoring.
Stop when the task is complete.
```
