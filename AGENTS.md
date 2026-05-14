# WPAC Pack Agent Guide

## Project Context

WPAC Pack is a planned SaaS application for managing the finances of UK charities. The product should help charity finance teams, trustees, treasurers, and administrators understand their financial position, connect bank accounts, organize transactions, and produce reliable reporting for governance and compliance.

The project is early-stage. Treat this repository as the foundation for the product, not a throwaway prototype. Favor clear architecture, maintainable patterns, and decisions that will scale into a production SaaS app.

## Product Goal

Build a Next.js SaaS app for UK charity finance management.

The core product direction is:

- Connect UK charity bank accounts through TrueLayer.
- Store and organize transactions in a Neon serverless Postgres database.
- Use Drizzle as the database ORM and migration layer.
- Provide secure authentication and organization/account access using BetterAuth.
- Build the app UI with Tailwind CSS and ShadCN UI components.
- Deploy through Vercel, using Vercel-compatible serverless patterns.

## Target Users

The app should be designed for UK charity operators, including:

- Treasurers and finance officers who manage accounts day to day.
- Trustees who need clear oversight and confidence in financial reporting.
- Administrators who reconcile transactions, classify income and expenditure, and prepare reports.
- Small and medium charities that may not have a dedicated finance team.

Prioritize clarity, trust, and low-friction workflows. The experience should feel professional and calm rather than flashy.

## Core Domain Concepts

Expected concepts include:

- Charities or organizations as the primary tenant.
- Members, roles, and permissions within each organization.
- Bank connections via TrueLayer.
- Bank accounts and balances.
- Imported transactions.
- Transaction categorization.
- Funds, restricted funds, unrestricted funds, and designated funds.
- Income, expenditure, transfers, and adjustments.
- Reconciliation and review states.
- Reporting for trustees, management accounts, and statutory preparation.

When adding domain models, use UK charity finance language where possible. Avoid generic personal-finance assumptions.

## Technical Stack

Use the following stack unless the user explicitly changes direction:

- Framework: Next.js
- Language: TypeScript
- Styling: Tailwind CSS
- Components: ShadCN UI
- Authentication: BetterAuth
- Bank connections: TrueLayer
- Database: Neon serverless Postgres
- ORM and migrations: Drizzle
- Hosting: Vercel

Prefer server components, server actions, route handlers, and Vercel-friendly serverless design where they fit the problem.

## Engineering Principles

- Keep implementation choices aligned with a real production SaaS product.
- Prefer boring, explicit, type-safe code over clever abstractions.
- Model tenancy, authorization, and data ownership carefully from the start.
- Treat finance data as sensitive. Avoid logging secrets, access tokens, bank data, or personally identifying information.
- Keep UI flows accessible, responsive, and efficient for repeated operational use.
- Do not introduce a new major dependency without a clear reason.
- Use existing project patterns once they exist, even if they differ from personal preference.

## UI Direction

The product should feel like a focused finance operations tool:

- Dense enough for real work, but not cluttered.
- Calm, legible, and trustworthy.
- Built around dashboards, tables, filters, transaction review, reconciliation, and reporting workflows.
- Avoid marketing-site patterns inside the application shell.
- Use ShadCN components and Tailwind utilities consistently.

## Security And Compliance Notes

This app will handle charity finance data and bank connection data. Future implementation should account for:

- Organization-level isolation.
- Role-based access control.
- Secure handling of TrueLayer tokens and refresh flows.
- Audit trails for financial changes.
- Clear user consent around bank connections.
- Data minimization and careful retention choices.

Do not hard-code secrets. Use environment variables and document required variables when adding integrations.

## Development Notes For Agents

- Before editing, inspect the existing code and follow established conventions.
- Keep changes scoped to the user request.
- Add tests where the behavior is important or likely to regress.
- Update documentation when adding setup requirements, environment variables, or architectural decisions.
- If a choice affects product direction, explain the tradeoff briefly rather than burying it in code.

