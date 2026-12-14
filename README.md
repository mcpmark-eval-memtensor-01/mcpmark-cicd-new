# MCPMark CI/CD Evaluation Repository

A lightweight Node.js Express application with comprehensive testing and CI/CD practices.

## Features

- RESTful API endpoints
- Comprehensive testing with Jest
- ESLint and Prettier for code quality
- GitHub Actions CI/CD workflows

## Getting Started

1. Install dependencies: `npm install`
2. Run tests: `npm test`
3. Start server: `npm start`

## Deployment Status Workflow

This repository includes a deployment status workflow that:
- Runs pre-deployment checks (linting, testing)
- Creates rollback preparation artifacts
- Tracks deployments via GitHub issues