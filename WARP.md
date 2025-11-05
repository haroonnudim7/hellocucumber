# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Cucumber.js BDD (Behavior-Driven Development) testing project written in JavaScript. The project uses Gherkin feature files to define test scenarios and JavaScript step definitions to implement the test logic.

## Common Commands

### Running Tests
- **Run all tests**: `npm test`
- **Run cucumber-js directly**: `npx cucumber-js`
- **Run a specific feature file**: `npx cucumber-js features/is_it_friday_yet.feature`
- **Run with specific tags**: `npx cucumber-js --tags "@tagname"`

### Cucumber Options
- **Show help**: `npx cucumber-js --help`
- **Dry run (validate without running)**: `npx cucumber-js --dry-run`
- **Output format**: `npx cucumber-js --format progress` or `--format json`

## Project Structure

### Feature Files (`features/`)
- Contains `.feature` files written in Gherkin syntax
- Defines test scenarios using Given-When-Then syntax
- Uses Scenario Outlines with Examples for data-driven testing

### Step Definitions (`features/step_definitions/`)
- Contains JavaScript files that implement the steps defined in feature files
- Uses `@cucumber/cucumber` API (`Given`, `When`, `Then`) to map Gherkin steps to code
- Step definitions share state via `this` context between steps

### Configuration (`cucumber.json`)
- Contains Cucumber configuration options
- Currently sets `snippetInterface` to `synchronous` for generated step snippets

## Architecture Notes

### State Management in Steps
Step definitions use the `this` context to share state between steps within a scenario. For example:
- `Given` steps set properties on `this` (e.g., `this.today`)
- `When` steps read from and write to `this` (e.g., `this.actualAnswer`)
- `Then` steps assert against values in `this`

### Test Data Flow
1. Feature files define scenarios with input/output data
2. Scenario Outlines allow multiple test cases with different data sets
3. Step definitions extract parameters from Gherkin steps using Cucumber Expressions (e.g., `{string}`)
4. Business logic functions can be defined within step definition files or imported from separate modules

## Development Workflow

When adding new features or scenarios:
1. Write or modify `.feature` files in the `features/` directory
2. Run tests to identify missing step definitions
3. Implement step definitions in `features/step_definitions/` using the Cucumber API
4. Business logic should be separated into functions that can be tested independently
