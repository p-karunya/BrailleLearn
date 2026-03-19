# BrailleLearn SDLC Guide

This document maps the project to a software development lifecycle so the structure is easy to understand, review, and extend.

```mermaid
flowchart LR
  A[Discovery] --> B[Design]
  B --> C[Development]
  C --> D[Testing & QA]
  D --> E[Release]
  E --> F[Maintenance]
  F --> A
```

## 1. Discovery

Goal: define the real user problem.

BrailleLearn focuses on:

- Braille literacy accessibility
- Self-paced learning
- Tactile reinforcement through hardware
- Support for learners, educators, and families

Artifacts represented in the repo:

- Product pages and onboarding flows
- Problem framing in `src/pages/AboutPage.tsx`
- Hardware and accessibility entry points

## 2. Design

Goal: make the product understandable before it is implemented.

Design standards used in the project:

- Route-based page structure
- Shared state through context providers
- Service-layer separation for API integrations
- Motion and visual hierarchy for guided learning

Implementation signals:

- `src/App.tsx` defines the app shell and routes
- `src/components/layout/` centralizes the frame
- `src/components/braille/` keeps braille UI elements reusable

## 3. Development

Goal: build the product in small, testable pieces.

The codebase is organized around:

- Pages for workflows
- Components for reusable UI
- Services for data and AI integrations
- Utilities for shared helpers
- Firmware for physical output

Examples:

- `src/services/brailleTranslator.ts`
- `src/services/lessonGenerator.ts`
- `src/services/geminiService.ts`
- `arduino/uno_r3_braille_display.ino`

## 4. Testing & QA

Goal: validate behavior before release.

Quality signals in the project:

- TypeScript typing
- ESLint rules
- Error boundary protection
- Hardware test modes in firmware
- Accessibility-specific navigation and narration

## 5. Release

Goal: ship a reliable version of the product.

Release-friendly parts of the repo:

- Vite build pipeline
- Environment-based configuration
- Static-host deployment support
- Separate backend integrations from UI code

## 6. Maintenance

Goal: keep the product healthy after launch.

Maintenance practices supported by the repo:

- Feature-specific service modules
- Documented AI and hardware setup
- Clear migration history for data changes
- Reusable UI components that reduce drift

## Standards Checklist

- Accessible navigation
- Typed frontend code
- Modular architecture
- Hardware verification path
- Documentation-first onboarding
- Separation of concerns across UI, services, and firmware

## Recommended Docs Order

1. Read `README.md`
2. Read this SDLC guide
3. Read `docs/ai-integration.md`
4. Review `src/assets/wiring-diagram.md`
5. Open `arduino/uno_r3_braille_display.ino`

