# React Vite Template

A reusable React starter template for building frontend projects without repeating the same tooling and configuration setup every time.

The template includes TypeScript, Tailwind CSS, React Router, testing, linting, formatting, editor configuration, Node version management, and continuous integration.

The goal is to provide a clean starting point while leaving application-specific architecture to each project.

---

## Tech Stack

### React

React is the UI library used to build the application from components.

Main entry files:

```text
src/main.tsx
src/App.tsx
```

`main.tsx` creates the React root and renders the application.

`App.tsx` is the root application component.

React Strict Mode is enabled during development to help detect unsafe behavior.

---

### TypeScript

TypeScript adds static type checking to JavaScript.

It catches many mistakes before the code runs.

Examples of things TypeScript checks:

- function argument types
- object shapes
- possibly missing values
- incorrect property access
- component prop types
- incompatible return values

TypeScript files use:

```text
.ts
```

React files containing JSX use:

```text
.tsx
```

The project uses multiple TypeScript configuration files:

```text
tsconfig.json
tsconfig.app.json
tsconfig.node.json
```

`tsconfig.json` acts as the root configuration and references the other TypeScript projects.

`tsconfig.app.json` configures TypeScript for browser/React source code.

`tsconfig.node.json` configures TypeScript for Node-based tooling such as `vite.config.ts`.

TypeScript is configured with `noEmit`, meaning TypeScript checks the code but does not create the production JavaScript files. Vite handles the actual build.

---

## Vite

Vite is the development server and build tool.

During development:

```bash
npm run dev
```

starts the Vite development server.

For production:

```bash
npm run build
```

runs TypeScript checking and creates an optimized production build in:

```text
dist/
```

Vite also provides features such as:

- fast development startup
- Hot Module Replacement (HMR)
- TypeScript transpilation
- asset handling
- production bundling

---

## Tailwind CSS

Tailwind CSS is installed using the official Vite integration.

Instead of creating a CSS class for every individual style, Tailwind provides utility classes.

For example:

```tsx
<div className="flex items-center gap-4 p-4">
```

roughly corresponds to:

```css
display: flex;
align-items: center;
gap: 1rem;
padding: 1rem;
```

Tailwind is loaded in:

```text
src/styles/index.css
```

with:

```css
@import "tailwindcss";
```

The Vite Tailwind plugin is configured in:

```text
vite.config.ts
```

### Tailwind class formatting

`prettier-plugin-tailwindcss` is installed.

When Prettier formats a file, Tailwind utility classes are automatically placed into Tailwind's recommended order.

---

## Global CSS and Design Tokens

Global styles live in:

```text
src/styles/index.css
```

The stylesheet contains reusable CSS custom properties for:

- colors
- typography
- font sizes
- font weights
- line heights
- spacing
- border radius
- shadows
- container widths
- animation durations

Example:

```css
--color-primary: #646cff;
--space-md: 1rem;
--radius-md: 0.5rem;
```

These are design tokens.

Instead of repeating arbitrary values throughout the application, shared values can come from these variables.

Example:

```css
color: var(--color-primary);
```

The stylesheet also provides base styles for:

- headings
- paragraphs
- links
- buttons
- form controls
- images
- focus states
- disabled controls
- basic page sizing

The base CSS is placed inside Tailwind's:

```css
@layer base;
```

so Tailwind utilities can still override the default styles when needed.

---

## Dark Mode

The global stylesheet contains a basic automatic dark mode using:

```css
@media (prefers-color-scheme: dark);
```

This reads the user's operating system/browser color preference.

The design token values are changed in dark mode rather than rewriting every component style.

For example:

```text
--color-background
--color-text
--color-primary
```

receive different values when dark mode is active.

This is only a starter dark-mode system. Projects can replace it with a manual theme switcher later if needed.

---

## React Router

`react-router` is already installed.

React Router is used when an application needs multiple client-side pages/routes.

Typical responsibilities include:

- mapping URLs to pages
- navigation
- nested layouts
- route parameters
- redirects
- loading route-specific content

It is included as a dependency but routes are not preconfigured because different applications need different route structures.

---

## Lucide React

`lucide-react` is included for icons.

Icons are imported as React components.

Example:

```tsx
import { ShoppingCart } from "lucide-react";
```

This avoids manually managing SVG files for common interface icons.

---

# Testing

The template uses:

- Vitest
- React Testing Library
- `@testing-library/user-event`
- `@testing-library/jest-dom`
- jsdom

### Vitest

Vitest is the test runner.

It provides concepts such as:

```text
describe
test
expect
mock
```

### React Testing Library

React Testing Library renders React components in tests and lets tests interact with the UI similarly to a user.

Common APIs include:

```text
render
screen
```

### user-event

`user-event` simulates user interactions such as:

- clicking
- typing
- tabbing
- selecting

It is generally preferred over manually calling DOM event handlers.

### jest-dom

`jest-dom` adds DOM-specific assertions such as:

```text
toBeInTheDocument()
toBeVisible()
toHaveTextContent()
```

### jsdom

Tests run in Node, which normally does not have a browser DOM.

`jsdom` provides a simulated browser environment so React components can be rendered during tests.

### Test setup

Global test setup lives in:

```text
tests/setup.js
```

It:

- enables the `jest-dom` matchers
- automatically cleans up rendered React components after each test

The template allows zero tests to pass:

```bash
vitest run --passWithNoTests
```

This is intentional because a newly created project may not contain tests yet.

Real test failures will still fail the command.

---

# ESLint

ESLint performs static code analysis.

Unlike TypeScript, which checks types, ESLint looks for suspicious code patterns and enforces code-quality rules.

The configuration lives in:

```text
eslint.config.js
```

The template has separate linting rules for different environments.

### JavaScript tooling files

Files such as:

```text
*.js
*.mjs
*.cjs
```

use Node globals and normal JavaScript ESLint rules.

### TypeScript tooling files

Files such as:

```text
vite.config.ts
```

use TypeScript-aware linting and Node globals.

### React application code

Files inside:

```text
src/**/*.ts
src/**/*.tsx
```

use:

- TypeScript-aware ESLint rules
- browser globals
- React Hooks rules
- React Refresh rules

### Type-aware linting

The project uses:

```text
typescript-eslint
```

with type-aware rules.

This means ESLint can use information from TypeScript rather than only examining JavaScript syntax.

### React Hooks linting

`eslint-plugin-react-hooks` catches incorrect React Hook usage.

Examples include:

- calling Hooks conditionally
- calling Hooks outside React components/hooks
- incorrect effect dependencies

### React Refresh linting

`eslint-plugin-react-refresh` helps ensure components work correctly with Vite's Fast Refresh development system.

### Unused variables

TypeScript files use:

```text
@typescript-eslint/no-unused-vars
```

instead of ESLint's normal JavaScript unused-variable rule.

Variables or parameters beginning with `_` may intentionally remain unused.

Example:

```ts
function example(_unusedValue: string) {}
```

---

# Prettier

Prettier handles code formatting.

It is deliberately separate from ESLint.

Think of their responsibilities as:

```text
Prettier → how code looks
ESLint   → suspicious/problematic code
```

Prettier configuration lives in:

```text
prettier.config.js
```

The current formatting conventions include:

```text
Semicolons: yes
Quotes: double
Indentation: 2 spaces
Maximum line width: 100
Line endings: LF
Trailing commas: enabled
```

The Tailwind Prettier plugin is also enabled so Tailwind classes are automatically sorted.

---

# EditorConfig

`.editorconfig` defines basic file conventions that editors can understand independently of Prettier.

It controls things such as:

```text
UTF-8 encoding
LF line endings
2-space indentation
final newlines
trailing whitespace
```

Think of the difference as:

```text
EditorConfig
→ basic file/editor conventions

Prettier
→ actual source-code formatting
```

---

# VS Code Setup

The repository contains:

```text
.vscode/settings.json
.vscode/extensions.json
```

These provide project-specific VS Code configuration.

Recommended extensions include:

- ESLint
- Prettier
- Error Lens
- Tailwind CSS IntelliSense

The workspace also tells VS Code to use the project's locally installed TypeScript version rather than silently using a different global/editor version.

Using the project's TypeScript version keeps the editor and command-line type checker consistent.

---

# Node Version

The project uses:

```text
.nvmrc
```

to define the preferred Node version.

With NVM installed:

```bash
nvm use
```

switches to the project's Node version.

If that version is not installed:

```bash
nvm install
```

installs the version specified by `.nvmrc`.

`package.json` also contains a Node engine requirement:

```text
>=24 <25
```

The difference is:

```text
.nvmrc
→ tells NVM which development version to use

package.json engines
→ describes which Node versions the project supports
```

---

# Continuous Integration

The template includes a GitHub Actions CI workflow:

```text
.github/workflows/ci.yaml
```

CI stands for:

```text
Continuous Integration
```

The workflow runs when:

- code is pushed to `main`
- a pull request targets `main`

GitHub creates a temporary Ubuntu environment and performs the following process:

```text
Checkout repository
        ↓
Setup Node from .nvmrc
        ↓
Restore/use npm cache
        ↓
npm ci
        ↓
npm run check
```

### `npm ci`

CI uses:

```bash
npm ci
```

instead of:

```bash
npm install
```

`npm ci` installs dependencies exactly according to `package-lock.json`, making automated builds more reproducible.

### npm caching

The GitHub Action caches npm's package download cache.

It does not simply reuse an old `node_modules` directory.

This speeds up future workflow runs while still performing a clean dependency installation.

---

# Project Validation

The main health-check command is:

```bash
npm run check
```

It runs:

```text
format check
    ↓
ESLint
    ↓
tests
    ↓
TypeScript checking
    ↓
production build
```

Because the commands are joined using `&&`, execution stops as soon as one stage fails.

This gives the project one command for answering:

> Is the repository currently in a valid state?

The same command is used locally and by GitHub Actions.

---

# npm Scripts

| Command                | Purpose                                    |
| ---------------------- | ------------------------------------------ |
| `npm run dev`          | Start the Vite development server          |
| `npm run build`        | Type-check and create the production build |
| `npm run typecheck`    | Run TypeScript without building            |
| `npm run lint`         | Run ESLint                                 |
| `npm run test`         | Start Vitest in development/watch mode     |
| `npm run test:run`     | Run the test suite once                    |
| `npm run format`       | Format files with Prettier                 |
| `npm run format:check` | Check formatting without modifying files   |
| `npm run check`        | Run the complete validation pipeline       |
| `npm run preview`      | Preview the production build locally       |

---

# Starting a New Project

After creating a repository from this template:

```bash
nvm use
npm install
npm run dev
```

Then customize the project-specific information.

At minimum:

1. Change the package name in `package.json`.
2. Change the page title in `index.html`.
3. Build the application structure needed by the project.
4. Add tests as application behavior is created.
5. Run `npm run check` before important pushes.

---

# Suggested Project Structure

Do not create folders merely because they appear in every React tutorial.

Create them when the application actually needs that responsibility.

A project may eventually grow into something similar to:

```text
src/
├── assets/
├── components/
├── hooks/
├── pages/
├── styles/
├── types/
├── utils/
├── App.tsx
└── main.tsx
```

Possible responsibilities:

```text
components/
→ reusable UI components

pages/
→ route-level components

hooks/
→ reusable custom React Hooks

types/
→ shared TypeScript types

utils/
→ small reusable functions

styles/
→ global/shared styling

assets/
→ images, fonts, and other static assets
```

Not every project needs every folder.

Prefer organizing code around actual responsibilities rather than creating abstractions in advance.

---

# Tools: Mental Model

The tooling in this repository can be summarized as:

```text
React
→ build the user interface

TypeScript
→ check types

Vite
→ development server + production build

Tailwind
→ utility-first styling

React Router
→ client-side routing

Lucide
→ icons

Vitest
→ test runner

React Testing Library
→ test React UI behavior

jsdom
→ simulated browser for tests

ESLint
→ code-quality analysis

Prettier
→ code formatting

EditorConfig
→ basic editor/file conventions

NVM / .nvmrc
→ Node version consistency

GitHub Actions
→ automated CI checks
```

---

# What Is Intentionally Not Included

The template avoids installing libraries that are not needed by every React application.

Examples include:

```text
Redux / Zustand
TanStack Query
Axios
React Hook Form
Zod
component libraries
Playwright
Storybook
MSW
```

These should be added when a project's requirements justify them.

The template should remove repetitive setup without deciding the architecture of every future application.

---

# Before Committing

A useful final check is:

```bash
npm run check
```

If it passes, the project has successfully passed:

```text
formatting
linting
tests
type checking
production build
```

This does not prove the application is bug-free, because apparently software engineering was not going to be allowed that luxury, but it catches several major categories of problems automatically.
