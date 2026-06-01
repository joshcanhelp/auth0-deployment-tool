# Agent Instructions

This file contains project-specific instructions for AI agents working on this repository. Please acknowledge that you've read this when we start a session.

## Project Context

This is a command line tool similar to the Deploy CLI but more specifically built to deploy partial solutions to Auth0 tenants. It uses the [Management API](https://auth0.com/docs/api/management/v2) to CRUD configuration values, taking care not to destroy unrelated resources.

Generally:

- We're using TypeScript run with `tsx` (not compiled)

## Development Workflow

### After Each Coding Block

Follow this checklist **in order** after implementing or modifying code:

1. **Write/Update Tests**
   - Create or update unit tests in `*.test.ts` files
   - Cover all new functionality and edge cases

2. **Build**
   - Run `npm run build` to check TypeScript
   - Fix any compilation errors

3. **Run Tests**
   - Run `npm test` to execute all tests
   - All tests must pass - fix failures before proceeding

4. **Lint Code**
   - Run `npm run lint` to check TypeScript types and ESLint rules
   - Fix all linting errors before proceeding

5. **Format Code**
   - Run `npm run format` to apply prettier formatting
   - Commit formatted code only

6. **Update Documentation**
   - Update `README.md` if user-facing tasks have changed

### Code Style

- Use `//` for single-line comments, not `/** */`
- Minimize comments - code should be self-documenting
- One module at a time - complete workflow before moving on
- Use guard clauses to return/break/continue early
- Bias towards more clear variable names rather than short ones
