# hello-salesforce

A starter Salesforce DX project, used to set up the Salesforce CLI, a scratch org and Lightning Web Component (LWC) testing.

## Features

- Salesforce DX project layout with a scratch org definition
- An empty `helloWorld` Lightning Web Component with a Jest test
- Sample anonymous Apex and SOQL scripts
- ESLint, Prettier and a pre-commit hook

## Tech stack

Salesforce DX (API version 68.0), Lightning Web Components, Jest (`sfdx-lwc-jest`), ESLint, Prettier.

## Getting started

Prerequisites: Node.js, the Salesforce CLI (`sf`), and a Dev Hub org for scratch orgs.

```bash
npm install
sf org create scratch --definition-file config/project-scratch-def.json --alias hello --set-default
sf project deploy start
sf apex run --file scripts/apex/hello.apex
```

## Running tests

```bash
npm test
npm run lint
npm run prettier:verify
```

## Project structure

```
force-app/main/default/lwc/helloWorld/   the helloWorld component and its test
config/project-scratch-def.json          scratch org definition
scripts/apex/                            anonymous Apex
scripts/soql/                            SOQL queries
```
