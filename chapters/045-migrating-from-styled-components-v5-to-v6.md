# 045 — Migrating from styled-components v5 to v6

A major-version upgrade can change defaults even when many components continue to compile. styled-components v6 includes changes to prop forwarding, vendor prefixes, Stylis, TypeScript types, and some legacy APIs. Migrate in a branch, run the current test and production build, and upgrade incrementally if your app is large.

This chapter follows the official migration guide. Read that guide again for the exact v6 minor you install because later v6 releases added additional features and fixes.

## 1. Plan the upgrade

Before changing the dependency:

1. Record the current styled-components, React, TypeScript, and Stylis versions.
2. Ensure the app has a working production build and representative tests.
3. Search for styled-components imports, custom Stylis plugins, `withComponent`, prop-filtering warnings, and `@types/styled-components`.
4. Upgrade in a branch and run checks after each migration group.
5. Test server-rendered routes and the browser support policy separately.

Use your package manager consistently. The official v6 migration guide recommends upgrading styled-components and Stylis and removing the old community type package because v6 ships its own types. Check compatibility with your React version and the specific package release before running install commands.

## 2. Remove obsolete community types

Older TypeScript projects may install `@types/styled-components`. v6 provides its own type definitions, so remove the community package to prevent duplicate or conflicting declarations. Update any local module augmentation or theme declarations to the current type augmentation pattern described in the TypeScript chapter (Chapter 029).

Then run the type checker. A type error can expose a previously hidden invalid prop or an incorrect theme shape; fix the code rather than silencing every diagnostic.

## 3. Update prop forwarding

In v5, automatic filtering commonly prevented styling-only props from reaching DOM nodes. In v6, this behavior is no longer provided by default. You may see React warnings when props intended only for styling are forwarded to an HTML element.

Preferred fix for a component-local style flag: use a transient prop with a `$` prefix.

```tsx
const Badge = styled.span<{ $tone: 'quiet' | 'strong' }>`
  opacity: ${props => props.$tone === 'quiet' ? 0.65 : 1};
`;

<Badge $tone="quiet">Optional</Badge>
```

If a large legacy application needs v5-like filtering temporarily, use `StyleSheetManager` with a documented `shouldForwardProp` function and a valid-prop utility for DOM elements. Review Chapter 041. A global filter is a compatibility bridge, not a replacement for typing and designing component props carefully.

Do not rename a real HTML behavior prop like `disabled`, `href`, `aria-label`, or `type` to a transient prop. Those props must reach the actual element.

## 4. Review vendor prefixes and browser support

v6 omits automatic vendor prefixes by default. If your browser support policy requires prefixed output, configure `enableVendorPrefixes` through `StyleSheetManager` and test the generated CSS. Remove the old inverted `disableVendorPrefixes` configuration if present.

Do not decide based only on old tutorial code. Check your supported browser matrix and test the actual production CSS in the browsers you target.

## 5. Update Stylis plugins and nested selectors

v6 uses Stylis v4. Custom Stylis plugins must support the new version. Upgrade plugins according to their own release notes. Test nested selectors carefully: in v6, a nested pseudo selector that does not begin with `&` is interpreted as a descendant selector.

```tsx
const Button = styled.button`
  /* v6: targets a hovered descendant, not this button */
  :hover { color: red; }

  /* v6: targets this button when hovered */
  &:hover { color: blue; }
`;
```

Search for nested rules such as `:hover`, `:focus`, `:before`, `:after`, and `:disabled`. Add `&` when the intention is to style the component itself. Run visual checks on the components that depend on these rules.

## 6. Replace removed APIs

### `withComponent()`

The old `withComponent()` API is removed. Use the `as` prop to change the rendered element, or create a named variant with `.attrs()`:

```tsx
const Action = styled.button`
  color: white;
  background: #1d4ed8;
`;

<Action as="a" href="/reports">Open reports</Action>;

const ActionLink = styled(Action).attrs({ as: 'a' })``;
```

Choose the element that matches the behavior. An anchor navigates; a button performs an action.

### Macro import

The `styled-components/macro` integration was removed in a later v6 release. Use the standard `styled-components` import and configure the Babel or framework compiler transform directly if you need it.

### `$as` and `$forwardedAs`

Transient `$as` and `$forwardedAs` props were dropped; use the regular `as` and `forwardedAs` APIs as documented. Do not confuse those special APIs with ordinary styling-only transient props such as `$tone`, which remain useful.

## 7. Recheck SSR and React Server Components

Do not assume a migration is complete just because client-side navigation works. Test a hard refresh, initial server response, streamed routes, and hydration. The v6 line added RSC support in later minor releases, so check the feature requirements of the exact version in use.

For Next.js App Router, follow the current framework and library integration docs. A compiler transform and a style registry have separate responsibilities. See Chapters 037 and 038.

## 8. A practical migration checklist

- [ ] Update styled-components and compatible Stylis dependencies.
- [ ] Remove `@types/styled-components` when using v6's built-in types.
- [ ] Fix forwarded styling props with transient props or a deliberate manager policy.
- [ ] Decide whether vendor prefixing is needed for supported browsers.
- [ ] Upgrade custom Stylis plugins for Stylis v4.
- [ ] Add `&` to nested selectors meant to target the styled root.
- [ ] Replace `withComponent()` and old macro imports.
- [ ] Check attrs callbacks and any API listed in the official guide for the target minor.
- [ ] Run typecheck, unit tests, production build, and SSR/hydration smoke tests.
- [ ] Review visual differences in the target browser matrix.

## 9. Exercises with answers

### Exercise 1: Prop warning

A styled `div` forwards a `compact` prop and React warns. What is a likely v6 fix?

**Answer:** Rename the styling-only prop to `$compact` and update its type/interpolation. If a legacy-wide filter is needed, scope and test a `shouldForwardProp` policy.

### Exercise 2: Hover selector

A component's hover styling stopped applying after migration. Its rule is `:hover { ... }`. What should you inspect?

**Answer:** In v6 the selector can mean a hovered descendant. If it should target the component itself, write `&:hover`.

### Exercise 3: Prefixes

Should every app enable vendor prefixes to preserve v5 behavior?

**Answer:** Only when the supported browser policy requires them. v6 omits prefixes by default; measure against actual target browsers and configure `enableVendorPrefixes` if needed.

### Exercise 4: API replacement

A component uses `Button.withComponent('a')`. What is the simple replacement, and what semantic detail must you check?

**Answer:** Use `<Button as="a" href="...">`. Confirm that an anchor is semantically appropriate for navigation and provide a valid `href`.

## 10. Challenge: migrate one feature slice

Choose one route that uses styled-components. Upgrade the dependency in a branch, fix its warnings and nested selectors, migrate its legacy APIs, and run tests plus a production build. Capture before/after screenshots in supported browsers and document any intentional difference.

**Example completion record:** “The profile route now uses `$compact`, `&:focus-visible`, and `<Action as='a'>` for navigation. The project removed the duplicate type package, kept prefixing disabled because the supported browsers do not require it, and passes typecheck, tests, and production SSR smoke checks.”

## Key takeaways

- v6 changes defaults; review the official migration guide for the exact minor release.
- Use transient props for styling-only data and preserve real DOM behavior props.
- Prefixing is off by default, and Stylis v4 changes nested selector handling.
- Replace removed legacy APIs with documented alternatives.
- Verify SSR, hydration, types, and visuals—not only compilation.

## References

- [styled-components: Migration to v6](https://styled-components.com/docs/faqs#what-do-i-need-to-do-to-migrate-to-v6)
- [styled-components: API reference](https://styled-components.com/docs/api)
- [styled-components: StyleSheetManager](https://styled-components.com/docs/api#stylesheetmanager)
- [Stylis: releases and documentation](https://stylis.js.org/)
