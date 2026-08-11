# Certificreate - Project Overview

> Convert recipient name, course title, and date into a polished certificate and export it as a high-quality PNG or print-ready PDF with live preview and local-brand persistence.

## Problem

Course-completion certificates are created manually in Canva today, which means duplicating a design, retyping recipient details, and exporting for every certificate. That process is slow, error-prone, and hard to hand off or automate.

## Users

- **Course creators and instructors** who need a faster way to generate branded certificates for graduates.
- **Bootcamp and workshop hosts** who want a local browser tool with export quality suitable for print and social sharing.
- **Early adopters at Brad and Traversy Media** using a local, browser-first certificate workflow.

## Features

1. **Certificate template** - recreate the "Black Border" certificate design as a themeable HTML/CSS component with placeholder data and the logo mark.
2. **Form + live preview** - bind name, course, date, and instructor inputs to the template so the preview updates instantly.
3. **PNG export** - render the template through Puppeteer and return a high-resolution PNG from a server route.
4. **PDF export** - render the same template pipeline to a print-ready landscape PDF with correct margins.
5. **Template/style system** - support multiple templates sharing a common theme and a UI picker for switching styles.
6. **Brand settings (local)** - save logo, instructor name, and colors in local storage and apply them to preview and exports.
7. **Certificate history (local)** - persist generated certificate metadata in local storage so users can reopen and re-download past certificates.
8. **Input polish** - add date picking, Zod validation, long-name auto-fit, and clear empty states.
9. **Production hardening on Render** - verify Puppeteer rendering in a real Render service, tune concurrency and container flags, and clean up env/config.

## Data model

### TemplateDefinition

- `id` (string) - stable template identifier.
- `displayName` (string) - shown in the template picker.
- `theme` (object) - CSS variables and colors used by the template.
- `layout` (string or structured template data) - the HTML/CSS structure for the certificate.
- `logoPlaceholder` (string) - default mark or logo area.

### BrandSettings

- `instructorName` (string) - default signatory name for new certificates.
- `primaryColor` (string) - theme color used by the chosen template.
- `secondaryColor` (string) - accent color used by the chosen template.
- `logoDataUrl` (string | null) - uploaded logo stored as a data URL.
- `templateId` (string) - currently selected template.

### CertificateHistoryEntry

- `id` (string) - unique entry identifier.
- `recipientName` (string) - certificate recipient.
- `courseTitle` (string) - course or achievement name.
- `date` (string) - certificate date.
- `instructorName` (string) - instructor/signatory name used for this certificate.
- `templateId` (string) - template used for this certificate.
- `createdAt` (string) - timestamp when the certificate was generated.
- `exportType` (`png` | `pdf`) - type of the last downloaded export or preferred export format.

### BrowserLocalState

- `lastFormValues` (object) - name, course, date, instructor, and selected template saved for reload.
- `certificateHistory` (CertificateHistoryEntry[]) - saved generated certificates available for re-open and re-download.

## Tech stack

- **Next.js App Router** - app shell, single-page UI, and server route for exports.
- **TypeScript** - type-safe UI and data handling.
- **Tailwind v4** - design system and theme styling.
- **shadcn/ui** - optional reusable UI components.
- **Puppeteer** - headless Chrome render pipeline for PNG and PDF export.
- **Browser Local Storage** - persistent brand settings, certificate history, and last form values.
- **Zod** - input validation for the certificate form.
- **Render** - target deployment host for the web service and export route.

## Monetization

Not in v1. The initial release is a free, local tool to prove the certificate generation and render pipeline.

## UI/UX

One main screen with a form and preview layout.

- `/` - certificate editor with:
  - recipient name, course, date, and instructor fields
  - template picker and brand settings panel
  - live preview of the rendered certificate artifact
  - Download PNG and Download PDF actions
  - local history list for past certificates

The preview is a scaled, accurate version of the exported certificate. On mobile, the form stacks over the preview.

## Deployment

- Target: Render web service
- App type: Next.js App Router with a Puppeteer export route
- Build command: `npm run build`
- Start command: `npm run start`
- Output: Next.js production build with server route for export
- Storage: browser local storage for v1 state, no server-side database
- Fonts: served by the app via `@font-face` to match browser preview and export

## Open questions

> No contradictions found between `project-plan.md` and `build-plan.md`. The plans are aligned and ready for overview generation.
