# The Security Reviewer Agent

> Run a Gameface-specific security review of UI code, host integration and build configuration with the security-reviewer agent from the Gameface MCP repository: installing it, running a review, reading the report and re-checking findings.

> Documentation index: https://guide.coherent-labs.com/llms.txt lists every page of this documentation as Markdown; the full text is in https://guide.coherent-labs.com/llms-full.txt.

Source: https://guide.coherent-labs.com/polishing/security/security-reviewer-agent/

The `security-reviewer` agent runs the review described in Securing Your UI for you. This article covers installing it, running a review, reading its report and re-checking findings after a fix.

## What the Agent Does

The [Gameface MCP](https://github.com/CoherentLabs/Gameface-MCP#agents) repository includes a `security-reviewer` agent that can assist with this review. It reads UI code, the C++ host code around it and build configuration, and checks them against the patterns in Securing Your UI. It reports findings without modifying files.

The agent only reads code, so it does not require the Gameface Player. It uses the Gameface MCP server’s documentation search when available, and can work without it.

## Installing the Agent

Copy your client’s folder from the Gameface MCP repository into the same place in your project, then start a new session.

Client | Folder
Claude Code | `.claude/agents/`
VS Code (GitHub Copilot) | `.github/agents/`
Cursor | `.cursor/agents/`
Codex | `.codex/agents/`
Gemini CLI | `.gemini/agents/`

## Running a Review

Provide the files or folders to review, and include the host code when available:

```text
use security-reviewer to audit src/chat/ and host/ResourceHandler.cpp
```

Add context if it may not be obvious from the code alone: where the screen’s data originates and whether mods or user content load into its View. This helps the agent make accurate assessments. Without it, the agent will infer the context and state its assumptions in the report.

The agent analyzes the code flow itself. Comments about data sources are helpful for understanding but do not substitute for the actual code patterns.

## Reading the Report

The report is organized into three sections:

1. **Findings**, ordered by severity. Each includes an ID (`S1`, `S2`…), severity level, area, `file:line` reference, an explanation of the pattern and the recommended approach to address it.
2. **Needs host or server check.** Protections that the reviewed code depends on but that exist outside the reviewed files, such as an `OnNavigateTo` allow-list or server-side validation. These are worth discussing with your engine or backend team.
3. **Checked and fine.** The patterns that could be problematic but were found to be safe in this code, so you have visibility into what was covered.

Severity follows the impact in Gameface:

Severity | Meaning
`critical` | Code execution with bridge access, money or account loss, or significant impact from remote or player-supplied content
`high` | Data or secret exposure, a bypassed purchase or permission check, or significant impact from player content
`medium` | Exploitable only together with another issue or a mod
`low` | Additional hardening measures

After addressing findings, start the prompt with a `Re-check:` line listing the IDs. The agent will verify those findings first, then look for any regressions in the same files:

```text
Re-check: S1, S3
use security-reviewer to audit src/chat/
```
