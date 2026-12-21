# AGENTS

Guidance for AI coding agents working in this repository.

## Project
Mock NestJS API that emulates Proofpoint's Secure Email Relay (SER) `send` endpoint and delivers messages over SMTP (Nodemailer + MailHog) for local development and testing.

## Tooling
- Package manager: **npm** (`packageManager: npm@11.21.3`).
- Install: `npm ci`
- Lint: `npm run lint`
- Build: `npm run build`
- Run locally: `npm run dev` (starts MailHog via docker compose, then the mock API)

## Commit messages
Use Conventional Commits / semantic-commit style: prefix every commit message with a type, e.g. `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
