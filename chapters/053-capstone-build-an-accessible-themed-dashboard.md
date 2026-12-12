# 053 — Capstone: build an accessible themed dashboard

This capstone combines design tokens, styled components, theme modes, accessible controls, responsive layout, and small client-side interactions. The dashboard shows three metrics and a list of recent activity. The solution uses stable v6 concepts and `createTheme` where available (v6.4+); use the theme approach documented for your installed version.

## Goals

Build a dashboard that:

- Has semantic headings, landmarks, and labeled controls.
- Uses reusable styled components and theme tokens.
- Supports light and dark color schemes without duplicating all component CSS.
- Shows keyboard focus and reduced-motion behavior.
- Adapts to narrow screens and large text.
- Keeps server-renderable content separate from interactive controls when using RSC.

## Step 1: Define the dashboard data

Keep presentation data separate from styles:

```ts
export const metrics = [
  { label: 'Open tasks', value: '18', change: '+3 this week' },
  { label: 'Completed', value: '42', change: '+8 this week' },
  { label: 'Team health', value: 'Good', change: 'No blockers' },
];

export const activities = [
  { id: 'a1', title: 'Design review completed', time: 'Today, 10:20' },
  { id: 'a2', title: 'API notes updated', time: 'Yesterday, 16:05' },
];
```

Use stable IDs from real application data. Do not use array indexes or random values for keys if entries can be reordered.

## Step 2: Create semantic theme tokens

For a v6.4+ project, the `createTheme` API provides CSS-variable-backed tokens:

```tsx
import { createTheme } from 'styled-components';

export const theme = createTheme({
  color: {
    page: '#f8fafc',
    surface: '#ffffff',
    text: '#172033',
    muted: '#475569',
    border: '#cbd5e1',
    accent: '#1d4ed8',
    success: '#15803d',
  },
  radius: { card: '0.75rem' },
  space: { card: '1rem' },
});

export const { vars } = theme;
```

Use semantic names so a dark theme can replace values without changing each component. Check the official API for the exact generated `vars` shape and supported version.

## Step 3: Apply a global foundation

Create global styles for document-level defaults and color-scheme support. The `createTheme` example may provide a `GlobalStyle`; follow the API shape for your version. A simplified CSS foundation could be:

```tsx
import { createGlobalStyle } from 'styled-components';
import { vars } from './theme';

export const GlobalStyles = createGlobalStyle`
  :root { color-scheme: light dark; }
  html { font-family: system-ui, sans-serif; }
  body {
    margin: 0;
    color: ${vars.color.text};
    background: ${vars.color.page};
  }
  *, *::before, *::after { box-sizing: border-box; }
`;
```

Mount global styles once near the root. Avoid placing a second reset inside every dashboard component.

## Step 4: Define layout primitives

```tsx
import styled from 'styled-components';
import { vars } from './theme';

export const Page = styled.main`
  max-width: 72rem;
  margin-inline: auto;
  padding: clamp(1rem, 3vw, 2rem);
  color: ${vars.color.text};
`;

export const Header = styled.header`
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
  margin-block-end: 1.5rem;
`;

export const Grid = styled.section`
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: 1rem;
`;

export const Card = styled.article`
  min-width: 0;
  padding: ${vars.space.card};
  border: 1px solid ${vars.color.border};
  border-radius: ${vars.radius.card};
  background: ${vars.color.surface};
`;
```

`min-width: 0` helps grid children shrink without overflowing. The `auto-fit` layout naturally creates fewer columns when the viewport is narrow.

## Step 5: Build metric and activity components

```tsx
const MetricValue = styled.p`
  margin: 0.5rem 0;
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  font-weight: 700;
  overflow-wrap: anywhere;
`;

const Muted = styled.p`
  margin: 0;
  color: ${vars.color.muted};
`;

function MetricCard({ label, value, change }: {
  label: string; value: string; change: string;
}) {
  return (
    <Card aria-label={label}>
      <h2>{label}</h2>
      <MetricValue>{value}</MetricValue>
      <Muted>{change}</Muted>
    </Card>
  );
}

const ActivityList = styled.ul`
  list-style: none;
  margin: 0;
  padding: 0;
  li + li { border-top: 1px solid ${vars.color.border}; }
`;
```

The heading level should fit the page structure. Each metric card can use an `h2` when the dashboard page has an `h1` title above it.

## Step 6: Add a client-only filter

A filter with state needs a client boundary. Keep static content server-renderable where your framework supports RSC, and make only the filter interactive:

```tsx
'use client';

import { useState } from 'react';
import styled from 'styled-components';

const Select = styled.select`
  min-height: 2.75rem;
  padding: 0.5rem 0.75rem;
  border: 1px solid #64748b;
  border-radius: 0.5rem;
  background: white;
  color: #172033;
  &:focus-visible { outline: 3px solid #f59e0b; outline-offset: 2px; }
`;

export function ActivityFilter({ onChange }: {
  onChange: (value: string) => void;
}) {
  const [period, setPeriod] = useState('all');
  return (
    <label>
      Activity period
      <Select value={period} onChange={event => {
        setPeriod(event.target.value);
        onChange(event.target.value);
      }}>
        <option value="all">All activity</option>
        <option value="week">This week</option>
      </Select>
    </label>
  );
}
```

In a real app, pass serializable activity data and filter it deliberately. A visible `<label>` gives the control an accessible name; placeholder text alone is not a label.

## Step 7: Add dark mode without duplicating components

CSS custom properties allow one component rule to use different theme values. The official v6.4+ theming guidance shows `createTheme` with CSS-first overrides. A simplified version:

```tsx
const DarkMode = createGlobalStyle`
  @media (prefers-color-scheme: dark) {
    :root:not(.light) {
      ${vars.color.page}: #0b1220;
      ${vars.color.surface}: #111c2e;
      ${vars.color.text}: #f8fafc;
      ${vars.color.muted}: #cbd5e1;
      ${vars.color.border}: #334155;
      ${vars.color.accent}: #93c5fd;
    }
  }

  .dark {
    ${vars.color.page}: #0b1220;
    ${vars.color.surface}: #111c2e;
    ${vars.color.text}: #f8fafc;
    ${vars.color.muted}: #cbd5e1;
    ${vars.color.border}: #334155;
    ${vars.color.accent}: #93c5fd;
  }
`;
```

For a manual persisted theme choice, set the class before first paint with a framework-appropriate, CSP-safe method. If you set it only after hydration, users may see the wrong palette briefly. Do not assume a server can read `localStorage`.

## Step 8: Motion and accessibility review

If cards animate into view, respect reduced-motion settings:

```tsx
const Entrance = styled.div`
  animation: rise-in 180ms ease-out;
  @media (prefers-reduced-motion: reduce) {
    animation: none;
  }
`;
```

Also verify:

- All controls work with keyboard.
- Focus remains clearly visible in both themes.
- Text/background contrast is sufficient.
- Color is not the only way to communicate success or warning.
- The page has one clear `h1` and a logical heading order.
- Data updates are announced appropriately without overwhelming screen readers.

## Exercises with answers

### Exercise 1: Choose a heading level

The page title is an `h1`; what heading level should each metric title usually use?

**Answer:** Usually `h2`, because each metric is a top-level section under the dashboard title. The exact choice follows the page's semantic hierarchy.

### Exercise 2: Label the filter

Why is “Filter activity” as placeholder text not a sufficient accessible name?

**Answer:** Placeholder text can disappear and may not provide a persistent programmatic label. Use a real `<label>` associated with the control or an explicit accessible name.

### Exercise 3: Theme in RSC

A server-rendered metric reads `props.theme.color.text` from a context provider. What should you reconsider?

**Answer:** Use CSS variables/design tokens for RSC-safe styling, because React context is not available in an RSC render. Reserve context-based `ThemeProvider` for a client subtree when needed.

### Exercise 4: Color-only status

A metric is green when healthy and red when failing, with no text. What is missing?

**Answer:** A text label or other accessible indicator. Color alone is not enough to communicate status.

## Final challenge: finish the dashboard

Implement the layout, metric cards, activity list, filter, and theme modes. Add tests for the page heading, filter label, accessible names, and style variants. Check the initial server response, narrow viewport, dark mode, keyboard focus, and reduced-motion behavior.

**Reference acceptance checklist:**

- [ ] Exactly one clear page `h1` exists.
- [ ] Metric cards use semantic headings and readable values.
- [ ] Filter is labeled and keyboard operable.
- [ ] Dark mode updates tokens without duplicating each component.
- [ ] Focus, contrast, and reduced-motion preferences are respected.
- [ ] Server-rendered content has styles before hydration.
- [ ] Large text and narrow screens do not cause horizontal overflow.

## Key takeaways

- A dashboard should be built from semantic components and explicit design tokens.
- CSS variables let the same component styles respond to theme values.
- Keep interactive state in a small client island when using RSC.
- Accessibility, responsiveness, and reduced motion are part of the design, not final polish.
- Verify server-rendered output and browser behavior across theme and viewport states.

## References

- [styled-components: Theming and dark mode](https://styled-components.com/docs/advanced#theming)
- [styled-components: React Server Components](https://styled-components.com/docs/advanced#react-server-components)
- [W3C WAI: Page structure](https://www.w3.org/WAI/tutorials/page-structure/)
- [W3C WAI: Forms labels](https://www.w3.org/WAI/tutorials/forms/labels/)
- [MDN: `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
