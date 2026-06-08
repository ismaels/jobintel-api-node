# JobIntel API

JobIntel API is a TypeScript Node.js and Express service for parsing, normalizing, enriching, and scoring job postings. It supports the CareerOps portfolio suite as a standalone backend integration service.

## Product Vision

Job search data is messy. JobIntel API turns raw job posts into structured data that other systems can use: title, company, stack, seniority, salary, location, remote fit, requirements, and match signals.

## Planned Features

- Express API built with TypeScript
- REST endpoints for job parsing, enrichment, scoring, and classification
- Strict request validation with a schema library
- Structured output for job posts
- Match scoring based on configurable profile criteria
- API key or JWT-based authentication
- Rate limiting and basic abuse protection
- OpenAPI documentation
- Structured logging
- Integration tests for API behavior
- Docker Compose for local dependencies
- GitHub Actions CI with lint, typecheck, and tests

## Portfolio Goals

This repository is designed to demonstrate:

- Professional Node.js API design
- TypeScript discipline
- Validation and error handling
- API documentation
- Integration-friendly architecture
- CI and containerized local development

## MVP Scope

The first version should expose endpoints to submit a raw job post, return normalized structured data, calculate a basic match score, and publish OpenAPI documentation.

## CareerOps Suite

This project belongs to the CareerOps portfolio suite:

- CareerOS Rails: SaaS job-search tracker
- JobIntel API: Node/Express job intelligence service
- Career Portal: Next.js public dashboard and candidate experience
- Recruiter Lens: Vue opportunity comparison tool
- Application Copilot: AI agent for job analysis and application support
- Job Data Lab: Python data and analytics service
