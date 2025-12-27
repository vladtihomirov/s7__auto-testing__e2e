# DemoQA Playwright BDD Project

A Node.js project setup for testing the DemoQA website (https://demoqa.com/) using Playwright with BDD (Behavior Driven Development) approach and TypeScript.

## Project Structure

```
demoqa-playwright-bdd/
├── package.json              # Project dependencies and scripts
├── tsconfig.json             # TypeScript configuration
├── playwright.config.ts      # Playwright configuration
├── cucumber.config.js        # Cucumber BDD configuration
├── reports/                  # Test reports directory
└── README.md                 # This file
```

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

## Installation

1. Clone or download this project
2. Navigate to the project directory:
   ```bash
   cd demoqa-playwright-bdd
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Install Playwright browsers:
   ```bash
   npx playwright install
   ```

## Available Scripts

### Playwright Tests
- `npm baseFixture` - Run Playwright tests in headless mode
- `npm run baseFixture:headed` - Run Playwright tests with browser UI
- `npm run baseFixture:ui` - Run Playwright tests with interactive UI
- `npm run baseFixture:debug` - Run Playwright tests in debug mode

### Cucumber BDD Tests
- `npm run baseFixture:cucumber` - Run Cucumber BDD tests
- `npm run baseFixture:cucumber:headed` - Run Cucumber BDD tests with TypeScript support

### Development
- `npm run build` - Compile TypeScript to JavaScript
- `npm run dev` - Watch mode for TypeScript compilation
- `npm run lint` - Check TypeScript for errors without emitting files

## Configuration

### Playwright Configuration
The project is configured to baseFixture the DemoQA website with:
- Base URL: https://demoqa.com
- Support for Chrome, Firefox, and Safari browsers
- HTML reporter for baseFixture results
- Trace collection on retry

### TypeScript Configuration
- Target: ES2020
- Module: CommonJS
- Strict mode enabled
- Source maps and declarations enabled

### Cucumber Configuration
- Features directory: `features/`
- Step definitions: `src/step-definitions/`
- TypeScript support enabled
- JSON and progress reporters

## Getting Started

1. **Create your feature files** in the `features/` directory:
   ```gherkin
   Feature: DemoQA Testing
     Scenario: Test homepage
       Given I navigate to DemoQA
       When I see the homepage
       Then I should see the expected content
   ```

2. **Create step definitions** in `src/step-definitions/`:
   ```typescript
   import { Given, When, Then } from '@cucumber/cucumber';
   import { expect } from '@playwright/baseFixture';
   
   Given('I navigate to DemoQA', async () => {
     // Implementation
   });
   ```

3. **Create page objects** in `src/pages/` for better maintainability:
   ```typescript
   import { Page, Locator } from '@playwright/baseFixture';
   
   export class HomePage {
     constructor(private page: Page) {}
     // Page methods
   }
   ```

4. **Run your tests**:
   ```bash
   npm run baseFixture:cucumber
   ```

## Dependencies

### Core Dependencies
- `@playwright/baseFixture` - Playwright testing framework
- `@cucumber/cucumber` - BDD testing framework
- `typescript` - TypeScript compiler
- `ts-node` - TypeScript execution for Node.js

### Type Definitions
- `@types/node` - Node.js type definitions

## Target Website

This project is configured to baseFixture [DemoQA](https://demoqa.com/), a practice website for testing various web elements including:
- Forms
- Elements
- Alerts, Frames & Windows
- Widgets
- Interactions
- Book Store Application

## Contributing

1. Create feature files for new baseFixture scenarios
2. Implement step definitions in TypeScript
3. Use page object pattern for better maintainability
4. Follow BDD best practices with clear, readable scenarios

## License

ISC
