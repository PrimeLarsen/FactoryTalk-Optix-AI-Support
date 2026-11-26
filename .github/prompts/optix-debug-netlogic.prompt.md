# Debug a NetLogic issue

Use in Copilot agent mode. Fill in what you know.

## Problem

**NetLogic file:** <path to .cs file>
**What goes wrong:** <symptom, e.g. "button does nothing", "value never updates">
**Log panel output:** <paste errors from the Emulator Output / Output tab>

## Flow to follow

1. Read the NetLogic file and any related objects it accesses.
2. Form one hypothesis at a time and state it before proposing a fix.
3. Propose the minimal fix that addresses the root cause, not the symptom.
4. List how to reproduce and verify on the Emulator, step by step.
5. If the root cause is in the model (bindings, aliases, types), stop and give Studio instructions instead of a code fix.

## Constraints

- Follow AGENTS.md. Never rewrite YAML. Keep the diff minimal.
