# 050 — Stylelint, editor support, and developer tooling

Good tooling makes styled-components easier to write and review without changing the runtime behavior of your application. Syntax highlighting helps you read CSS inside JavaScript templates; Stylelint catches CSS mistakes; compiler plugins improve component names, SSR consistency, and minification.

Treat each tool as a separate piece. An editor extension does not compile CSS, a linter does not run in the browser, and a compiler transform does not replace runtime styling.

## 1. Add syntax highlighting

CSS lives inside JavaScript tagged template literals. Without editor support, the editor may color the whole template as plain text and miss CSS completions. Install a maintained extension or language integration for your editor that recognizes styled-components templates.

For Visual Studio Code, the official tooling page lists `vscode-styled-components` as one option. Other editors have their own community plugins. Check maintenance status and permissions before adding extensions, especially in managed environments.

Try a small component and confirm the editor highlights CSS properties inside the template and JavaScript expressions outside the CSS portions:

```tsx
const Panel = styled.section`
  padding: 1rem;
  color: ${props => props.theme.colors.text};
`;
```

## 2. Lint CSS in tagged templates

For current Stylelint versions (v15+), the styled-components tooling documentation recommends `postcss-styled-syntax` to parse styled templates, together with a standard configuration. Example config:

```json
{
  "extends": ["stylelint-config-standard"],
  "customSyntax": "postcss-styled-syntax"
}
```

Add a script that targets your JavaScript and TypeScript source:

```json
{
  "scripts": {
    "lint:css": "stylelint \"src/**/*.{js,jsx,ts,tsx}\""
  }
}
```

Use the package manager and version range that match your project. Start with a small set of files, then run the command and review false positives. CSS-in-JS interpolations can make static analysis uncertain: the linter does not execute arbitrary application logic to know every runtime value.

The legacy `stylelint-processor-styled-components` is archived and no longer maintained. Prefer the current syntax package and configuration for modern Stylelint. Do not start a new project on the archived processor.

## 3. Keep linting rules useful

A linter should catch real errors without making every dynamic style impossible to maintain. Useful practice:

- Keep style declarations readable and consistently formatted.
- Use a shared configuration so the team sees the same results.
- Limit suppressions to a narrow rule or line and explain unusual exceptions.
- Avoid auto-fixing rules that change intended cascade behavior without review.
- Run Stylelint in CI so a local editor setup is not the only enforcement.

If interpolation causes a parser error, reduce the example and confirm the syntax package is configured. Avoid adding comments or special processor tags unless the current tool documentation requires them.

## 4. Compiler plugin versus linter

The styled-components Babel or SWC plugin can add SSR identifiers, readable component names, and CSS minification. It runs during the build. Stylelint inspects CSS source and reports rule problems. They solve different problems and can coexist.

For Vite, the current styled-components tooling guide documents an SWC-based React plugin and a compatible styled-components SWC plugin, as well as a Babel option for setups that already use Babel. Check tool-version compatibility. For Next.js, use the framework's built-in compiler support. See Chapter 039.

## 5. TypeScript and editor feedback

The package ships its own TypeScript declarations in v6; avoid installing the old community declaration package for v6. Keep theme augmentation in one shared declaration file and verify the project includes it in `tsconfig.json`.

Editor autocomplete is useful, but successful autocomplete does not prove a runtime value is valid CSS. Types and static checks should be followed by a build and browser verification for complex dynamic styles.

## 6. Useful scripts and CI checks

A project might define scripts such as:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint:css": "stylelint \"src/**/*.{js,jsx,ts,tsx}\"",
    "build": "vite build"
  }
}
```

Adjust the build command and file globs for your framework. A CI job can run the same checks developers run locally. Keep CI output actionable: fail on actual errors, surface warnings, and avoid making style linting so noisy that contributors ignore it.

## 7. Exercises with answers

### Exercise 1: Match tool to job

Which tool parses CSS in templates, and which tool adds SSR component IDs at build time?

**Answer:** `postcss-styled-syntax` allows Stylelint to parse styled templates. The styled-components Babel/SWC or framework compiler plugin adds build metadata such as SSR identifiers.

### Exercise 2: Legacy processor

A project template suggests `stylelint-processor-styled-components`. Is it a good choice for a new modern setup?

**Answer:** No. The official tooling guide marks it archived and recommends Stylelint v15+ with `postcss-styled-syntax` when possible.

### Exercise 3: Linter parse error

Stylelint reports invalid CSS at a dynamic interpolation. What should you check before disabling the whole rule set?

**Answer:** Confirm the custom syntax is configured and reduce the interpolation to understand the parser limitation. Add only a narrow suppression if the source is valid and cannot be represented to the parser.

### Exercise 4: Build versus lint

The linter passes, but the page has a class mismatch during hydration. Which tool area should you investigate?

**Answer:** The runtime/framework SSR integration and build transform configuration, not the CSS linter. Check server/client identifiers and registry setup.

## 8. Challenge: bootstrap a team toolchain

Add editor syntax highlighting, Stylelint with the current styled-components custom syntax, and the framework-supported compiler transform. Add `lint:css`, typecheck, and build scripts to CI. Document how to fix one representative lint error and how to add a narrow suppression.

**Example success criteria:** CSS inside templates is highlighted, the linter catches an invalid property, dynamic styles have no blanket suppression, the production build uses one supported compiler path, and CI runs the same checks as local development.

## Key takeaways

- Editor highlighting, linting, typechecking, and compiler transforms have different jobs.
- Use `postcss-styled-syntax` with modern Stylelint; the older processor is archived.
- Keep dynamic interpolation suppressions narrow and explained.
- Use framework-supported Babel/SWC setup and verify version compatibility.
- Make CI run clear, repeatable checks.

## References

- [styled-components: Stylelint tooling](https://styled-components.com/docs/tooling#stylelint)
- [styled-components: Syntax highlighting](https://styled-components.com/docs/tooling#syntax-highlighting)
- [postcss-styled-syntax](https://github.com/hudochenkov/postcss-styled-syntax)
- [Stylelint documentation](https://stylelint.io/)
- [styled-components: Tooling overview](https://styled-components.com/docs/tooling)
