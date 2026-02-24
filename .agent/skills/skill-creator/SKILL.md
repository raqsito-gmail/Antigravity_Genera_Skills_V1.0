---
name: skill-creator
description: Handles the creation of new Antigravity skills. Use this skill when the user asks to create, modify, or document a new agent skill.
---

# Skill Creator Skill

This skill allows the agent to create and configure other skills according to the official Antigravity documentation guidelines.

## Process for creating a new skill

When a user requests the creation of a new skill, follow these steps:

1. **Understand the Requirements**: Clarify the specific purpose, triggers, and expected outcomes of the new skill.
2. **Create the Directory**: Create a new subdirectory for the skill within `.agent/skills/`. The directory name should be lowercase and use hyphens (e.g., `my-new-skill`).
3. **Create SKILL.md**: Create a `SKILL.md` file within the new directory.
4. **Define YAML Frontmatter**: The `SKILL.md` file MUST start with the following YAML frontmatter:
   ```yaml
   ---
   name: [unique-skill-name]
   description: [A concise but thorough explanation of what the skill does and when the agent should use it. This is critical for activation.]
   ---
   ```
5. **Write Instructions**: Below the frontmatter, write the detailed instructions for the agent. Use Markdown formatting.
   - **Keep it Focused**: Ensure the skill handles one specific, well-defined task.
   - **Include Decision Trees**: For complex workflows, use "If/Then" logic or decision trees.
   - **Provide Examples**: If applicable, include examples of how the skill should be executed.
6. **Optional Directories**: If the skill requires scripts, examples, or static resources, create the following subdirectories and populate them:
   - `scripts/`: For standalone helper scripts (Python, Bash, JS, etc.). Note: Instruct the agent to use `--help` or the CLI interface rather than reading the script source code.
   - `examples/`: For reference implementations or usage patterns.
   - `resources/`: For templates, static assets, or additional file dependencies.

## Best Practices

- The `description` in the YAML frontmatter is the primary trigger. Make it descriptive so the agent knows exactly when to use it.
- Keep the `SKILL.md` concise but comprehensive enough for the agent to execute autonomously.
- If creating helper scripts, make them modular and document their CLI usage.
