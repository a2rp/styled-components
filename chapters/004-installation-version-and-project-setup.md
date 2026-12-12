# Chapter 004: Installation, Version, and Project Setup

This chapter installs styled-components into a React project and teaches you how to check what you installed. Version checks matter because a package's APIs and setup instructions can change between major releases.

## Start with a React project

If you already have a React application, use its existing package manager and skip to installing styled-components. For a new practice project, Vite offers a straightforward starter. This command creates a TypeScript React project:

~~~sh
npm create vite@latest reading-list -- --template react-ts
cd reading-list
npm install
npm run dev
~~~

The exact starter prompts can change as Vite evolves. Follow the prompts if the command asks questions. Open the local URL printed by the development server, then confirm the starter page loads before adding another dependency.

The same idea with a JavaScript React template:

~~~sh
npm create vite@latest reading-list -- --template react
~~~

Use one package manager per project. If the repository has package-lock.json, use npm. If it has pnpm-lock.yaml, use pnpm. If it has yarn.lock, use Yarn. Mixing lockfiles can make teammates and automated builds install different dependency trees.

## Install styled-components

For npm:

~~~sh
npm install styled-components
~~~

For pnpm:

~~~sh
pnpm add styled-components
~~~

For Yarn:

~~~sh
yarn add styled-components
~~~

The package is a runtime dependency because the application imports it while rendering components. Do not put it only in development dependencies for an app that uses it in production.

## Verify the installed version

Check the installed package:

~~~sh
npm ls styled-components
~~~

You can also inspect the package manifest:

~~~sh
npm view styled-components version
~~~

The first command tells you what the current project resolved. The second asks the package registry for its current published version and may differ from your lockfile. Use the first one when checking which API your app actually runs.

For this course, treat stable v6 as the normal learning baseline. The official documentation may also describe v7 alpha features. Do not install an alpha or prerelease merely because it is newer. Use a prerelease only when the project intentionally accepts prerelease risk and has tests for the APIs it depends on. Chapter 046 explains version upgrades and prerelease evaluation in more detail.

## TypeScript support

Current styled-components v6 releases include their TypeScript declarations. In a new v6 project, you generally do not need to install the community @types/styled-components package. Older projects using v5 may have relied on that separate package, so check the installed major version before removing or adding type packages.

Inspect the dependency tree:

~~~sh
npm ls styled-components @types/styled-components
~~~

If TypeScript reports that it cannot find declarations, first verify:

1. Which major version is installed.
2. Whether the project actually installed the dependency in the workspace where the source file lives.
3. Whether an old community type package is conflicting with the current package declarations.
4. Whether the editor has refreshed after dependency changes.

Do not fix a version mismatch by installing every available type package. Match the types to the library generation documented by your project.

## A clean source layout

A small project might use this structure:

~~~text
src/
  App.tsx
  main.tsx
  components/
    ReadingCard.tsx
  styles/
    GlobalStyles.ts
~~~

The exact folders are a team choice. The important part is that shared components have clear ownership and are not duplicated across screens. A single component's styles can live in the same file as that component; reusable themes or global rules can have a dedicated location.

## Make a minimal import check

Before writing a component, confirm the package resolves from your source code:

~~~tsx
import styled from "styled-components";

export function ImportCheck() {
  return <p>styled-components is installed.</p>;
}
~~~

This example only checks module resolution; it does not yet create a styled component. Chapter 005 introduces the actual styled declaration.

Now run the project checks:

~~~sh
npm run dev
npm run build
~~~

The development server verifies that the application starts. The production build verifies that the bundler can compile the project. A successful build does not prove that every visual state or server-rendering path is correct, but it catches basic dependency and syntax problems early.

## Common setup problems

### The import cannot be resolved

Confirm that the install command ran in the app directory containing the relevant package.json. Check the installed package with the package manager. In a monorepo, install it in the correct workspace or declare it in the package that imports it.

### The editor cannot find TypeScript declarations

Confirm the package version and the location of node_modules. Restart the TypeScript server in the editor only after checking the actual dependency tree. For v6, declarations are bundled with the package; legacy v5 projects need version-appropriate guidance.

### The install changed many packages

Review the lockfile diff. Installing a new dependency can update the dependency tree, but large unrelated updates may indicate that a different package manager or lockfile was used. Restore unintended changes and repeat with the project's established manager.

### Two versions appear in the dependency tree

Run the package manager's dependency inspection command and identify which package introduces the second copy. Multiple runtime instances can cause styling context or stylesheet problems. Do not force a resolution until you understand compatibility; Chapter 048 discusses this case.

## Exercises

### Exercise 1: Choose the install command

Your repository contains pnpm-lock.yaml. Which command should you use to add styled-components?

**Answer:** Use pnpm add styled-components. Keeping the existing package manager preserves the repository's intended lockfile workflow.

### Exercise 2: Runtime or development dependency?

Your React app imports styled-components while rendering pages. Should the package be installed as a runtime dependency or only as a development dependency?

**Answer:** It should be a runtime dependency because the deployed app imports it when rendering. A tool used only during local development, such as a linter, is a typical development dependency.

### Exercise 3: Find the real installed version

Why is npm ls more useful than a web search when deciding whether your project uses v5 or v6?

**Answer:** npm ls reports the version resolved in the current project dependency tree. A web search may show the latest published version, which is not necessarily the one installed or locked by the project.

### Exercise 4: Diagnose the workspace

You ran the install command from the repository root, but the importing app is inside packages/web. What should you check?

**Answer:** Check the monorepo's workspace configuration and declare or install the dependency for the package that imports it. Installing only at an unrelated directory may not make the module an explicit dependency of the app package.

## Challenge: Create a reproducible setup record

Write down the package manager, installed styled-components major version, development command, and production build command for your app.

**Sample solution:**

~~~text
Package manager: npm, using package-lock.json
styled-components: v6, verified with npm ls styled-components
Development: npm run dev
Production build: npm run build
~~~

Commit the lockfile with the application changes. A teammate should be able to install from the repository and get a compatible dependency tree without guessing which package manager you used.

## Key takeaways

- Install styled-components in the React workspace that imports it.
- Keep one package manager and its lockfile for the project.
- Verify the installed version locally before following version-specific docs.
- v6 includes its TypeScript declarations; older majors may have different guidance.
- Run both the development server and production build after setup.

## References

- [Styled Components: Installation and basics](https://styled-components.com/docs/basics)
- [Styled Components: TypeScript](https://styled-components.com/docs/api#typescript)
- [Styled Components: FAQs and migration notes](https://styled-components.com/docs/faqs)
- [Vite: Getting Started](https://vite.dev/guide/)
