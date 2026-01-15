# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Rocket.Chat is an open-source team communications platform built as a monorepo. The core application uses Meteor 3.1.2 with React frontend, MongoDB database, and supports enterprise features through microservices.

## Build & Development Commands

```bash
# Install dependencies (use Yarn 4.7.0, Node 22.13.1)
yarn install

# Development
yarn dev                    # Start full dev environment (Meteor + packages)
yarn dsv                    # Dev with design system validation

# Build
yarn build                  # Build all packages (Turborepo)
yarn build:ci               # CI build

# Linting & Type Checking
yarn lint                   # Run ESLint + Stylelint across monorepo
yarn workspace @rocket.chat/meteor lint        # Lint meteor app only
yarn workspace @rocket.chat/meteor typecheck   # TypeScript check
```

## Testing

```bash
# Unit tests (all packages via Turborepo)
yarn testunit

# Meteor app unit tests
yarn workspace @rocket.chat/meteor testunit

# Run specific test file patterns with Mocha (server-side)
cd apps/meteor && TS_NODE_COMPILER_OPTIONS='{"module": "commonjs"}' mocha --config ./.mocharc.js "tests/unit/server/**/yourfile.spec.ts"

# Jest (client-side) - run from apps/meteor
cd apps/meteor && yarn jest --testPathPattern="client/yourfile"

# E2E tests (Playwright)
yarn workspace @rocket.chat/meteor test:e2e

# API tests
yarn workspace @rocket.chat/meteor testapi
```

## Architecture

### Monorepo Structure
- **apps/meteor/** - Core application (Meteor server + React client)
- **packages/** - 49 shared packages (core-typings, models, ui-*, etc.)
- **ee/** - Enterprise Edition (microservices and enterprise packages)

### Core Application (apps/meteor/)
- **app/** - 104 feature modules organized by domain (api, authentication, livechat, federation, etc.)
- **client/** - React frontend (components, hooks, contexts)
- **server/** - Node.js backend (methods, publications, routes, services)
- **lib/** - Shared code between client and server
- **tests/e2e/** - Playwright E2E tests
- **tests/unit/** - Unit tests

### Key Packages
- `@rocket.chat/core-typings` - Shared TypeScript interfaces
- `@rocket.chat/models` - MongoDB model layer
- `@rocket.chat/rest-typings` - REST API type definitions
- `@rocket.chat/ui-*` - UI component packages (ui-client, ui-composer, ui-contexts)
- `@rocket.chat/apps-engine` - Apps/plugin framework

### Enterprise Microservices (ee/apps/)
- account-service, authorization-service, ddp-streamer, presence-service, queue-worker, stream-hub-service
- Communicate via NATS message broker (Moleculer framework)

### Database
- MongoDB with models in `packages/models`
- Migrations in `apps/meteor/server/database/`

### Real-time
- Meteor DDP protocol for WebSocket communications
- Publications in `apps/meteor/server/publications/`
- Methods (RPC) in `apps/meteor/server/methods/`

## Code Style

- Tabs for indentation, 140 character line width
- TypeScript strict mode enabled
- ESLint with anti-trojan-source and React accessibility plugins
- Stylelint with BEM pattern for CSS

## Key Configuration Files

- `turbo.json` - Monorepo task orchestration
- `apps/meteor/.mocharc.js` - Mocha config for server unit tests
- `apps/meteor/jest.config.ts` - Jest config for client unit tests
- `apps/meteor/playwright.config.ts` - E2E test configuration

## Workspace Commands

Run commands in specific packages using workspace syntax:
```bash
yarn workspace @rocket.chat/meteor <command>
yarn workspace @rocket.chat/core-typings build
```
