# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a documentation repository that collects and archives system prompts from AI models and tools across different vendors. The primary value is preserving the exact, unedited system prompts as they exist in production.

**Key principle**: System prompts must be stored raw and unmodified—no summaries, paraphrasing, or interpretation. This preserves authenticity and enables accurate analysis.

## Directory Structure

The repository is organized by vendor/company:

- **Anthropic/** — Claude models, Claude Code, Claude Design, and related integrations
- **OpenAI/** — ChatGPT, GPT models, o-series, Codex variants
- **Google/** — Gemini models, Antigravity CLI, Jules
- **xAI/** — Grok models (Build, Expert, numbered versions)
- **Perplexity/** — Perplexity Computer, Comet, Voice Assistant
- **Microsoft/** — Copilot (GitHub, VS Code, CLI, macOS app, Word), Copilot integrations
- **Cursor/** — Cursor editor integration
- **Meta/** — Meta AI
- **Mistral/** — Le Chat
- **Notion/** — Notion AI
- **Qwen/** — Qwen models
- **Misc/** — Docker Gordon, ElevenLabs, Raycast, Brave Search, Character AI, and other tools

Many vendors have subdirectories:
- `Official/` — Prompts published by the vendor at release time (timestamped, not updated)
- `Codex/` — Personality variants (friendly, pragmatic, etc.) or specialized CLI prompts
- `Claude Code/` — Claude Code-specific prompts and tools (Glob, Grep, deferred tools documentation)
- `API/` — API-specific variants with different reasoning effort levels or parameters
- `raw/` — Raw, unparsed versions without formatting
- `old/` — Archived older model versions

The README.md contains a "Recently Updated" table and comprehensive index of all documented prompts.

## File Naming Conventions

- **Model-based**: `gpt-5.5.md`, `claude-opus-4.8.md`, `gemini-3.5-flash.md`
- **Product/integration-based**: `copilot-cli.md`, `claude-in-chrome.md`, `github-copilot.md`
- **Variant-based**: `gpt-5.5-thinking.md`, `gpt-5.1-friendly.md`, `claude-fable-5.md`
- **Hyphenated lowercase**: Use hyphens to separate words, not underscores or camelCase

When files differ by parameter or context, encode that in the name:
- `claude-opus-4.6.md` (web version)
- `claude-opus-4.6-no-tools.md` (no tools)
- `claude-design.md` (Design integration)

## Adding or Updating a Prompt

1. **Identify the correct folder** using the vendor list above. If unsure, ask or use Misc.

2. **Create or update the `.md` file** with a descriptive name following conventions.

3. **Paste the raw prompt as-is**. Do not edit, summarize, or paraphrase. Preserve:
   - Exact wording and formatting
   - Line breaks and indentation
   - Special characters and code blocks
   - All sections and instructions

4. **Update README.md** if this is a new prompt or significant update:
   - Add to the "Recently Updated" table at the top with today's date
   - Add to the appropriate model/product section
   - Use the same file path and descriptive label

5. **Commit with a clear message**:
   - `Add Claude Opus 4.8 system prompt`
   - `Update GPT-5.5 Codex with new personality variants`
   - Follow the pattern: `Add/Update/Fix [Model/Product] [brief description]`

6. **Open a PR** with a description of what was added or changed.

## Common Tasks

**Search for a specific model or vendor's prompt:**
```bash
# Find all Claude prompts
find . -path "*/Anthropic/*.md" -type f | sort

# Find a specific prompt
grep -r "GPT-5.5" README.md

# Search for a keyword within prompts
grep -r "token limit" Anthropic/ | head
```

**Check what's in a recent update:**
Use the "Recently Updated" table in README.md to find the latest additions.

**Compare prompts across versions:**
Use a diff tool (Diffchecker, Visual Studio Code diff) to understand what changed between model versions. Many versions are tracked side-by-side for comparison.

## Format and Content

- All prompts are stored as `.md` (Markdown) files
- Files contain the raw system prompt text with minimal formatting
- Include any metadata (date discovered, model version) in a comment block or separate header if available
- Do not add interpretation, analysis, or editorial comments to the prompt itself

## Branches and PRs

- Work on a feature branch for your changes
- Title PRs clearly: "Add [Model] system prompt" or "Update [Vendor] prompts"
- Provide context in the PR description (e.g., "Captured on June 26, 2026 from GPT-5.5 API")
- Reference any relevant issues or discussions

## Troubleshooting

**Duplicate file names:** If a file already exists, check if it's an older version. Update the existing file or create a timestamped variant (e.g., `claude-opus-4.7.md` vs `claude-opus-4.8.md`).

**Unsure about categorization:** Check the README index and similar prompts. When in doubt, use Misc or ask in a PR comment.

**Raw vs. formatted:** Always preserve raw formatting. If a prompt includes code blocks or special formatting, keep it exactly as provided.
