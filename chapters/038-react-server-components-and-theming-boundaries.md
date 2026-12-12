# 038 — React Server Components and theming boundaries

React Server Components (RSC) let a framework render components on the server without sending their component JavaScript to the browser. This can reduce client code, but it changes what a styling library can do: React context and client hooks are not available in a Server Component render.

`styled-components` added native RSC support in v6.3. The exact behavior still depends on the installed minor version. This chapter uses stable v6 concepts and calls out the important boundaries; verify the official RSC documentation before upgrading.

## Goals

After this chapter you can explain which code belongs on the server or client, use CSS custom properties for server-safe themes, use `ThemeProvider` where React context exists, and avoid selector surprises caused by injected style tags.

## 1. Server and client components in plain language

An App Router page or layout is a Server Component by default. It can fetch data and render HTML on the server. A file with `'use client'` starts a client boundary. Components beneath that boundary can use state, effects, browser APIs, event handlers, and React context.

A styled component with only markup and CSS does not automatically need `'use client'`. Making every visual component client-side increases JavaScript sent to the browser and reduces the value of RSC. Add the directive only when the component itself needs client behavior or context.

```tsx
// Server Component: no state, event handlers, or browser API.
import styled from 'styled-components';

const Heading = styled.h1`
  color: #172554;
  font-size: clamp(2rem, 5vw, 3.5rem);
`;

export default function AboutPage() {
  return <Heading>Server-rendered heading</Heading>;
}
```

```tsx
'use client';

import { useState } from 'react';
import styled from 'styled-components';

const Toggle = styled.button`
  padding: 0.6rem 1rem;
  border-radius: 0.5rem;
`;

export function DetailsToggle() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Toggle type="button" aria-expanded={open} onClick={() => setOpen(value => !value)}>
        {open ? 'Hide' : 'Show'} details
      </Toggle>
      {open && <p>Interactive content belongs in a client boundary.</p>}
    </>
  );
}
```

The first component is static and can stay server-rendered. The second uses state and an event handler, so it must run as a Client Component.

## 2. Why ThemeProvider has a boundary

`ThemeProvider` shares a JavaScript object through React context. Server Components do not support React context in the same way that Client Components do. In the documented v6.3+ RSC behavior, `ThemeProvider` is a pass-through in an RSC environment; do not assume `props.theme` is available inside a Server Component styled interpolation.

For themes needed by server-rendered styles, use CSS custom properties. CSS variables are resolved by the browser cascade and do not require React context:

```tsx
import styled, { createTheme } from 'styled-components';

const theme = createTheme({
  color: {
    text: '#172033',
    surface: '#ffffff',
    accent: '#2563eb',
  },
});

const { vars } = theme;

const Card = styled.article`
  color: ${vars.color.text};
  background: ${vars.color.surface};
  border: 1px solid ${vars.color.accent};
  padding: 1rem;
`;

export function SummaryCard() {
  return <Card><h2>Weekly summary</h2><p>Rendered without a client theme context.</p></Card>;
}
```

The `createTheme` API is available in newer v6 releases (documented from v6.4). Check your installed version before using it. It creates CSS-variable-backed tokens and a `GlobalStyle` component. Mount the global styles once in a layout that is inside the appropriate styled-components SSR registry:

```tsx
const { GlobalStyle } = theme;

export function ThemeStyles() {
  return <GlobalStyle />;
}
```

Follow the current theme API guide for setting light and dark variables. Keep the token definition in a shared module that does not access `window` or other browser-only globals.

## 3. Use context inside a client subtree when needed

Sometimes an interactive client widget genuinely needs theme values in JavaScript, for example to choose an icon or a canvas color. Put that widget and its provider within a Client Component boundary. Pass serializable values across the server/client boundary.

```tsx
'use client';

import { ThemeProvider, useTheme } from 'styled-components';

const clientTheme = {
  colors: { accent: '#2563eb', text: '#172033' },
};

function AccentLabel() {
  const theme = useTheme();
  return <span style={{ color: theme.colors.accent }}>Client theme value</span>;
}

export function ThemedWidget() {
  return (
    <ThemeProvider theme={clientTheme}>
      <AccentLabel />
    </ThemeProvider>
  );
}
```

Treat this as a deliberate client island. Do not move a whole application to the client just to make a static server-rendered card read one theme token.

## 4. Dynamic values: tokens versus per-item data

Use theme tokens for design-system choices that are shared, like primary color and spacing scale. For a small finite set of component states, use an explicit data attribute:

```tsx
import styled from 'styled-components';

const Badge = styled.span`
  padding: 0.2rem 0.5rem;
  border-radius: 999px;
  &[data-kind='success'] { color: #166534; background: #dcfce7; }
  &[data-kind='warning'] { color: #92400e; background: #fef3c7; }
`;

export function BuildState() {
  return <Badge data-kind="success">Passed</Badge>;
}
```

For a value that changes per record, such as a progress percentage or user-selected color, prefer a CSS custom property on that instance rather than generating an unlimited number of CSS classes:

```tsx
const Meter = styled.div`
  width: min(100%, 24rem);
  &::before {
    content: '';
    display: block;
    width: var(--meter-value, 0%);
    height: 0.5rem;
    background: #2563eb;
  }
`;

export function Progress({ percent }: { percent: number }) {
  const safePercent = Math.max(0, Math.min(percent, 100));
  return <Meter style={{ '--meter-value': `${safePercent}%` } as React.CSSProperties} />;
}
```

This example bounds the percentage to a valid range. For untrusted values, validate and constrain them before placing them in CSS. See Chapter 042 for CSS injection and untrusted input.

## 5. v6 inline style tags and child-index selectors

In styled-components v6.3–v6.7, the official documentation describes styles in React Server Components as inline `<style>` siblings. A style tag is a real DOM child. Selectors such as `:first-child`, `:last-child`, and `:nth-child()` may count that style tag and target a different element than expected.

Prefer type-based selectors when you need an element position:

```css
/* Can be affected by injected style siblings */
.item:first-child { margin-top: 0; }

/* Counts elements of this tag type instead */
.item:first-of-type { margin-top: 0; }
```

In v7, the styling architecture described by current docs routes server-component styles through the registry instead. Read Chapter 046 and the official release documentation before relying on v7 behavior; it is an alpha channel in this course's version policy.

## 6. Keep server code deterministic

The server and browser must initially agree on rendered output. Avoid computing CSS from unstable values during the first render:

- `Math.random()` or a newly generated identifier.
- The current time if it changes the initial markup.
- `window`, `localStorage`, or viewport measurements during server rendering.
- Request-specific mutable values stored in module-level variables.

Use stable props and data for the initial render. Read browser-only preferences after hydration or apply CSS media queries when possible. This reduces hydration errors and flashes of incorrect styling.

## 7. Exercises with answers

### Exercise 1: Choose the component boundary

A styled `h2` displays a fixed title. Should it have `'use client'`?

**Answer:** No. It has no state, event handler, effect, or browser API. It can be a Server Component.

### Exercise 2: Choose a theme mechanism

A server-rendered article needs the brand text color. Should it read `props.theme` from a `ThemeProvider`?

**Answer:** Use a CSS variable token for the server-rendered style. RSC cannot rely on context in the same way as a client tree. If application JavaScript needs the value in an interactive widget, provide context within that client subtree.

### Exercise 3: Fix the selector

A list's first visual row misses its `:first-child` style only in the server-rendered page. What should you try in v6.3–6.7?

**Answer:** Inspect the server DOM for injected `<style>` siblings and consider `:first-of-type` or `:nth-of-type()` instead of child-index selectors.

### Exercise 4: Spot the scalability problem

A list renders each card with a unique interpolated pixel value. Thousands of cards create thousands of generated style combinations. What is a better approach?

**Answer:** Keep the shared CSS static and pass the per-card value through a validated CSS custom property, or use a small finite set of named variants.

## 8. Challenge: server-rendered catalog with an interactive filter

Build a catalog page where cards stay Server Components, use CSS-variable design tokens, and a small filter control is interactive. Verify that the server response includes the card styles and that the filter works after hydration.

**Solution sketch:**

1. Define shared CSS-variable tokens in a theme module and mount the documented global styles through the root layout's SSR registry.
2. Create a server-renderable `ProductCard` with static styles and a finite `data-stock` attribute.
3. Create a narrow Client Component for the filter state and event handler.
4. Pass serializable product data from the server component into the filter client island.
5. Avoid reading browser storage or generating random IDs during the initial render.

This composition keeps data-heavy, static content on the server and sends client JavaScript only for the filter interaction.

## Key takeaways

- RSC changes access to React context; `ThemeProvider` is not a server-side token source.
- CSS custom properties work naturally across server-rendered markup and client boundaries.
- Keep static styled components server-rendered and isolate interactive behavior in small Client Components.
- In v6.3–v6.7, inline style siblings can affect `:first-child` and `:nth-child()` selectors.
- Verify exact APIs against the installed `styled-components` version and official docs.

## References

- [styled-components: React Server Components](https://styled-components.com/docs/advanced#react-server-components)
- [styled-components: Theming and `createTheme`](https://styled-components.com/docs/advanced#theming)
- [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js: CSS-in-JS integration](https://nextjs.org/docs/app/guides/css-in-js)
