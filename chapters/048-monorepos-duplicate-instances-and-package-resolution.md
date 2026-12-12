# 048 — Monorepos, duplicate instances, and package resolution

A monorepo can contain an app, a component library, and several packages that all use styled-components. If the browser loads two runtime copies, each copy may manage a different stylesheet context. Symptoms include duplicate style tags, warnings about multiple instances, missing theme values, inconsistent generated IDs, or styles that work in one package but fail when linked locally.

The goal is not simply “dedupe everything.” The goal is to make the application and its component libraries resolve one compatible runtime instance at runtime.

## 1. Why duplicate runtimes cause problems

A component library can declare styled-components as a normal dependency and bundle or install its own private copy. The app then has one copy and the library has another. Each copy may have its own context, sheet, and internal component metadata.

A `ThemeProvider` from copy A may not provide context to a styled component created by copy B. SSR may collect rules from one instance while another instance injects them elsewhere. The output can look inconsistent even though every component appears to import from the same package name.

## 2. Package roles: peer dependency versus development dependency

For a reusable React component library, styled-components is generally expected to be provided by the consuming application. The library should declare it as a `peerDependency` so that the app chooses the shared runtime version, and as a `devDependency` for local development and tests.

Illustrative package metadata:

```json
{
  "peerDependencies": {
    "react": ">=18",
    "react-dom": ">=18",
    "styled-components": "^6.0.0"
  },
  "devDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "styled-components": "^6.0.0"
  }
}
```

Use peer ranges supported by your actual library and tested matrix. Do not copy the versions above blindly. If the package supports native, list the appropriate peers for that platform too. Chapter 049 covers publishing guidance.

## 3. Prevent bundling the runtime into a library

A package bundler should usually externalize `react`, `react-dom`, and `styled-components` for a component library. Otherwise, the built library may embed its own runtime even when the package metadata lists a peer dependency.

Conceptual Rollup-style configuration:

```ts
export default {
  // ...input, output, plugins
  external: ['react', 'react-dom', 'styled-components'],
};
```

The exact configuration depends on your bundler. Also check deep imports and native entry points such as `styled-components/native`; ensure the bundler does not accidentally inline another copy.

## 4. Inspect dependency resolution

Use your package manager to inspect the dependency tree and versions:

```bash
npm ls styled-components
pnpm why styled-components
yarn why styled-components
```

Choose the command for your package manager. Multiple installed copies are a warning sign, but not all duplicate files automatically become duplicate browser runtimes: a package may resolve the same root instance or a test-only copy may be isolated. Inspect the actual app bundle and module resolution.

In workspaces:

- Keep one intentional version policy across packages.
- Prefer workspace dependencies and the package manager's supported dedupe/resolution controls.
- Avoid manual symlink tricks that make the library resolve a different package than the app.
- Test the built library from a real example app, not only via source aliases.

## 5. Linked packages and local development

`npm link`, `yarn link`, and custom symlinks can make module resolution surprising. A linked library may resolve dependencies from its own directory instead of the consuming app. This can create a second styled-components runtime even when the published package works correctly.

Safer options include:

- Use a workspace monorepo so packages share the package manager's dependency graph.
- Test a packed tarball (`npm pack`) in a clean example app.
- Configure the bundler to resolve styled-components from the app root where appropriate.
- Keep peer dependencies external when building the library.

Do not assume a local link reproduces the final published install.

## 6. Check SSR and context boundaries

If a theme seems to disappear in a nested package, check whether the provider and component import resolve to the same runtime. If a server registry does not capture a library's styles, check whether the library bundles a private copy or uses a different styled-components version.

Use one clear framework integration point for SSR. A registry from one runtime cannot reliably collect styles emitted by a separate hidden runtime copy.

## 7. Exercises with answers

### Exercise 1: Pick the dependency type

A reusable UI package needs styled-components while developing but expects the host app to supply it. Which package fields are appropriate?

**Answer:** List it as a peer dependency for consumers and a dev dependency for the package's own development/test environment. Avoid a regular runtime dependency if that would install a private copy for the consumer.

### Exercise 2: Multiple `npm ls` entries

`npm ls styled-components` shows two versions. Does this prove the app ships two runtime copies?

**Answer:** Not by itself. Inspect how the app and library resolve and bundle the package. But the duplication is a warning that should be explained and tested.

### Exercise 3: Theme context fails in a linked package

A theme works in app components but not in a linked component library. What should you inspect?

**Answer:** Check whether the app and linked library import the same runtime instance, whether the library bundles styled-components, and whether the peer dependency and bundler external configuration are correct.

### Exercise 4: Test a published artifact

Why pack the library and install it in an example app?

**Answer:** It validates the actual packaged files, exports, peers, and build output. A workspace alias or symlink can hide packaging and module-resolution problems.

## 8. Challenge: verify one runtime

Create a small consumer app for your component package. Build the package, install its packed artifact, inspect the dependency tree and browser bundle, and render a themed component under the app's provider. Confirm there is one runtime instance shared by host and library and that SSR collects the library's styles.

**Example acceptance checklist:** The package lists styled-components as a peer, the build externalizes it, the app resolves one compatible runtime, no multiple-instance warning appears, and a theme-dependent component renders correctly during direct server load and client navigation.

## Key takeaways

- Duplicate styled-components runtimes can split context and stylesheet state.
- Component libraries should usually peer-depend on the runtime and externalize it in their bundle.
- Inspect both dependency graphs and produced bundles.
- Linked development installs can behave differently from packed/published installs.
- Verify context and SSR through a real consumer app.

## References

- [styled-components FAQ: Multiple instances](https://styled-components.com/docs/faqs#why-am-i-getting-a-warning-about-several-instances-of-module-on-the-page)
- [styled-components FAQ: npm/yarn link issues](https://styled-components.com/docs/faqs#how-can-i-fix-issues-when-using-npm-link-or-yarn-link)
- [styled-components FAQ: library authors](https://styled-components.com/docs/faqs#i-am-a-library-author-should-i-bundle-styled-components-with-my-library)
- [npm: peerDependencies](https://docs.npmjs.com/cli/configuring-npm/package-json#peerdependencies)
- [Rollup: external dependencies](https://rollupjs.org/configuration-options/#external)
