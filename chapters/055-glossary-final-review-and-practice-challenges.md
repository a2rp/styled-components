# 055 — Glossary, final review, and practice challenges

This final chapter gathers the vocabulary used throughout the course, gives you a review path, and provides solved challenges that combine the major ideas. Use the glossary as a quick reference, then return to the chapter that covers any topic in depth.

## Glossary

- **Accessibility:** Designing controls and content so people with different abilities can perceive, operate, and understand them.
- **Attribute selector:** A CSS selector that matches an element based on an attribute, such as `[data-size='large']`.
- **Babel/SWC transform:** A build-time tool that rewrites source code and can attach styled-components metadata for SSR, debugging, or minification.
- **Cascade:** The browser's process for deciding which CSS declarations apply when rules overlap.
- **Class name:** A string on an element that connects it to generated CSS rules. Treat generated values as implementation details.
- **Component ID:** Build/runtime metadata identifying a styled component consistently, especially across server and browser builds.
- **CSS custom property:** A variable declared as `--name` and read with `var(--name)`, which can participate in the CSS cascade.
- **Design token:** A named design value such as a semantic color, spacing step, or radius.
- **Display name:** A human-friendly component label for React DevTools and debugging output.
- **FOUC:** A flash of unstyled content, where HTML appears before its styles are present or applied.
- **Interpolation:** A JavaScript expression inserted into a styled template literal.
- **Polymorphic `as` prop:** A styled component feature that changes the rendered element. Use it only when the selected element's semantics match the behavior.
- **React Server Component (RSC):** A component rendered on the server without its own client-side component JavaScript. It cannot rely on client context in the same way as a Client Component.
- **Registry:** A framework integration that collects generated styles and inserts them into server-rendered or streamed HTML.
- **SSR:** Server-side rendering; HTML and often CSS are generated on the server before browser hydration.
- **StyleSheetManager:** A provider that configures style processing for a component subtree, such as plugins, prop forwarding, nonce, or sheet target.
- **Stylis:** The CSS processor used by styled-components v6 to parse and transform styles.
- **Transient prop:** A styling-only prop prefixed with `$`, which styled-components should not forward to the rendered element.
- **ThemeProvider:** A React context provider that makes a theme object available in a client React tree. Use CSS variables or the supported theme API for server component styling.
- **Variant:** A finite named style state, such as `primary`, `secondary`, or `warning`.

## A final review path

To review the course efficiently:

1. **Core component model:** Chapters 001–010 introduce styled components, templates, props, composition, and selectors.
2. **Reusable patterns and theming:** Chapters 011–025 cover variants, helpers, global styles, responsive rules, animation, and design tokens.
3. **Type safety, accessibility, and testing:** Chapters 026–036 cover refs, TypeScript, accessibility, testing, performance, and project structure.
4. **Frameworks and production:** Chapters 037–051 cover Next.js, RSC, tooling, plugins, security, native, migration, troubleshooting, monorepos, publishing, and maintenance.
5. **Apply the ideas:** Chapters 052–054 contain project capstones for a UI library, dashboard, and SSR release.

## Final review questions with answers

### Question 1: When does a component need `'use client'`?

**Answer:** When it uses client-only React features such as state, effects, event handlers, browser APIs, or client context. A static styled component can often remain a Server Component.

### Question 2: How should internal style flags be named?

**Answer:** Use transient props such as `$tone` and `$size`, or a deliberate, tested `shouldForwardProp` policy. Keep real DOM behavior and accessibility props intact.

### Question 3: How do you theme styles in an RSC-compatible way?

**Answer:** Use CSS custom properties or the `createTheme` API available in the supported version. `ThemeProvider` depends on React context and is not a theme source in a Server Component render.

### Question 4: What is the purpose of a server registry?

**Answer:** Collect style rules during a server render and insert their style elements into the response before or along with the markup that uses them. Keep its sheet state isolated per render/request.

### Question 5: Should tests assert generated class strings?

**Answer:** Usually no. Assert accessible behavior and semantic output; use a CSS-aware matcher such as `toHaveStyleRule` for rules. Generated hashes can change with source and compiler updates.

### Question 6: What can cause duplicate-runtime problems?

**Answer:** A component library bundling its own styled-components copy, incompatible workspace resolution, or linked packages loading a separate runtime. Use peer dependencies and externalize the runtime where appropriate.

### Question 7: Should you adopt a pre-release major version automatically?

**Answer:** No. Verify its release channel, peer requirements, migration guide, framework support, and actual need. Evaluate it in an isolated branch with rollback steps.

## Practice challenge 1: a semantic button

Build a button with `primary` and `quiet` variants, a disabled state, and visible keyboard focus. Styling props must not leak to the DOM.

**One answer:** Use a real `<button>`, transient `$variant`, native `disabled`, and `&:focus-visible`. Test the accessible name, disabled state, absence of a `variant` HTML attribute, and focus rule.

## Practice challenge 2: a theme token

Create a card that uses a semantic surface token and responds to light/dark mode without two separate card implementations.

**One answer:** Define a CSS variable-backed token, use it in the card's background declaration, and set the token in light and dark root scopes or the supported `createTheme` mechanism. Verify contrast in both themes.

## Practice challenge 3: an untrusted numeric value

A service sends a completion percentage for a progress meter. How should it reach CSS?

**One answer:** Parse as a finite number, default invalid input, clamp it between 0 and 100, and place only the validated percentage in a CSS custom property. Keep CSS declarations in trusted source code.

## Practice challenge 4: diagnose a hard-refresh flash

A route is styled after in-app navigation but not on a direct URL load. Give a safe investigation order.

**One answer:** Inspect the direct server response and style tags; verify the framework registry and route boundary; verify compiler configuration and package versions; inspect duplicate runtime resolution; check deterministic server/client output; then evaluate CSS order and theme state.

## Practice challenge 5: prepare a library release

A UI package works in a workspace but not after publish. What should you validate?

**One answer:** Inspect its packed artifact, `exports`, included files, generated types, peer dependencies, and bundler externals. Install the tarball in a clean app, confirm one styled-components runtime, then test theme, SSR, and public imports.

## Final capstone: your production checklist

Before releasing a styled-components application or library, confirm:

- [ ] The package and framework versions are documented and supported.
- [ ] Styled components are declared outside render functions.
- [ ] The component structure is semantic and keyboard/screen-reader accessible.
- [ ] Themes and variants are explicit, typed, and bounded.
- [ ] Untrusted values are validated before they influence CSS.
- [ ] The correct SSR registry is in place and styles appear on direct loads.
- [ ] Server and browser builds use compatible transforms and one runtime instance.
- [ ] Production build, tests, and visual checks pass.
- [ ] CSS linting and TypeScript checks run in CI.
- [ ] Library consumers have clear peer dependencies and supported exports.
- [ ] Any prerelease or alpha dependency has an explicit decision and rollback path.

Completion is not only “the page looks right on my machine.” It means the behavior is understandable, accessible, tested, reproducible, and documented for the next maintainer.

## References

- [styled-components documentation](https://styled-components.com/docs)
- [styled-components API reference](https://styled-components.com/docs/api)
- [React documentation](https://react.dev/)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
- [MDN CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
