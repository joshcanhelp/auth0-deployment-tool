# auth0-deployment-tool

A CLI and library for deploying partial solutions to Auth0 tenants using the Management API. Designed to CRUD configuration values without destroying unrelated tenant resources.

## Installation

### From npm

```bash
npm install auth0-deployment-tool
```

### From source (local development)

Clone the repo and link it into your project:

```bash
git clone <repo-url> auth0-deployment-tool
cd auth0-deployment-tool
npm install
npm run build
npm link
```

Then in the project where you want to use it:

```bash
npm link auth0-deployment-tool
```

To unlink when done:

```bash
npm unlink auth0-deployment-tool
```

## CLI Usage

```bash
auth0-deploy [options]
```

## Library Usage

```ts
import { } from "auth0-deployment-tool";
```
