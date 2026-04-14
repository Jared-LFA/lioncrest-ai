# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Lioncrest AI is a website, tools, and resources platform focused on practical AI training for everyday people and professionals.

## Repository State

This repository is in its initial setup phase. No application code, framework, or build system has been committed yet. The `.gitignore` is configured for a JavaScript/Node.js ecosystem and anticipates frameworks such as Next.js, Nuxt.js, SvelteKit, Vite, Firebase, and Serverless deployments.

**Update this file** as the tech stack and project structure are established.

## Development Branch

Active development happens on feature branches. The branch naming convention observed is `claude/[description]-[ID]` (e.g., `claude/add-claude-documentation-SF048`). Push to `origin` using:

```
git push -u origin <branch-name>
```

## What to Add When the Stack Is Chosen

Once a framework and build system are in place, update this file with:

- **Build/dev commands** (`npm run dev`, `npm run build`, etc.)
- **Test commands**, including how to run a single test file
- **Lint/format commands**
- **Environment setup** (required `.env` variables, `.env.example` reference)
- **Architecture overview** (routing, data layer, API structure, key modules)
- **Deployment targets** (Firebase, Serverless, etc.)
