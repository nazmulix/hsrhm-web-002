# HSRHM Official Website — Master Project Blueprint

**Project:** Hazrat Shahjalal Rah. Hafizia Madrasah (HSRHM)  
**Repository:** `nazmulix/hsrhm-web-002`  
**Document:** Master Development Specification  
**Status:** Approved Planning Baseline  
**Scope:** Official Public Website and Dedicated Admin Panel/CMS

---

## 1. Project Overview

Develop a modern, professional, secure, responsive and database-driven official website for Hazrat Shahjalal Rah. Hafizia Madrasah (HSRHM), located in Alinagar, Sylhet, Bangladesh.

The project consists of two connected applications:

1. Public Institutional Website.
2. Dedicated Administrative Panel / CMS.

The public website must provide accurate institutional information, educational activities, announcements, news, teachers' profiles, photographs and contact information.

The Admin Panel must allow authorized institutional administrators to manage website content without directly editing source code.

### Primary Objectives

- Establish a professional institutional digital identity.
- Deliver a modern, minimal and accessible user experience.
- Support Bengali and English.
- Provide database-driven content management.
- Ensure mobile-first responsive design.
- Implement secure authentication and authorization.
- Improve search engine visibility.
- Maintain performance and reliability.
- Support future expansion without unnecessary complexity.

### Project Scope Restrictions

This project covers only the official public website and its dedicated Admin Panel/CMS.

Do not introduce unrelated management systems, student management modules, accounting modules or other ERP functionality.

---

## 2. Source of Truth and Existing Website Preservation

The existing HSRHM website source code is a mandatory reference.

Reference location:

`legacy/current-public-source.txt`

Before modifying or recreating any existing feature:

1. Read and inspect the existing source.
2. Identify the original functionality.
3. Understand its content and interaction behaviour.
4. Preserve verified and approved features.
5. Improve implementation using the new architecture.

The existing source is a reference, not a restriction against improving the design or implementation.

### Existing Features to Preserve

- Institutional logo and identity.
- Sticky navigation.
- Bengali and English language options.
- Homepage hero section.
- Institutional introduction.
- Educational activities.
- Teachers section.
- Founder tribute.
- Notice section.
- Photo gallery.
- Gallery lightbox.
- Contact information.
- Google Maps.
- Contact form.
- Footer.
- Back-to-top interaction.

Do not assume hardcoded statistics, contact details, teacher information or other institutional claims are verified.

---

## 3. Approved Design Direction

### 3.1 Design Reference

Use the approved visual reference files in:

`docs/design-reference/`

Reference files:

- `homepage-fullpage.png`
- `footer-reference.png`
- `logo-reference.png`

The mockups establish visual direction, layout, hierarchy and responsive presentation.

They are not a source of verified institutional information.

Do not reproduce incorrect AI-generated text, fabricated statistics, fake teachers or invented institutional details from mockups.

### 3.2 Visual Style

Design direction:

**Modern Institutional + Islamic Educational + Minimal Editorial Design**

The website should look:

- Modern.
- Elegant.
- Professional.
- Minimal.
- Trustworthy.
- Clean.
- Well-organized.
- Visually consistent.

Avoid excessive gradients, unnecessary glassmorphism, excessive animations, oversized decorative elements and inconsistent card styles.

### 3.3 Brand Colors

| Purpose | Color |
|---|---|
| Primary | `#0B748E` |
| Secondary | `#B86B52` |
| Main Background | `#FFFFFF` |
| Soft Background | `#F8FAFC` |
| Main Text | `#0F172A` |
| Muted Text | `#64748B` |

Use the primary teal for important brand elements, navigation, primary buttons and links.

Use terracotta as a controlled accent for highlights, secondary actions and decorative details.

Maintain sufficient text contrast. Do not use low-contrast white text on the secondary color for small text.

### 3.4 Typography

| Language | Font |
|---|---|
| Bengali Primary | Noto Sans Bengali |
| Bengali Fallback | Hind Siliguri |
| English | Inter |

Use consistent typography scales, line heights, font weights and spacing.

Load fonts efficiently through Next.js font optimization.

### 3.5 Logo

Use the approved HSRHM logo.

Do not redesign, replace, distort or generate a new logo.

Maintain correct proportions, clear space and appropriate visibility across desktop and mobile layouts.

### 3.6 Header

The header should include:

- Approved logo.
- Institution name.
- Main navigation.
- Bengali/English switcher.
- Search functionality if appropriate.
- Mobile navigation drawer.

The desktop header must be compact and elegant.

The mobile header must remain simple, accessible and touch-friendly.

### 3.7 Hero Section

The homepage hero should use:

- Minimal background.
- Strong typography.
- Clear institutional headline.
- Short supporting description.
- One or two meaningful calls to action.
- Carefully selected authentic institutional imagery.

Avoid overcrowding the hero with unnecessary elements.

Typography and institutional identity should remain the primary focus.

### 3.8 Footer

Develop a premium, minimal and fully responsive footer.

Desktop layout:

- Institutional logo and short description.
- Important navigation links.
- Educational information links.
- Contact information.
- Social media links.
- Copyright and legal links.

Mobile layout:

- Stacked, well-spaced sections.
- Readable typography.
- Properly sized touch targets.
- Optional accessible accordion for link groups.
- Clear contact actions.
- Compact branding.

The footer must not become unnecessarily tall or visually crowded.

---

## 4. Technical Architecture

Use a modular monorepo architecture.

### Frontend

- Next.js App Router.
- React.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- Radix UI.
- Lucide React.

### Backend

- PHP.
- Laravel.
- Laravel Sanctum.
- Laravel Fortify.
- Spatie Laravel Permission.
- Eloquent ORM.

### Database

- PostgreSQL.

### Media Storage

- Cloudinary.

### Development Tools

- Git.
- GitHub.
- pnpm.
- Composer.
- Node.js LTS.
- TypeScript.
- ESLint.
- Prettier.
- Laravel Pint.

### Testing

- Vitest.
- React Testing Library.
- Playwright.
- Pest.
- Larastan.

### Hosting

| Application | Hosting |
|---|---|
| Next.js | Vercel |
| Laravel API | PHP-compatible hosting |
| PostgreSQL | Managed PostgreSQL |
| Images and Media | Cloudinary |
| Source Code | GitHub |
| CI/CD | GitHub Actions |

### Version Compatibility Rule

Do not blindly install or assume package versions.

Before implementation:

1. Verify current stable releases.
2. Check framework compatibility.
3. Check PHP and Node.js requirements.
4. Verify package compatibility.
5. Run production build and type checks.
6. Lock the verified dependency versions.

The final installed versions must be recorded in the lockfiles.

Do not change the approved architecture without documenting the reason and obtaining approval.

---

## 5. Repository Structure

Use the following modular structure:

```text
hsrhm-web-002/
│
├── README.md
├── CLAUDE.md
├── .gitignore
├── .editorconfig
├── .env.example
│
├── legacy/
│   └── current-public-source.txt
│
├── docs/
│   ├── PROJECT_BLUEPRINT.md
│   ├── verified-content.md
│   ├── architecture/
│   ├── design-system/
│   ├── database/
│   ├── api/
│   ├── security/
│   ├── testing/
│   ├── deployment/
│   └── design-reference/
│
├── apps/
│   ├── web/
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   │   ├── ui/
│   │   │   │   ├── public/
│   │   │   │   ├── admin/
│   │   │   │   └── shared/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── services/
│   │   │   ├── types/
│   │   │   └── styles/
│   │   └── tests/
│   │
│   └── api/
│       ├── app/
│       │   ├── Models/
│       │   ├── Http/
│       │   ├── Policies/
│       │   ├── Services/
│       │   ├── Jobs/
│       │   └── Notifications/
│       ├── database/
│       ├── routes/
│       ├── tests/
│       └── config/
│
└── .github/
    └── workflows/
```

Do not place the entire application inside a single HTML, JavaScript or PHP file.

Use feature-based modular organization and reusable components.

---

## 6. Public Website Information Architecture

### Bengali Routes

| Route | Page |
|---|---|
| `/` | Homepage |
| `/about` | About Institution |
| `/history` | Institutional History |
| `/academic` | Education and Activities |
| `/teachers` | Teachers |
| `/notices` | Notices |
| `/news` | News and Updates |
| `/gallery` | Photo Gallery |
| `/contact` | Contact |
| `/privacy` | Privacy Policy |

### English Routes

| Route | Page |
|---|---|
| `/en` | Homepage |
| `/en/about` | About |
| `/en/history` | History |
| `/en/academic` | Academic |
| `/en/teachers` | Teachers |
| `/en/notices` | Notices |
| `/en/news` | News |
| `/en/gallery` | Gallery |
| `/en/contact` | Contact |
| `/en/privacy` | Privacy |

Use a consistent multilingual architecture with proper localized metadata and alternate language links.

### Homepage Sections

1. Header and Navigation.
2. Hero Section.
3. Verified Institutional Statistics.
4. About Institution.
5. Institutional History Preview.
6. Education and Activities.
7. Teachers Preview.
8. Founder Tribute.
9. Latest Notices.
10. Latest News.
11. Photo Gallery Preview.
12. Contact Information.
13. Footer.

The order may be refined through visual testing without changing the overall institutional content requirements.

---

## 7. Dedicated Admin Panel / CMS

Admin URL:

`/admin`

The Admin Panel must use a separate application layout and navigation system.

### Admin Modules

| Module | Responsibilities |
|---|---|
| Dashboard | Overview and recent activities |
| Pages | Institutional page management |
| Notices | Notice creation and publication |
| News | News and updates |
| Teachers | Teacher profiles |
| Gallery | Albums and photographs |
| Media Library | Image and document management |
| Contact Messages | Visitor messages |
| Users | Admin account management |
| Roles & Permissions | Access control |
| Website Settings | Branding and website settings |
| Activity Logs | Administrative audit history |

### Content Workflow

```text
Draft
  ↓
Review
  ↓
Scheduled (Optional)
  ↓
Published
  ↓
Archived
```

### User Roles

| Role | Access |
|---|---|
| Super Admin | Full administrative access |
| Publisher | Review and publish content |
| Editor | Create and edit assigned content |
| Viewer | Read-only access |

Permissions must be enforced by the backend, not only by hiding frontend buttons.

---

## 8. Backend and Database Requirements

The backend must expose a versioned REST API.

API prefix:

`/api/v1`

### Public API Examples

```text
/api/v1/public/pages
/api/v1/public/notices
/api/v1/public/news
/api/v1/public/teachers
/api/v1/public/gallery
/api/v1/public/contact
```

### Admin API Examples

```text
/api/v1/admin/pages
/api/v1/admin/notices
/api/v1/admin/news
/api/v1/admin/teachers
/api/v1/admin/gallery
/api/v1/admin/media
/api/v1/admin/users
/api/v1/admin/settings
```

### Initial Database Entities

- users
- roles
- permissions
- pages
- page_translations
- notices
- notice_translations
- news_posts
- news_translations
- teachers
- teacher_translations
- gallery_albums
- media_assets
- contact_messages
- site_settings
- activity_logs

Use appropriate primary keys, foreign keys, indexes, timestamps and relationships.

Do not store image binaries directly in PostgreSQL.

Store media metadata and storage references.

Use database migrations and seeders.

Do not seed invented institutional information.

---

## 9. Media Management

Use Cloudinary for image and media delivery.

### Media Categories

```text
HSRHM/
├── brand/
├── institution/
├── people/
├── gallery/
├── news/
└── notices/
```

### Media Metadata

Each media asset should support:

- Title.
- Description.
- Alt text.
- Media URL.
- File type.
- File size.
- Image dimensions.
- Upload date.
- Uploaded by.
- Associated content.
- Publication status.

Validate all uploaded files on the server.

Use secure upload authorization.

Do not expose Cloudinary API secrets in frontend code.

Use optimized responsive image delivery.

---

## 10. Authentication and Security

Security is a mandatory requirement.

### Authentication

- Laravel Sanctum.
- Laravel Fortify where appropriate.
- Secure session cookies.
- CSRF protection.
- Login rate limiting.
- Password reset.
- Two-factor authentication.
- Secure logout.
- Session expiration.

Do not store sensitive authentication tokens in browser localStorage.

### Authorization

- Backend role and permission checks.
- Laravel Policies and Gates.
- Least-privilege access.
- Protected administrative endpoints.

### Application Security

Protect against:

- XSS.
- SQL Injection.
- CSRF.
- Brute-force login attempts.
- Unauthorized access.
- Insecure file uploads.
- API abuse.
- Session hijacking.

Use secure HTTP headers and an appropriate Content Security Policy.

Validate and sanitize rich-text content.

Keep all production credentials outside GitHub.

Use `.env.example` with placeholders only.

### Privacy

- Collect only necessary personal information.
- Restrict contact-message access.
- Do not publish private student information.
- Obtain appropriate permission before publishing identifiable photographs.
- Define data retention and deletion procedures.

Follow OWASP ASVS as a security verification reference.

---

## 11. SEO Requirements

Every public page should support:

- Unique page title.
- Meta description.
- Canonical URL.
- Open Graph metadata.
- Social sharing image.
- Correct heading hierarchy.
- Descriptive URLs.
- Breadcrumb navigation where appropriate.
- XML sitemap.
- Robots rules.
- Structured data where applicable.

### Multilingual SEO

Implement:

- Bengali default language.
- English localized routes.
- Appropriate hreflang links.
- Correct canonical URLs.
- Localized metadata.

Only use verified institutional information in structured data.

---

## 12. Performance and Accessibility

### Performance

Use:

- Next.js Server Components where appropriate.
- Optimized images.
- Responsive image sizes.
- Lazy loading.
- Font optimization.
- Code splitting.
- Efficient caching.
- Database indexes.
- API response optimization.

### Core Web Vitals Targets

| Metric | Target |
|---|---|
| LCP | ≤ 2.5 seconds |
| INP | < 200 milliseconds |
| CLS | < 0.1 |

### Accessibility

Target WCAG 2.2 AA.

Requirements:

- Semantic HTML.
- Keyboard navigation.
- Visible focus indicators.
- Accessible labels.
- Appropriate image alt text.
- Sufficient color contrast.
- Screen-reader support.
- Accessible dialogs and menus.
- Reduced-motion support.
- Responsive text sizing.

---

## 13. Responsive Design Requirements

Test the complete website across:

- 360px mobile.
- 390px mobile.
- 430px mobile.
- 768px tablet.
- 1024px tablet/desktop.
- 1280px desktop.
- 1440px desktop.
- 1600px wide desktop.

The design must adapt naturally to intermediate widths.

Do not build desktop-only layouts and attempt to shrink them for mobile.

Mobile and desktop must both receive deliberate layout decisions.

---

## 14. Development Batches

Development will follow six major batches.

### Batch 01 — Foundation and Specification

Tasks:

- Existing source audit.
- Design reference review.
- Brand system documentation.
- Architecture specification.
- Route planning.
- Database planning.
- API planning.
- Security requirements.
- Development documentation.

Acceptance:

- Architecture documented.
- Design system documented.
- Existing website reference preserved.
- No unverified institutional content.

### Batch 02 — Project Setup

Tasks:

- Monorepo setup.
- Next.js application setup.
- Laravel API setup.
- PostgreSQL configuration.
- Tailwind and UI setup.
- Fonts and icons.
- Brand tokens.
- Reusable components.
- Public layout.
- Admin layout.
- CI foundation.

Acceptance:

- Frontend builds successfully.
- Backend boots successfully.
- Database connection verified.
- Dependency lockfiles committed.
- Core layouts responsive.

### Batch 03 — Public Website

Tasks:

- Homepage.
- All public pages.
- Responsive navigation.
- Bengali and English.
- Notice interface.
- News interface.
- Teacher interface.
- Gallery interface.
- Contact interface.
- SEO foundation.

Acceptance:

- All public routes render.
- Responsive behaviour verified.
- Navigation works.
- Accessible interactions.
- No fabricated content.

### Batch 04 — Backend and Admin CMS

Tasks:

- Database migrations.
- Models and relationships.
- REST API.
- Authentication.
- Roles and permissions.
- Dashboard.
- Page management.
- Notice management.
- News management.
- Teacher management.
- Gallery management.
- Media library.
- Contact messages.
- Settings.
- Activity logs.

Acceptance:

- Authentication verified.
- Permission checks verified.
- CRUD operations tested.
- Admin modules functional.
- No sensitive secrets exposed.

### Batch 05 — Integration

Tasks:

- Connect frontend and backend.
- Dynamic database content.
- Admin publishing.
- Media upload.
- Multilingual content.
- Contact-message storage.
- Cache revalidation.
- SEO integration.
- Performance optimization.

Acceptance:

- Published content appears correctly.
- Admin changes update public content.
- Contact messages are stored securely.
- Media uploads work.
- Error and loading states are handled.

### Batch 06 — QA and Production Launch

Tasks:

- Unit testing.
- Integration testing.
- End-to-end testing.
- Browser testing.
- Mobile testing.
- Accessibility audit.
- Security verification.
- Backup verification.
- Staging deployment.
- Production configuration.
- Domain and SSL.
- Monitoring.
- Final approval.
- Production release.

Acceptance:

- Critical tests pass.
- Security checks pass.
- Responsive behaviour verified.
- Production configuration validated.
- Backup and rollback strategy ready.
- Authorized final approval obtained.

---

## 15. Git and GitHub Workflow

Repository:

`nazmulix/hsrhm-web-002`

### Branch Strategy

| Branch | Purpose |
|---|---|
| main | Production-ready baseline |
| develop | Integration |
| feature/* | Feature development |
| fix/* | Bug fixes |
| setup/* | Foundation and configuration |
| release/* | Release preparation |

Use feature branches and Pull Requests for significant changes.

Do not make unreviewed production changes.

### Commit Convention

Examples:

```text
docs: add project blueprint
feat: implement responsive homepage
feat: add notice management
fix: correct mobile navigation
test: add homepage e2e tests
chore: update dependencies
```

### CI Requirements

Automate appropriate checks:

- ESLint.
- TypeScript.
- Frontend tests.
- Production build.
- Laravel Pint.
- Pest tests.
- Larastan.
- Dependency security checks.

---

## 16. Deployment Architecture

### Environments

```text
Local Development
       ↓
Preview / Staging
       ↓
Quality Assurance
       ↓
Production Approval
       ↓
Live Website
```

### Hosting Structure

- Next.js application on Vercel.
- Laravel API on PHP-compatible hosting.
- PostgreSQL on managed database hosting.
- Cloudinary for media.

Production domain and API domain must be configured deliberately.

Laravel Sanctum SPA authentication requires correct trusted-domain, session-cookie, CSRF and CORS configuration.

Do not assume Vercel alone can host the Laravel backend as a conventional persistent PHP application.

### Deployment Safety

- Environment-specific secrets.
- HTTPS.
- Database backups.
- Migration review.
- Health checks.
- Error monitoring.
- Rollback plan.

---

## 17. Backup and Maintenance

Implement:

- Scheduled database backups.
- Encrypted backups.
- Backup retention.
- Restore testing.
- Media recovery strategy.
- Application error monitoring.
- API health monitoring.
- Dependency security updates.
- Database migration review.

A backup is not considered reliable until restoration has been tested.

---

## 18. Release Priorities

### Initial Release

- Complete public website.
- Dedicated Admin Panel.
- Authentication.
- Role and permission management.
- Dynamic pages.
- Notices.
- News.
- Teachers.
- Gallery.
- Media library.
- Contact-message management.
- Website settings.
- Activity logs.

### Future Enhancements

- Newsletter subscription.
- Public visitor accounts.
- Advanced analytics.
- Additional external integrations.

Future features must not delay the initial website launch unless they are essential for security or core functionality.

---

## 19. Change Control

The following decisions form the approved baseline:

- Modular monorepo.
- Next.js frontend.
- React and TypeScript.
- Tailwind CSS.
- shadcn/ui.
- Radix UI.
- Lucide React.
- Laravel backend.
- PostgreSQL database.
- Sanctum authentication.
- Fortify authentication features where needed.
- Spatie permissions.
- Cloudinary media.
- Vercel frontend hosting.
- Versioned REST API.
- Bengali and English.
- Six development batches.

Do not introduce major architecture changes without documenting:

1. Current decision.
2. Proposed change.
3. Technical reason.
4. Benefits.
5. Risks.
6. Compatibility implications.
7. Alternative options.

Obtain approval before implementing significant changes.

Security-critical changes may be implemented when necessary, but must be documented.

---

## 20. Final Development Rules

1. Read `CLAUDE.md` before starting work.
2. Read this document before implementing features.
3. Inspect existing source code before recreating existing functionality.
4. Preserve the approved HSRHM logo.
5. Follow the approved brand colors.
6. Follow the approved design references.
7. Do not invent institutional information.
8. Do not invent statistics, teacher identities or contact details.
9. Do not create a single-file application.
10. Keep frontend and backend responsibilities separate.
11. Use modular and reusable components.
12. Validate all input on the backend.
13. Enforce authorization on the backend.
14. Never commit secrets.
15. Test every major feature.
16. Document significant architecture decisions.
17. Preserve the existing production website.
18. Do not deploy unverified changes to production.
19. Use a staging or preview environment before production release.
20. Obtain approval before final production launch.

---

## 21. Definition of Project Completion

The project is complete only when:

- The public website is fully functional.
- All approved public routes work.
- Bengali and English versions work correctly.
- The Admin Panel is operational.
- Authorized administrators can manage content.
- Content is stored in PostgreSQL.
- Media uploads work securely.
- Authentication and permissions are verified.
- Contact messages are managed through the CMS.
- SEO metadata and sitemap are correct.
- Mobile and desktop layouts are verified.
- Accessibility and performance have been tested.
- Backups and recovery procedures are verified.
- Production deployment is successful.
- Final institutional approval has been received.

**This document is the primary technical and architectural reference for HSRHM Official Website development.**
