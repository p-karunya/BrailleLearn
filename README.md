# BrailleLearn

An accessible braille learning platform that combines a modern web experience, AI-assisted learning tools, and an Arduino-based tactile braille display.

BrailleLearn is built to feel like a production-grade product: modular frontend architecture, typed services, accessibility-first UX, hardware integration, and a structured development lifecycle.

## At a Glance

| What          | Details                                                  |
| ------------- | -------------------------------------------------------- |
| Product       | Interactive braille learning and tactile feedback system |
| Frontend      | React 18 + TypeScript + Vite                             |
| Styling       | Tailwind CSS + Framer Motion                             |
| Backend       | Supabase, Clerk, Firebase integrations                   |
| AI            | Gemini / OpenRouter helpers                              |
| Hardware      | Arduino Uno R3 braille display controller                |
| Accessibility | Voice navigation, audio feedback, keyboard-first flows   |

## What This Project Includes

- Interactive braille lessons and guided learning paths
- Practice modes and learning progress tracking
- Speech-to-braille workflows and PDF generation
- Class and tutor hub experiences
- AI-assisted lesson generation and tutoring helpers
- Arduino firmware for a six-dot tactile braille display
- Accessibility features for screen-reader and voice-assisted usage

## Software Development Lifecycle

```mermaid
flowchart LR
  A[1. Discovery] --> B[2. Design]
  B --> C[3. Development]
  C --> D[4. Testing & QA]
  D --> E[5. Release]
  E --> F[6. Maintenance]
  F --> A
```

### 1. Discovery

BrailleLearn starts with the problem: braille literacy is hard to access, and many learning tools are fragmented, expensive, or not built for blind and partially sighted users.

What this project prioritizes:

- Braille literacy support
- Tactile learning through hardware
- Accessible UX for screen readers and keyboard users
- Web-first delivery so learners can start quickly

### 2. Design

The app is organized as a product, not a demo.

Key design choices:

- Route-based experience with dedicated pages for learning, practice, hardware, class hub, and accessibility
- Shared app state through React context
- Service-oriented code for auth, AI, database, lessons, and hardware messaging
- A visual language built around high contrast, motion, and clear navigation

### 3. Development

The implementation is split across the web app and the Arduino controller.

Web application:

- `src/App.tsx` defines the route map and global providers
- `src/pages/` contains the user-facing experiences
- `src/components/` contains reusable UI, lesson, braille, and modal components
- `src/services/` contains domain logic and integrations
- `src/context/` centralizes shared app behavior

Firmware:

- `arduino/uno_r3_braille_display.ino` controls the six-dot braille display
- Serial commands support character, word, raw pattern, demo, and test modes
- The sketch includes startup checks, heartbeat feedback, and solenoid control logic

### 4. Testing & QA

The project reflects a quality-first workflow:

- TypeScript for stronger compile-time checks
- ESLint for code consistency
- Hardware test mode in the Arduino sketch
- Accessible navigation patterns and narration events in the UI
- Separate setup and troubleshooting paths for the hardware flow

### 5. Release

The project is designed for browser deployment with environment-driven integrations.

Common deployment patterns:

- Vite build pipeline
- Environment configuration for Clerk, Supabase, and AI providers
- Static-host friendly frontend architecture

### 6. Maintenance

Maintenance is an intentional part of the system:

- Service layers isolate third-party dependencies
- Firmware is readable and command-driven
- Documentation can grow without changing the app architecture
- The lifecycle loops back into discovery as user feedback arrives

## Standards Followed

This project is built around standards that make the system feel mature and scalable.

### Engineering Standards

- TypeScript-first implementation
- Modular file organization by concern
- Reusable services instead of ad hoc API calls
- Explicit route structure instead of hidden navigation
- Separation between UI, state, and integration logic

### Accessibility Standards

- Voice navigation support
- Screen-reader-aware flows
- Keyboard-friendly interactions
- High-contrast visual hierarchy
- Dedicated accessibility page and hardware guidance

### Product Standards

- Clear onboarding
- Structured learning progression
- Tactile feedback for physical reinforcement
- Friendly error paths and troubleshooting
- Education-focused UX instead of generic dashboard patterns

### Hardware Standards

- Arduino Uno R3 control logic
- Six-dot braille output mapping
- Debounced input handling
- Test and demo modes for verification
- Serial command interface for repeatable hardware control

## Project Architecture

```mermaid
graph TD
  UI[React Web App] --> Lessons[Lessons & Practice]
  UI --> Speech[Speech to Braille]
  UI --> Hub[Class Hub]
  UI --> HW[Hardware Setup]
  UI --> AI[AI Services]
  Lessons --> DB[Supabase / Data Services]
  Speech --> PDF[PDF Generation]
  HW --> Arduino[Arduino Uno R3 Firmware]
  AI --> Gemini[Gemini / OpenRouter Helpers]
```

## Key Folders

| Path                   | Purpose                          |
| ---------------------- | -------------------------------- |
| `src/pages/`           | Main user-facing screens         |
| `src/components/`      | Shared UI and feature components |
| `src/services/`        | Integrations and domain logic    |
| `src/context/`         | Global state providers           |
| `src/hooks/`           | Reusable React hooks             |
| `src/utils/`           | Utility helpers                  |
| `src/styles/`          | Global styles                    |
| `arduino/`             | Braille display firmware         |
| `supabase/migrations/` | Database migration history       |
| `docs/`                | Supporting documentation         |

## Hardware Overview

The braille display controller uses:

- Arduino Uno R3
- Six solenoid outputs for the braille cell dots
- A push button for demo-mode cycling
- A status LED for feedback

Firmware command examples:

```text
help
char:a
word:hello
pattern:7
test
demo
```

## Setup

### Web App

```bash
yarn install
yarn dev
```

### Production Build

```bash
yarn build
```

### Linting

```bash
yarn lint
```

## Documentation

- [Lifecycle and standards guide](docs/sdlc.md)
- [AI integration notes](docs/ai-integration.md)
- [Hardware wiring sketch](src/assets/wiring-diagram.md)

## Notes for Contributors

- Keep changes typed and modular.
- Prefer service-level abstractions for external APIs.
- Preserve accessibility behavior when adding new UI.
- Treat the Arduino sketch as firmware, not throwaway sample code.
- Update docs when a feature changes user flow, hardware flow, or dependencies.

## License

Add the appropriate project license here if one is required for your distribution.
