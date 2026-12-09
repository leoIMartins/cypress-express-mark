# Cypress E2E Tests

Cypress end-to-end tests for the Mark L task application. The suite covers the home page and task workflows, including creating, updating, and validating tasks.

## Requirements

- Node.js and npm
- The application available at `http://localhost:8080`
- Its API available at `http://localhost:3333`

## Run

Install dependencies and run the tests:

```bash
npm ci
npx cypress run
```

Open the Cypress runner interactively with `npx cypress open`. The application and API are not started by this repository's test command.
