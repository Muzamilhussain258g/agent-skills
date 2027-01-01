# Agent Skills

Reusable Markdown instructions for AI agents. Pick a skill, give it to your agent alongside a project, and describe the outcome you want. Anyone can read, download or clone this public collection without signing in.

**[Start with authentication and authorization](skills/backend/auth-blueprint/SKILL.md)** | [Usage guide](#use-a-skill-in-your-project) | [Add a skill](#add-a-skill)

## Skill catalog

| Category | Available skills | What belongs here |
| --- | --- | --- |
| [Backend](skills/backend/) | [Authentication and authorization](skills/backend/auth-blueprint/SKILL.md) | Accounts, sessions, roles and data access |
| [Design](skills/design/) | Planned | Layouts, design systems, typography and accessibility |
| [Frontend](skills/frontend/) | Planned | Components, interactions and client state |
| [Testing](skills/testing/) | Planned | Test plans, automation and regression checks |
| [DevOps](skills/devops/) | Planned | Build pipelines, deployments and monitoring |
| [Documentation](skills/documentation/) | Planned | API guides, onboarding and technical writing |

## How a skill gives the agent context

A skill records decisions you would otherwise repeat in every prompt. The agent reads the skill for the workflow and checks, inspects your project for implementation details, and uses your prompt to decide the scope.

For example, if you ask for an address editor, the authentication skill tells the agent to derive the owner from the signed-in account, restrict updates to that owner's records, and test that another account cannot edit them. Your project supplies the actual routes, data model and test tools.

The file only provides instructions. Your agent needs access to the project to inspect or change it. A link works only if the agent can open it. For agents without web access, attach the file or use a local copy.

## Use a skill in your project

### Option 1 - Attach a single file

1. Open [auth-blueprint/SKILL.md](skills/backend/auth-blueprint/SKILL.md) and download the raw file or copy its contents.
2. Open your application in your coding agent. Attach the file or paste its contents into the conversation.
3. Give the agent a task. For a new backend, try this prompt.

> Read the attached SKILL.md and inspect this project's existing stack and conventions. Implement the full authentication and authorization blueprint. Reuse existing dependencies where suitable. Include migrations, configuration examples without secrets, and tests. Run the checks and summarize the access rules, setup steps and anything you could not verify.

### Option 2 - Keep a local library

Run this once from the directory containing your projects.

~~~sh
git clone https://github.com/Muzamilhussain258g/agent-skills.git
~~~

Keep the library alongside your application. To copy one skill into a project, run the command for your shell from the **application root**. The examples assume both folders share a parent directory. Check for an existing local copy before replacing it.

**PowerShell**

~~~powershell
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item -Recurse ../agent-skills/skills/backend/auth-blueprint .agents/skills/
~~~

**macOS or Linux**

~~~sh
mkdir -p .agents/skills
cp -R ../agent-skills/skills/backend/auth-blueprint .agents/skills/
~~~

Point the agent directly to the file. Automatic skill discovery varies by tool. For a focused change in an existing project, try this prompt.

> Read .agents/skills/auth-blueprint/SKILL.md. Apply only the ownership rules to the address endpoints. Keep the existing login flow and API responses. Add tests with two accounts proving that one cannot read, edit or delete the other's addresses. Run the relevant tests and report the results.

To refresh the library, run `git pull --ff-only` inside the cloned agent-skills folder. Review changes before updating copies in projects. Copied files do not update automatically.

## What the authentication blueprint covers

- Sign-up, sign-in, sign-out, session renewal, current profile, profile editing and password changes.
- Public, optional, authenticated, role-restricted and owner-scoped access.
- Credential storage, session expiry, revocation, error handling and tests for denied access.

The blueprint draws on a NestJS commerce backend and adapts to other stacks. It explains which defaults differ from the original implementation. Review security-sensitive changes and test them in your environment before deployment.

## Add a skill

1. Choose a category or create one under `skills/`. Use a short lowercase name with hyphens.
2. Create `skills/<category>/<skill-name>/SKILL.md`. Keep the folder name and the skill name identical. Use a unique skill name across categories.
3. Start with the example below. Describe when to use it, what to inspect, what to do and how to verify the result. Keep examples free of credentials, customer data and private project details.
4. Try the skill on a representative task. Update the category README and the catalog above with relative links. Commit and push the changes or propose them in a pull request.

Example template for a future design skill:

~~~markdown
---
name: layout-review
description: Review an existing page for layout and accessibility issues.
---

# Layout review

Inspect the target page and its design conventions. Check narrow and wide
screens, keyboard navigation and text overflow. Report each finding with
reproduction steps and a suggested fix. List any checks you could not run.
~~~
