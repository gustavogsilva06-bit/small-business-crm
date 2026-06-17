# Small Business CRM

CRM para pequenas empresas com pipeline, clientes, tarefas e propostas.

![Small Business CRM preview](./docs/preview.svg)

## Overview

This project is an independent portfolio-ready application designed to demonstrate modern product engineering skills: clean architecture, typed frontend, production-oriented structure, and professional documentation.

## Features

- Clientes
- Pipeline
- Tarefas
- Propostas
- Atividades
- Relatorios

## Architecture

```text
src/
  App.tsx              Main product interface
  main.tsx             React bootstrap
  styles.css           Responsive design system
  server/              Backend or automation skeleton
docs/
  preview.svg          GitHub-ready visual preview
```

## Tech Stack

- React
- TypeScript
- Vite
- Node.js
- Kanban
- REST API

## Getting Started

```bash
npm install
npm run dev
```

Optional backend or bot runner:

```bash
npm run server
```

## Environment

Copy `.env.example` to `.env` and fill only local values.

## Production Notes

- Keep secrets out of Git.
- Add real database and auth providers before production.
- Add CI, tests, observability, and deployment pipeline.
- Use provider webhooks for payment or automation confirmation.

## Portfolio Goal

This repository demonstrates SaaS product thinking, automation workflows, modern frontend engineering, API boundaries, and clean technical documentation.
