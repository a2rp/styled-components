# 037 — Next.js App Router and server-rendering integration

This chapter connects `styled-components` to the Next.js App Router. We will first understand why server-rendered HTML needs its CSS collected, then add a registry, enable the compiler option, and verify the result.

> **Version note:** This walkthrough follows the current Next.js App Router guide for `styled-components` 6 or newer (checked December 2026). Next.js and `styled-components` evolve independently. Recheck the official integration guide when upgrading either dependency. The older Pages Router setup is different and is not shown here.

## What you will learn

- How server rendering and streaming affect generated CSS.
- Why a style registry is needed in the App Router.
- How to enable the Next.js styled-components compiler transform.
- Where to place the registry and how to test it.
- Common hydration, missing-style, and runtime problems.

## 1. The problem: HTML can arrive before client JavaScript

Next.js can render a route on the server and send HTML to the browser. This is useful for fast first paint, search indexing, and content that should be visible before React hydrates. But a styled component also creates CSS rules. Those rules must be collected and inserted into the response before the browser paints the matching elements.

A registry is a small component that owns a `ServerStyleSheet` for the server render. Next.js calls `useServerInsertedHTML` to let the registry add collected style tags to the streamed response. On the client, styled-components takes over after hydration.

Without the integration, a page may briefly show unstyled content, show styles only after navigation, or emit hydration warnings if server and client produce different markup or styles.

## 2. Enable the Next.js compiler option

For a JavaScript project using `next.config.js`, add the styled-components transform:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  compiler: {
    styledComponents: true,
  },
};

module.exports = nextConfig;
```

If the project uses `next.config.mjs`, use ESM syntax instead:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  compiler: {
    styledComponents: true,
  },
};

export default nextConfig;
```

Keep the format that matches your existing config file; do not create two config files. Restart the development server after changing configuration. The transform helps create stable component identifiers and readable output that are useful for server rendering and debugging.

## 3. Create the registry

Create `lib/styled-components-registry.tsx`:

```tsx
'use client';

import React, { useState } from 'react';
import { useServerInsertedHTML } from 'next/navigation';
import { ServerStyleSheet, StyleSheetManager } from 'styled-components';

type Props = {
  children: React.ReactNode;
};

export default function StyledComponentsRegistry({ children }: Props) {
  const [sheet] = useState(() => new ServerStyleSheet());

  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement();
    sheet.instance.clearTag();
    return <>{styles}</>;
  });

  // In the browser, let styled-components manage styles after hydration.
  if (typeof window !== 'undefined') {
    return <>{children}</>;
  }

  // During server rendering, collect rules in this render's sheet.
  return <StyleSheetManager sheet={sheet.instance}>
    {children}
  </StyleSheetManager>;
}
```

### Read the important parts

1. `'use client'` makes the registry a Client Component. The styled components underneath can still render on the server; this directive belongs to the registry boundary, not every styled component file.
2. Lazy `useState` creates one sheet for this registry instance. Avoid a single mutable module-level sheet shared by all requests; that can mix styles across simultaneous server renders.
3. `useServerInsertedHTML` asks Next.js to insert the collected style elements into the HTML stream.
4. `clearTag()` clears the already-flushed rules so later streamed chunks contribute only newly generated rules.
5. `StyleSheetManager` directs server-rendered styled components into this sheet.

This pattern is based on the current Next.js CSS-in-JS integration guide. If your installed versions differ or types do not match, compare against that guide and the styled-components SSR documentation rather than copying an older blog post.

## 4. Wrap the App Router tree

In `app/layout.tsx`, wrap the route content with the registry:

```tsx
import StyledComponentsRegistry from '../lib/styled-components-registry';

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        <StyledComponentsRegistry>{children}</StyledComponentsRegistry>
      </body>
    </html>
  );
}
```

The registry must cover every route that uses styled-components. A root layout is usually the right place. If you use route groups or nested layouts, check that all styled routes are inside the provider.

## 5. Add and render a styled component

Create `components/Notice.tsx`:

```tsx
import styled from 'styled-components';

const Panel = styled.section`
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  padding: 1.25rem;
  background: #f8fafc;
  color: #0f172a;
`;

export default function Notice() {
  return (
    <Panel aria-labelledby="notice-title">
      <h2 id="notice-title">Server-rendered notice</h2>
      <p>This content and its styles are present in the initial response.</p>
    </Panel>
  );
}
```

Use it from a route such as `app/page.tsx`:

```tsx
import Notice from '../components/Notice';

export default function HomePage() {
  return <main><h1>Styled Components with Next.js</h1><Notice /></main>;
}
```

This component does not need `'use client'` if it has no client-only behavior. If you later add state, event handlers, or browser APIs, make the interactive component a Client Component while keeping the registry integration in place.

## 6. Check the initial response and hydration

Run the normal project checks and inspect the route:

```bash
npm run dev
npm run build
npm run start
```

Adapt the commands if the repository uses pnpm, yarn, or another package manager. Check the page with JavaScript disabled or inspect **View Page Source**: the server response should contain the content and styled-components style tags. Then load normally and watch the browser console for hydration warnings. Also navigate between routes and test a hard refresh on a nested route.

A practical verification checklist:

- The first server-rendered paint has the expected colors, spacing, and typography.
- No flash of unstyled content appears on a hard refresh.
- No hydration mismatch warning appears.
- A route transition still keeps styles.
- Two different routes or simultaneous requests do not receive each other's generated rules.
- Production build succeeds; development success alone is not enough.

## 7. Common issues and how to debug them

### Styles appear only after JavaScript loads

Confirm the registry is in the root layout and the route is inside it. Verify the `useServerInsertedHTML` callback returns `getStyleElement()` and clears flushed rules. Check that there is not a second conflicting style-sheet setup.

### A component works in dev but not in production

Run `next build` and inspect the first build error. Confirm `compiler.styledComponents` is enabled in the active config file, and that the config syntax matches its extension. Restart Next after config changes.

### Hydration mismatch

Compare server and browser output. Do not generate a random value, current timestamp, or browser-only value during the initial render if it changes the markup or CSS between server and client. Put browser-only work in an effect and render a stable initial value.

### Styles from one request leak into another

Do not keep one `ServerStyleSheet` in a module-level variable. Keep it scoped to a registry instance per render as shown. Never share mutable request-specific style state globally.

### Duplicate styles or multiple styled-components copies

Check the dependency tree and workspace links. A component library that bundles its own copy can create multiple runtimes. Chapter 048 covers duplicate instances and package resolution.

### TypeScript says `React` is missing

Use the JSX/runtime conventions for your project, and ensure React types are installed. The example imports `React` for `React.ReactNode`; projects using type-only imports may prefer `import type { ReactNode } from 'react'` and replace the type accordingly.

## 8. Exercises with answers

### Exercise 1: Identify the registry responsibilities

What are the three jobs performed by the integration?

**Answer:** Create a server stylesheet for the render, collect rules while styled components render, and let Next.js insert the collected styles into the streamed HTML before the corresponding content is painted.

### Exercise 2: Choose the correct location

A styled button on `/settings` is unstyled after a hard refresh, but it works after navigating from `/`. What should you inspect first?

**Answer:** Confirm the root App Router layout wraps the route tree with `StyledComponentsRegistry`. A client-side navigation may mask an incomplete server-rendering setup.

### Exercise 3: Spot the unsafe pattern

A developer declares `const sheet = new ServerStyleSheet()` at the top level of a module and reuses it for every server request. Why is that unsafe?

**Answer:** Concurrent requests can share mutable style state, so rules may leak or be cleared at the wrong time. Create the sheet inside the registry instance for each render lifecycle.

### Exercise 4: Explain the directive

Does `'use client'` in the registry mean every component using styled-components must become a Client Component?

**Answer:** No. It marks the registry boundary as a Client Component for Next integration. Server-renderable styled component modules can remain server components when they do not need client-only features.

## 9. Challenge: build a server-rendered status card

Create a `StatusCard` with a heading, text, and a `data-status` variant. Render it on the home route. Verify server HTML and styles on a hard refresh, then add an interactive client button elsewhere without moving the registry out of the root layout.

**One solution:**

```tsx
import styled from 'styled-components';

const Card = styled.section`
  padding: 1rem;
  border-radius: 0.75rem;
  border: 1px solid #94a3b8;
  background: #f8fafc;

  &[data-status='success'] {
    border-color: #15803d;
    background: #f0fdf4;
  }

  &[data-status='warning'] {
    border-color: #b45309;
    background: #fffbeb;
  }
`;

export function StatusCard() {
  return (
    <Card data-status="success" aria-labelledby="status-heading">
      <h2 id="status-heading">Build complete</h2>
      <p>The server-rendered card includes its initial styles.</p>
    </Card>
  );
}
```

The CSS attribute selectors keep the finite variant set explicit. The card itself needs no client directive. Its server-rendered styling still flows through the root registry.

## Key takeaways

- App Router streaming needs a CSS-in-JS registry that can flush styles into the response.
- Keep the registry in the root layout and create its sheet per registry instance.
- Enable `compiler.styledComponents` in the correct Next config file.
- Verify hard refreshes and production builds, not just client navigation.
- Next.js integration guidance is version-sensitive; check official docs when upgrading.

## References

- [Next.js: CSS-in-JS libraries and styled-components](https://nextjs.org/docs/app/guides/css-in-js)
- [styled-components: Server-side rendering and React Server Components](https://styled-components.com/docs/advanced#server-side-rendering)
- [Next.js: Compiler configuration](https://nextjs.org/docs/architecture/nextjs-compiler#styled-components)
