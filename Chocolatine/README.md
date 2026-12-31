# Chocolatine Workspace

This workspace contains the Bootstrap material and the Infinite Calc project completed for the Chocolatine assignment.

## Workspace structure

- `Bootstrap/` contains the Bootstrap brief and its guide.
- `Project/` contains the Infinite Calc brief, the supplied archive, the implementation, and related project material.
- `Project/chocolatine-source/` contains the finished CLI, GUI, tests, and CI workflow.

## What was completed

The supplied Infinite Calc project was imported and repaired in two applications:

- The CLI is implemented in C and built with the project Makefile.
- The GUI is implemented with React, TypeScript, and Vite.
- Both applications have tests and lint checks.
- The GitHub Actions workflow runs the CLI and GUI checks independently on pushes. It mirrors `main` to the destination repository only after both check jobs pass.

The calculator uses string-based big-number arithmetic so integer calculations are not limited to the built-in machine integer range. The CLI and GUI each evaluate calculator expressions and have their own test suites.

## Important integration fixes

- Corrected the CLI build configuration to use the supplied `src/bignum.c` source file.
- Fixed GUI TypeScript import and state-type errors so the production build succeeds.
- Corrected arithmetic test expectations: integer division of `100 / 7` yields `14`, and `2 ^ 10` yields `1024`.
- Fixed C lint diagnostics, including missing braces, duplicate declarations, and unclear numeric constants.
- Configured the mirror job to use GitHub Actions secrets for its SSH credentials rather than storing credentials in source files.

## Run the GUI checks

From `Project/chocolatine-source/gui`:

```powershell
npm.cmd ci
npm.cmd run build
npm.cmd test
npm.cmd run lint
```

To start the development server:

```powershell
npm.cmd run dev
```

Open the local address printed by Vite, usually `http://localhost:5173`, and stop the server with `Ctrl+C`.

## Run the CLI checks

Use Ubuntu or WSL. From `Project/chocolatine-source/cli` run:

```bash
make
make tests_run
make lint
make coverage
```

Coverage is optional and should be run after the instrumented test command.

## CI evidence

The recorded GitHub Actions run `52609328200` passed the CLI build, test, and lint jobs, the GUI build, test, and lint jobs, and the gated mirror job.
