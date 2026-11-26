# Optix feature flow

Use in Copilot agent mode. Fill in the placeholders, then run.

## Task

Add the following feature to this FactoryTalk Optix project:

**Feature:** <describe the feature>

## Flow to follow

1. **Plan (optix-model-architect):** propose model changes (types, aliases, folders, tags) and the split between Studio work, YAML edits and NetLogic.
2. **Ask:** if anything about the intended behavior is ambiguous, ask up to five clarifying questions in one batch before writing code.
3. **Human Studio steps:** list the numbered steps to do in Optix Studio. I will do them and commit before you write code.
4. **Build (optix-netlogic-developer):** write the NetLogic code per AGENTS.md, minimal diff, following existing repo patterns.
5. **Validate:** give me the Emulator validation checklist. I will run it and paste the result plus evidence.
6. **Review (optix-reviewer):** review the diff adversarially before I push.

## Constraints

- Follow AGENTS.md exactly, especially the YAML rules.
- Nothing is done until I confirm the Emulator run is clean.
