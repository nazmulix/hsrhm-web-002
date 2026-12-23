# HSRHM Project Instructions

## Project
Hazrat Shahjalal Rah. Hafizia Madrasah (HSRHM) Official Website.

## Scope
Develop only the official public website and its dedicated Admin Panel/CMS. Do not introduce unrelated management modules.

## Source of Truth
- Read `docs/PROJECT_BLUEPRINT.md` before development.
- Read `legacy/current-public-source.txt` as the reference for the existing website.
- Follow the approved design references in `docs/design-reference/`.
- Use only verified institutional information from `docs/verified-content.md`.
- Never invent facts, statistics, contact details or staff identities.

## Brand Identity
- Primary: #0B748E
- Secondary: #B86B52
- Background: White
- Bengali: Noto Sans Bengali, Hind Siliguri fallback
- English: Inter
- Icons: Lucide React
- Preserve the approved HSRHM logo.

## Architecture
- Frontend: Next.js, React, TypeScript, Tailwind CSS
- Backend: Laravel and PHP
- Database: PostgreSQL
- Media: Cloudinary
- API: Versioned REST API under /api/v1
- Keep frontend, backend, features, components and documentation modular.

Verify dependency compatibility before installation. Follow the approved project blueprint.

## Development Rules
- Never modify the existing live website.
- Never commit secrets or environment credentials.
- Never deploy to production without explicit approval.
- Never merge unfinished work into main.
- Use feature branches and Pull Requests.
- Run relevant tests and production builds.
- Fix errors before reporting completion.
- Do not change approved architecture or branding without approval.
- Do not put the entire application in one file.

## Reporting
Report actual implementation, changed files, tests, errors, branch name and commit SHA. Never claim a task is complete without verification.
