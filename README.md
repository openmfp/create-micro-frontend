# @openmfp/create-micro-frontend

`@openmfp/create-micro-frontend` is a CLI that quickly scaffolds a micro frontend ready for OpenMFP Portal integration (Luigi + UI5 Web Components).

## What create-micro-frontend generates for an OpenMFP micro frontend

`create-micro-frontend` generates an app with:

- Starter files for the chosen framework
- Preinstalled `@luigi-project/client` and `@luigi-project/client-support-angular`
- Preinstalled `@fundamental-ngx/ui5-webcomponents` and `@fundamental-ngx/ui5-webcomponents-fiori` (version 0.59.1), which provide the UI5 Web Components
- Ready-to-use Luigi content configuration
- Optional demo Object Page built with UI5 components

## Supported frameworks for create-micro-frontend (Angular, React, Vue)

The `create-micro-frontend` CLI supports these frameworks:

- Angular (available): full template, Luigi context wiring, UI5 Web Components and an optional demo Object Page.
- React (planned): will provide Luigi wiring and UI5 component setup once released.
- Vue (planned): will provide Luigi wiring and UI5 component setup once released.

## Prerequisites for running create-micro-frontend

To run `npx create-micro-frontend`, you need:

- Node.js ≥ 20.0.0
- npm ≥ 10 (11 recommended)

## Install and run create-micro-frontend to scaffold a micro frontend

To scaffold a micro frontend for the OpenMFP Portal with `create-micro-frontend`:

1. Make sure you have Node.js ≥ 20.0.0 and npm ≥ 10 (11 recommended).
2. Run the CLI with interactive defaults:

   ```bash
   npx create-micro-frontend
   ```

   Or set a project name. The CLI creates the micro frontend in a target directory with this name, for example `my-mfe`:

   ```bash
   npx create-micro-frontend my-mfe
   ```

## CLI flags for npx create-micro-frontend

You can pass these flags to `npx create-micro-frontend`:

- `-f, --framework <angular|react|vue>`: selects the framework. Only Angular is supported today; React and Vue are planned.
- `--skip-example`: omits the demo Object Page.
- `-y, --yes`: skips the prompts and uses the defaults.

## Fix errors when scaffolding a micro frontend with npx create-micro-frontend

Errors you may see when running `npx create-micro-frontend <project-name>`:

- Target directory exists: the CLI creates a target directory named after the project, and a folder with this name already exists. Choose another project name or remove the folder.
- Dependency install failed: install the dependencies manually in the project folder that `npx create-micro-frontend <project-name>` created (in the example above, `my-mfe`):

  ```bash
  cd my-mfe
  npm install
  ```

- Angular CLI missing or npx timeout: make sure `npx` and network access are available. Run `npm cache verify` if needed and retry.

## Run the tests for create-micro-frontend

Test commands for create-micro-frontend:

- Run all tests: `npm test`
- Run unit tests only: `npm run test:unit`
- Run integration tests only: `npm run test:integration`

## Repository and npm package of create-micro-frontend

- GitHub: https://github.com/openmfp/create-micro-frontend
- npm: https://www.npmjs.com/package/@openmfp/create-micro-frontend

## Get support for create-micro-frontend

For questions and support with create-micro-frontend, please open an issue on the [GitHub repository](https://github.com/openmfp/create-micro-frontend).

## About the create-micro-frontend project

create-micro-frontend is part of the open-source initiative under the [NeoNephos](https://neonephos.eu/) project of the [Linux Foundation Europe](https://linuxfoundation.eu/).

<p align="center"><img alt="Bundesministerium für Wirtschaft und Energie (BMWE)-EU funding logo" src="https://apeirora.eu/assets/img/BMWK-EU.png" width="400"/></p>
