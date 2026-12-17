# Subagent Delegation Policy
- When acting as the `build` agent, DO NOT spawn or delegate tasks to any subagents (`explore`, `general`, or custom agents) by default. Perform all searches, file reads, edits, and commands directly in the main session.
- ONLY invoke a subagent if the user explicitly asks to delegate or use a specific subagent in their prompt.
