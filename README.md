# DSH Starter Skills

A collection of reusable AI Agent Skills. Each skill packages a focused workflow and instructions that an agent can load when a task matches its trigger conditions.

Repository: [shangxishui/dsh-starter-skills](https://github.com/shangxishui/dsh-starter-skills)

## Current Skills

| Skill | Description |
| --- | --- |
| [`idea-to-spec`](skills/idea-to-spec/SKILL.md) | Turns a vague project idea into a small, executable `SPEC.md`. |

### idea-to-spec

`idea-to-spec` helps an agent turn an early, fuzzy project idea into a concrete specification document. It is intended for:

- Starting a new small project.
- Clarifying requirements when the goal is still unclear.
- Writing a `SPEC.md` or a lightweight PRD.

The skill asks up to three key questions when needed, then produces a specification with these sections:

- One-line positioning
- Target users and scenarios
- Core features (no more than three)
- Out of scope
- Assumptions and pending items
- Acceptance criteria
- Technical constraints
- Risks and mitigations
- Milestones (two to four)
- Next steps

Acceptance criteria must include preconditions, steps, and observable expected results. The skill supports UI projects as well as command-line tools, APIs, libraries, and backend services.

## Repository Structure

```text
dsh-starter-skills/
├── README.md
├── LICENSE
└── skills/
    └── idea-to-spec/
        └── SKILL.md
```

## Installation

Clone the repository and enter its directory:

```bash
git clone https://github.com/shangxishui/dsh-starter-skills.git
cd dsh-starter-skills
```

The examples below use `/path/to/dsh-starter-skills` for the Bash source path and `C:\path\to\dsh-starter-skills` for the PowerShell source path. Replace these with the actual path where you cloned the repository.

### DeepSeek Harness (DSH)

Choose the installation scope that fits your setup.

**Project-level: `.agents/skills/`**

Run the following commands from the root directory of the target project.

Bash:

```bash
mkdir -p .agents/skills
cp -r "/path/to/dsh-starter-skills/skills/idea-to-spec" ".agents/skills/"
```

PowerShell:

```powershell
New-Item -ItemType Directory -Force .agents\skills | Out-Null
Copy-Item -Recurse "C:\path\to\dsh-starter-skills\skills\idea-to-spec" ".agents\skills"
```

Expected file location: `.agents/skills/idea-to-spec/SKILL.md`

**User-level: `~/.dsh/skills/`**

This installs the skill into your user directory.

Bash:

```bash
mkdir -p "$HOME/.dsh/skills"
cp -r "/path/to/dsh-starter-skills/skills/idea-to-spec" "$HOME/.dsh/skills/"
```

PowerShell:

```powershell
$skillsDir = Join-Path $HOME '.dsh\skills'
New-Item -ItemType Directory -Force $skillsDir | Out-Null
Copy-Item -Recurse "C:\path\to\dsh-starter-skills\skills\idea-to-spec" $skillsDir
```

Expected file location: `~/.dsh/skills/idea-to-spec/SKILL.md`

For other Agent Skills-compatible tools, copy the `skills/idea-to-spec` directory into the skills directory specified by that tool. Follow the tool's own directory conventions and documentation.

DeepSeek Harness (DSH) is the environment used to develop and review this repository. DSH is not the only possible environment: other Agent Skills-compatible tools may be able to load the skill if they support the `SKILL.md` format and directory layout. Compatibility with other tools has not been verified.

## Usage Example

Ask your agent to use the skill. For example:

```text
Use the idea-to-spec skill to turn the following idea into a SPEC.md:

I want to build a small website for learning vocabulary through short daily quizzes.
Project directory: <path-to-project>
Target users: adult language learners
Constraint: no paid services
```

If you do not provide a project directory, the agent should ask you to confirm the working directory before writing. If `SPEC.md` already exists, the agent should ask before overwriting it or save to a path you specify. When file writing is not supported or not authorized, the complete specification is returned in the conversation instead.

The resulting `SPEC.md` is a planning document for the next step of work. It is meant to be reviewed and confirmed before implementation begins.

## Limitations

- The skill only produces a specification document. It does not write implementation code.
- Writing `SPEC.md` requires user authorization. The skill must not write or modify files without permission.
- The skill may make assumptions when information is missing; those assumptions must be listed in the "Assumptions and pending items" section and confirmed by the user.
- Compatibility with Agent Skills platforms other than DSH has not been verified.

## Contributing

Contributions are welcome. Please open an [issue](https://github.com/shangxishui/dsh-starter-skills/issues) to discuss a new skill or a change before submitting a pull request.

- Repository: [shangxishui/dsh-starter-skills](https://github.com/shangxishui/dsh-starter-skills)
- Issues: [shangxishui/dsh-starter-skills/issues](https://github.com/shangxishui/dsh-starter-skills/issues)

When contributing a skill:

- Keep one skill per directory under `skills/<skill-name>/`.
- Provide a `SKILL.md` with a clear `name` and `description` in the YAML frontmatter.
- Describe when the skill should be used, its workflow, and its limitations.
- Do not include secrets, tokens, passwords, personal data, or machine-specific paths.
- Update this README when adding or changing a skill.
- Ensure contributions can be distributed under the repository's MIT License.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

Copyright (c) 2026 w183-a11y
