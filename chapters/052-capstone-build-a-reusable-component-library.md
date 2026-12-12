# 052 — Capstone: build a reusable component library

In this capstone you will design a small typed React component library using styled-components. The goal is a consumer-ready package with semantic components, tokens, variants, tests, documented dependencies, and a sample application.

Work through the steps in order. Answers and a reference implementation are included so you can compare your own work.

## Project goals

Build a package called `@example/ui` that exports:

- A semantic `Button` with primary, secondary, and danger variants.
- An `Alert` with info, success, and warning tones.
- Shared design tokens.
- TypeScript declarations.
- Tests for semantics, forwarded props, and important style rules.
- A consumer example using one styled-components runtime.

## Step 1: Plan the public API

Before coding, write a small API contract. The Button accepts a variant, size, disabled state, and children. It should allow normal button attributes such as `type` and `onClick`. The Alert accepts a tone and children and exposes an appropriate status role.

**Answer:** A useful first contract is:

```ts
export type ButtonVariant = 'primary' | 'secondary' | 'danger';
export type ButtonSize = 'small' | 'medium';

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
}

export type AlertTone = 'info' | 'success' | 'warning';
export interface AlertProps extends React.HTMLAttributes<HTMLDivElement> {
  tone?: AlertTone;
  children: React.ReactNode;
}
```

The actual component should filter styling-only props rather than forwarding `variant` and `size` to the DOM. Chapter 042 covers runtime validation if values arrive from untyped data.

## Step 2: Define tokens

Create `src/tokens.ts`:

```ts
export const tokens = {
  color: {
    text: '#172033',
    surface: '#ffffff',
    primary: '#1d4ed8',
    primaryHover: '#1e40af',
    danger: '#b91c1c',
    border: '#cbd5e1',
    successSurface: '#f0fdf4',
    warningSurface: '#fffbeb',
    infoSurface: '#eff6ff',
  },
  radius: { small: '0.375rem', medium: '0.625rem' },
  space: { small: '0.5rem', medium: '0.75rem', large: '1rem' },
} as const;
```

These tokens are plain values, so consumer apps can reuse them and test code does not need to mount a provider just to render a button.

## Step 3: Implement Button

Create `src/Button.tsx`:

```tsx
import styled, { css } from 'styled-components';
import type { ButtonHTMLAttributes, ReactNode } from 'react';
import { tokens } from './tokens';

export type ButtonVariant = 'primary' | 'secondary' | 'danger';
export type ButtonSize = 'small' | 'medium';

export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  children: ReactNode;
}

const Root = styled.button<{ $variant: ButtonVariant; $size: ButtonSize }>`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid transparent;
  border-radius: ${tokens.radius.medium};
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 120ms ease, border-color 120ms ease;

  ${props => props.$size === 'small'
    ? css`padding: 0.4rem 0.65rem; font-size: 0.875rem;`
    : css`padding: 0.65rem 1rem; font-size: 1rem;`}

  ${props => props.$variant === 'primary' && css`
    color: white;
    background: ${tokens.color.primary};
    &:hover:not(:disabled) { background: ${tokens.color.primaryHover}; }
  `}

  ${props => props.$variant === 'secondary' && css`
    color: ${tokens.color.text};
    border-color: ${tokens.color.border};
    background: ${tokens.color.surface};
  `}

  ${props => props.$variant === 'danger' && css`
    color: white;
    background: ${tokens.color.danger};
  `}

  &:focus-visible {
    outline: 3px solid #f59e0b;
    outline-offset: 2px;
  }

  &:disabled {
    cursor: not-allowed;
    opacity: 0.55;
  }
`;

export function Button({ variant = 'primary', size = 'medium', children, ...buttonProps }: ButtonProps) {
  return <Root $variant={variant} $size={size} {...buttonProps}>{children}</Root>;
}
```

The `$variant` and `$size` props are transient. The public API remains `variant` and `size`, while internal styling props do not leak to the DOM. A real library may choose design tokens or CSS variables for consumer theming.

## Step 4: Implement Alert

Create `src/Alert.tsx`:

```tsx
import styled from 'styled-components';
import type { HTMLAttributes, ReactNode } from 'react';
import { tokens } from './tokens';

export type AlertTone = 'info' | 'success' | 'warning';

export interface AlertProps extends HTMLAttributes<HTMLDivElement> {
  tone?: AlertTone;
  children: ReactNode;
}

const Root = styled.div<{ $tone: AlertTone }>`
  border: 1px solid ${tokens.color.border};
  border-radius: ${tokens.radius.medium};
  padding: ${tokens.space.large};
  color: ${tokens.color.text};
  background: ${props => ({
    info: tokens.color.infoSurface,
    success: tokens.color.successSurface,
    warning: tokens.color.warningSurface,
  })[props.$tone]};
`;

export function Alert({ tone = 'info', children, role = 'status', ...props }: AlertProps) {
  return <Root $tone={tone} role={role} {...props}>{children}</Root>;
}
```

Use `role="alert"` only for content that should interruptively announce an urgent change. A polite status role is a reasonable default for a non-urgent status message; consumers can override it.

## Step 5: Export a stable entry point

Create `src/index.ts`:

```ts
export { Button } from './Button';
export type { ButtonProps, ButtonSize, ButtonVariant } from './Button';
export { Alert } from './Alert';
export type { AlertProps, AlertTone } from './Alert';
export { tokens } from './tokens';
```

The package should not require consumers to import private files like `dist/Button/styles.js`. Use the package `exports` map to define supported entry points. Keep React and styled-components external and declare them as tested peers.

## Step 6: Test behavior and styles

Example React Testing Library tests:

```tsx
import { render, screen } from '@testing-library/react';
import 'jest-styled-components';
import { Button } from './Button';

test('renders a semantic button with its accessible name', () => {
  render(<Button>Save changes</Button>);
  expect(screen.getByRole('button', { name: 'Save changes' })).toBeInTheDocument();
});

test('does not forward styling props to the DOM', () => {
  render(<Button variant="danger" size="small">Delete</Button>);
  const button = screen.getByRole('button', { name: 'Delete' });
  expect(button).not.toHaveAttribute('variant');
  expect(button).not.toHaveAttribute('size');
});

test('shows a visible keyboard focus indicator', () => {
  render(<Button>Continue</Button>);
  expect(screen.getByRole('button')).toHaveStyleRule('outline', '3px solid #f59e0b', {
    modifier: ':focus-visible',
  });
});
```

Use a test setup that provides `toBeInTheDocument`. For styled-components CSS rules in jsdom, the official tooling docs recommend `toHaveStyleRule` from `jest-styled-components` rather than relying on computed styles from `<style>` tags.

## Step 7: Consumer example

Create a small app that imports only from `@example/ui`:

```tsx
import { Alert, Button } from '@example/ui';

export function Demo() {
  return (
    <main>
      <h1>UI package demo</h1>
      <Alert tone="success">Changes saved.</Alert>
      <Button onClick={() => console.log('saved')}>Save</Button>
    </main>
  );
}
```

Install the package tarball in a clean fixture. Confirm that the consumer app supplies the same styled-components runtime and that the package has no private bundled copy.

## Step 8: Complete the exercise set

### Exercise 1: Add a loading state

Add a `loading` prop to Button that disables interaction and announces the state.

**Answer:** Add `loading?: boolean`; set `disabled={disabled || loading}`; expose `aria-busy={loading || undefined}`; render a visible text label such as “Saving…” or an accessible hidden label. Do not communicate loading only through opacity.

### Exercise 2: Add a custom class name

Can consumers still pass `className` to a styled library component?

**Answer:** Yes. The root styled element should receive the rest of the native button props, including `className`, unless the library intentionally documents a different contract. Test it.

### Exercise 3: Add a new tone

What must change to add `critical` to Alert?

**Answer:** Extend the TypeScript union, define an intentional token or style mapping, validate untyped input if applicable, add a test, and update API documentation. Avoid accepting arbitrary color strings.

### Exercise 4: Package verification

The workspace demo works, but a clean consumer app cannot import `@example/ui`. What should you inspect?

**Answer:** The build output, `exports` map, generated files, declaration paths, package `files` field, and packed tarball. Workspace source aliases may have hidden a packaging problem.

## Step 9: Final challenge and acceptance criteria

Publish a prerelease package artifact and ask a second developer to use it from a clean app. Before calling the project complete, verify:

- The bundle and package metadata externalize peer runtimes.
- A public consumer import works and types resolve.
- Buttons and alerts have semantic roles and accessible names.
- Style-only props do not reach the DOM.
- Keyboard focus, disabled, and alert states are visible and tested.
- Direct server rendering and hydration work in the documented framework.
- The package's README explains installation, peers, variants, and theming.

**Example completion summary:** “The library exports Button, Alert, and tokens from one entry point. Its packed artifact installs in a clean fixture, the host supplies one styled-components runtime, tests cover semantic roles and styles, and a Next.js consumer renders styles on a hard refresh.”

## References

- [styled-components: Library author FAQ](https://styled-components.com/docs/faqs#i-am-a-library-author-should-i-bundle-styled-components-with-my-library)
- [styled-components: Testing](https://styled-components.com/docs/tooling#testing)
- [React Testing Library: Guiding principles](https://testing-library.com/docs/guiding-principles/)
- [npm: package exports](https://docs.npmjs.com/cli/configuring-npm/package-json#exports)
- [npm: peer dependencies](https://docs.npmjs.com/cli/configuring-npm/package-json#peerdependencies)
