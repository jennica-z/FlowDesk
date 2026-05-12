# FlowDesk

Lightweight personal workspace built for organizing notes, tasks, and planning workflows with simple local files.

FlowDesk focuses on minimal setup, fast local deployment, and a clean self-hosted experience without requiring external services or complex infrastructure.

---

## Overview

FlowDesk provides a compact workspace interface for managing daily items, project notes, and lightweight planning workflows.

The application is designed around:

- local-first storage
- simple deployment
- low maintenance
- markdown-friendly workflows
- lightweight Docker usage

Everything can run in a single container with minimal configuration.

---

## Features

- Simple workspace organization
- Lightweight task and note management
- Fast local deployment
- Docker-ready setup
- Minimal runtime dependencies
- File-based content workflow
- Responsive interface
- Keyboard shortcut support

---
Running with Docker

Build the image:

docker build -t flowdesk .

Run the container:

docker run -p 8080:8080 flowdesk

Open the application:

http://localhost:8080
Local Development

Install dependencies:

npm install

Start the development environment:

npm run dev

Depending on the environment configuration, frontend and backend services may run separately during development.

Configuration

Basic runtime configuration can be adjusted through environment variables or local configuration files.

Typical adjustments include:

application title
listening port
interface preferences
workspace behavior
Deployment Notes

FlowDesk is intended for lightweight self-hosted environments.

Recommended usage:

personal productivity workspace
local network deployment
small private team usage
home server environments

No external database is required for standard usage.

Design Goals

The project intentionally prioritizes:

simplicity over feature overload
fast startup times
minimal infrastructure
maintainable local deployment
low operational overhead
Keyboard Shortcuts

Keyboard shortcuts are documented in:

KEYBOARD_SHORTCUTS.md
Runtime Environment

Recommended environment:

Node.js 20+
Docker
Modern Chromium-based browser
Notes

This project is optimized for local-first workflows and lightweight deployment scenarios.

The repository structure is intentionally kept straightforward to simplify maintenance and portability.