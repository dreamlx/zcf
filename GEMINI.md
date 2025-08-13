# GEMINI.md

## Project Overview

This project, "ZCF - Zero-Config Claude-Code Flow," is a command-line interface (CLI) tool built with Node.js and TypeScript. Its primary purpose is to simplify the setup and configuration of "Claude Code," an AI coding assistant. ZCF provides a streamlined, zero-configuration experience for developers, featuring an interactive setup menu, multi-language support, and an intelligent agent system.

The project is structured as a modern TypeScript application, utilizing `unbuild` for the build process, `vitest` for testing, and `cac` for command-line argument parsing. It also integrates with other tools like "BMad Workflow" for enterprise-level development processes and "Claude Code Router" (CCR) to enable the use of various AI models.

## Building and Running

### Development

To run the CLI in development mode, use the following command:

```bash
pnpm dev
```

### Building

To build the project for production, use:

```bash
pnpm build
```

This command will generate the distributable files in the `dist` directory.

### Testing

To run the test suite, use:

```bash
pnpm test
```

For UI-based testing, you can use `pnpm test:ui`, and to generate a coverage report, use `pnpm test:coverage`.

## Development Conventions

The project follows standard TypeScript and Node.js conventions. Key aspects of the development process include:

*   **Testing:** The project uses `vitest` for unit and integration testing. Tests are located in the `test/` directory. The configuration in `vitest.config.ts` specifies coverage requirements and other testing options.
*   **Linting and Formatting:** While not explicitly defined in the provided files, it's common for TypeScript projects to use tools like ESLint and Prettier to maintain code quality and consistency.
*   **Versioning and Publishing:** The project uses `changeset` to manage versioning and releases. The `pnpm release` command is used to build and publish the package to npm.
*   **Modularity:** The code is organized into modules within the `src/` directory, with a clear separation of concerns between the CLI logic, commands, and utility functions.
