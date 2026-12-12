# 049 — Publishing components and library-author guidance

A component library should make it easy for an application to consume your components without accidentally installing a second styling runtime or receiving broken styles. This chapter covers packaging choices that matter when publishing a library built with styled-components.

## 1. Decide what your package promises

Before publishing, document:

- Which styled-components major versions are supported.
- Which React and React DOM versions are supported.
- Whether you support React Native, and which entry point it uses.
- Whether consumers must configure SSR or a compiler transform.
- Which CSS features, browsers, and frameworks you test.
- Whether a theme provider or design tokens are part of the public API.

Your peer dependency range and examples should match this tested promise. Do not claim compatibility based only on successful local compilation.

## 2. Declare runtime peers and keep the package lean

A React UI package normally declares React and styled-components as peer dependencies, and as dev dependencies for its own tests and local examples. The consumer application supplies the shared runtime. Confirm exact versions based on the matrix you actually test.

Do not bundle React or styled-components into a library bundle unless there is a carefully justified distribution model. Externalizing them reduces duplicate-runtime risk. See Chapter 048.

## 3. Export a small, stable API

Use package exports to define supported public entry points instead of exposing internal file paths by accident:

```json
{
  "name": "@example/ui",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./tokens": {
      "types": "./dist/tokens.d.ts",
      "import": "./dist/tokens.js"
    }
  },
  "peerDependencies": {
    "react": "<tested-range>",
    "react-dom": "<tested-range>",
    "styled-components": "<tested-range>"
  }
}
```

The placeholders above are intentional; replace them with real tested ranges and match your CommonJS/ESM strategy. If publishing native components, document and export that entry point intentionally. Keep internal files private unless you want to support them as public API.

## 4. Make component contracts semantic and typed

Prefer exports that communicate use and preserve native HTML semantics:

```tsx
export interface AlertProps {
  tone?: 'info' | 'success' | 'warning';
  children: React.ReactNode;
}

export function Alert({ tone = 'info', children }: AlertProps) {
  return <AlertRoot data-tone={tone} role="status">{children}</AlertRoot>;
}
```

Use transient props for style-only values. Do not leak internal style props into consumers' DOM. Provide polymorphic `as` APIs only when you can type and test them safely; semantic behavior still belongs to the chosen element.

## 5. Document theme and CSS assumptions

If components expect theme tokens, publish the token shape and defaults. If the library supports both a default appearance and consumer theming, document how missing theme values are handled. Do not assume a `ThemeProvider` works in every rendering environment; RSC has different context limits (Chapter 038).

Avoid globally resetting a consumer's CSS without a clear opt-in. Global styles can affect an entire application. If they are needed, provide a separate export or provider and document its effect.

## 6. SSR and build integration

A component library does not usually own the host framework's root SSR registry. Document which integration the app should use and provide an example that matches the current versions you test. Do not embed server-specific setup into a browser-only package entry.

Build output should:

- Externalize peer runtimes.
- Preserve the public module format and type declarations.
- Avoid duplicate styled-components copies.
- Include any CSS or assets required by components.
- Work from a packed artifact, not only from workspace source aliases.

## 7. Test the package consumers receive

Use a consumer fixture to install the package tarball and test:

- Module imports and type declarations.
- Peer dependency installation and version range.
- Rendered DOM and forwarded props.
- Theme behavior under the consumer's provider.
- SSR extraction and hydration.
- CSS when bundled by a supported framework.

A source-level unit test cannot catch a missing `dist` file or broken `exports` map. Run `npm pack --dry-run` or pack the tarball and install it in a minimal consumer app.

## 8. Exercises with answers

### Exercise 1: Choose dependency declarations

Why should a reusable UI package usually make styled-components a peer dependency?

**Answer:** The consuming application should provide the shared runtime so the library does not bring a second context/stylesheet instance. Keep it as a dev dependency too for library development and tests.

### Exercise 2: Public file path

A consumer imports `@example/ui/dist/internal/colors.js`. What does that suggest?

**Answer:** The package does not clearly define or document its public API, or the consumer is relying on an internal path. Use package exports to make supported entry points explicit.

### Exercise 3: Global reset

Why should a library avoid silently injecting a global CSS reset?

**Answer:** It changes styles outside the library's components and can conflict with the host app. Make global CSS explicit and document its scope.

### Exercise 4: Validate packaging

Why test an npm tarball rather than only a workspace import?

**Answer:** A workspace can bypass the built output, package exports, missing files, and peer dependency behavior. A packed install approximates what a real consumer receives.

## 9. Challenge: publish-ready checklist

Prepare a small component library for a test release. Add a tested peer matrix, externalize peers, define exports, generate type declarations, document the host SSR setup, pack the library, install it in a clean fixture, and verify SSR plus client rendering.

**Example acceptance note:** “The fixture installs the tarball without a private styled-components runtime. `Alert` renders with the host theme, package types compile, and the framework's root registry includes its server styles. Only documented entry points resolve.”

## Key takeaways

- Treat peer ranges and exports as promises to consumers.
- Externalize shared runtimes and test for duplicate copies.
- Keep global CSS and theme requirements explicit.
- Test the actual packed artifact in a consumer fixture.
- Document supported framework and SSR integration clearly.

## References

- [styled-components FAQ: Library authors](https://styled-components.com/docs/faqs#i-am-a-library-author-should-i-bundle-styled-components-with-my-library)
- [npm: package.json exports](https://docs.npmjs.com/cli/configuring-npm/package-json#exports)
- [npm: peerDependencies](https://docs.npmjs.com/cli/configuring-npm/package-json#peerdependencies)
- [Node.js: Packages and conditional exports](https://nodejs.org/api/packages.html#exports)
