# 054 — Capstone: server rendering and production readiness

In this final implementation capstone, you will prepare a styled-components application for production server rendering. The goal is to deliver HTML with the CSS it needs, hydrate without mismatches, support streaming or framework registries correctly, and validate the production output.

This chapter gives a framework-neutral extraction example and a checklist for framework integrations. Do not mix integration patterns: use the supported integration for your framework and version.

## Project goals

- Server-render a styled route with CSS in the initial HTML.
- Scope stylesheet state to one request or registry instance.
- Ensure server and browser use compatible versions and compiler settings.
- Verify hydration and route transitions.
- Document CSP and runtime requirements.

## Step 1: Establish the compatibility baseline

Record the exact versions of React, React DOM, styled-components, the framework, and the compiler plugin. Confirm peer dependencies and runtime support in official docs. Make a clean production build before changing the SSR path.

Check that the app has a single styled-components runtime. In a monorepo, inspect package resolution and externalization (Chapter 048). A registry cannot collect styles from a separate hidden copy of the library.

## Step 2: Framework-neutral request-scoped extraction

For a custom `renderToString` server, create a `ServerStyleSheet` inside the request's render function:

```tsx
import { renderToString } from 'react-dom/server';
import { ServerStyleSheet } from 'styled-components';
import { App } from './App';

export function renderRequest() {
  const sheet = new ServerStyleSheet();

  try {
    const html = renderToString(sheet.collectStyles(<App />));
    const styles = sheet.getStyleElement();
    return { html, styles };
  } finally {
    sheet.seal();
  }
}
```

The HTTP server should place the returned style elements in the document head and the HTML inside the root element using a framework-safe escaping/serialization method. Do not concatenate untrusted HTML strings. If rendering throws, let the framework handle the error response; `finally` still seals the sheet.

This is a simplified extraction example, not a complete HTTP server. Follow the official integration for the framework you use. The sheet must be fresh for each request; never store it in a shared global variable.

## Step 3: Use the framework integration

For Next.js App Router, use the registry pattern described in Chapter 037, updated against the current Next.js and styled-components docs. For a Pages Router app, the setup differs and typically uses the compiler setting plus document-level style collection. Other frameworks have their own integration or plugin.

The integration should ensure styles are inserted before the content that uses them. With streaming, later chunks may add more style rules, so use the supported streaming/registry mechanism rather than a one-time string extraction copied from a non-streaming example.

## Step 4: Configure deterministic component IDs

Use the framework's supported styled-components compiler transform or Babel/SWC plugin when required by your SSR architecture. The server and browser must agree on component IDs and generated class names. Avoid disabling SSR identifiers unless you have a tested reason.

Also ensure:

- Server and browser resolve compatible package versions.
- The app uses the same transform configuration in all relevant build paths.
- Styled component declarations are at module scope.
- Initial render values are deterministic.

See Chapters 039 and 040 for build metadata.

## Step 5: Add a representative route

```tsx
import styled from 'styled-components';

const Shell = styled.main`
  max-width: 64rem;
  margin-inline: auto;
  padding: 2rem;
`;

const Banner = styled.aside`
  padding: 1rem;
  border-inline-start: 4px solid #15803d;
  background: #f0fdf4;
`;

export function ReportPage() {
  return (
    <Shell>
      <h1>Quarterly report</h1>
      <Banner role="status">The report is ready.</Banner>
    </Shell>
  );
}
```

The route is intentionally deterministic: it does not read `window`, random values, or local storage during the initial render. Render it directly on the server and inspect that the HTML contains the style tags matching the generated classes.

## Step 6: Plan nonce and Content Security Policy

If your CSP requires a nonce for style tags, follow the exact styled-components and framework documentation for your version. Provide the nonce through the supported mechanism, such as a manager or server sheet option where applicable, and ensure it is per response. Never hardcode one nonce into source code or reuse it across requests.

Test the deployed CSP in a real browser. A page that renders styles only because `unsafe-inline` is broadly allowed may not meet your security policy.

## Step 7: Production verification

Run the project's production build and start command, then inspect a direct route load. Verify:

1. The HTML response includes the route content and relevant styles.
2. No unstyled frame appears before hydration.
3. The browser console has no hydration mismatch or duplicate-runtime warning.
4. Route transitions and suspense/streaming boundaries retain styles.
5. A second simultaneous request has isolated styles and nonce values.
6. CSP allows only the intended style behavior.
7. Browser support and CSS output meet your product target.

Capture a browser trace or screenshot for a known route if visual regression testing is available.

## Step 8: Exercises with answers

### Exercise 1: Scope the sheet

Where should `new ServerStyleSheet()` be called in a custom request handler?

**Answer:** Inside the request/render function so each server request receives isolated mutable stylesheet state.

### Exercise 2: Seal on errors

Why is `sheet.seal()` in a `finally` block?

**Answer:** So cleanup occurs whether rendering and extraction succeed or throw. The sheet should be sealed after the styles have been read.

### Exercise 3: Class mismatch

The server emits one class, but the browser hydrates with another. Name three checks.

**Answer:** Compare compiler transform settings, package versions/runtime copies, and dynamic values that differ between server and client. Also verify that components are not defined inside render functions.

### Exercise 4: CSP nonce

Can an application reuse one nonce forever to avoid changing its server setup?

**Answer:** No. A CSP nonce should be generated for the response according to the server's security design and supplied through the framework/library's supported API. A hardcoded reusable value defeats the protection.

## Final challenge: production-readiness release gate

Write a release checklist for one styled route. Test a clean production build, direct server request, hydration, CSS registry, package deduplication, CSP, and two simultaneous requests. Record the exact tested versions and the official integration URL in the repository's operations notes.

**Example completion evidence:** “Build passes on the documented framework versions. Direct HTML contains server styles, hydration has no class mismatch, the CSP nonce is unique per request, and the browser test confirms no FOUC on a hard refresh. Dependency inspection confirms a single runtime.”

## Key takeaways

- Server stylesheet state must be isolated per request or registry instance.
- Use the integration for your framework/version, especially for streaming and App Router.
- Deterministic compiler IDs and initial render output support correct hydration.
- CSP nonce setup must follow the framework's security model.
- Verify production HTML, browser hydration, concurrency, and direct route loads.

## References

- [styled-components: Server-side rendering](https://styled-components.com/docs/advanced#server-side-rendering)
- [styled-components: Security and CSP nonce](https://styled-components.com/docs/advanced#security)
- [Next.js: CSS-in-JS integration](https://nextjs.org/docs/app/guides/css-in-js)
- [React DOM: Server APIs](https://react.dev/reference/react-dom/server)
