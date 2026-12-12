# 051 — Production architecture, maintenance, and review

A production styling system should be understandable by the next person who changes it. This chapter turns individual styled components into a maintainable architecture: clear component boundaries, stable tokens, deliberate dynamic styles, safe SSR, measurable performance, and consistent reviews.

## 1. Organize styles by responsibility

A practical component structure separates public component behavior from private visual primitives:

```text
components/
  Button/
    Button.tsx
    Button.styles.ts
    Button.test.tsx
    index.ts
styles/
  theme.ts
  GlobalStyles.tsx
```

A small project may keep the component and styles together. The goal is not a specific folder template; it is to keep reusable public contracts, styling internals, and global tokens easy to find.

Prefer descriptive names such as `ButtonRoot`, `ButtonLabel`, and `CardHeader` over generic names repeated throughout the codebase. Keep styled component declarations at module scope.

## 2. Define a token source of truth

Centralize shared design values instead of repeating unexplained hex colors and spacing values:

```ts
export const tokens = {
  color: {
    text: '#172033',
    surface: '#ffffff',
    brand: '#1d4ed8',
    danger: '#b91c1c',
  },
  space: {
    small: '0.5rem',
    medium: '1rem',
    large: '1.5rem',
  },
} as const;
```

Tokens make a redesign and theme review easier. Keep token names semantic (`surface`, `danger`) rather than tied only to a current shade (`blue600`) when the usage has a meaning.

For RSC and cross-boundary themes, CSS custom properties may be more appropriate than context alone. Document whether a token can be overridden and where its global style is mounted.

## 3. Model variants without uncontrolled style growth

Use explicit finite variants for states such as size, tone, and density. For a large or frequently changing value, consider a CSS custom property or a data attribute rather than generating a new rule for every possible value.

```tsx
type ButtonProps = {
  $size: 'small' | 'medium' | 'large';
  $tone: 'primary' | 'neutral';
};

const ButtonRoot = styled.button<ButtonProps>`
  padding: ${props => props.$size === 'small' ? '0.4rem 0.65rem' : '0.75rem 1rem'};
  color: ${props => props.$tone === 'primary' ? '#fff' : '#172033'};
  background: ${props => props.$tone === 'primary' ? '#1d4ed8' : '#e2e8f0'};
`;
```

The example is intentionally simple. In a real design system, centralize variant maps and make accessibility states visible to assistive technology as well as visually distinct.

## 4. Choose boundaries deliberately

At a scale boundary, ask:

- Is this style shared across multiple components or just local to one component?
- Is this a design token, a semantic variant, or data unique to one instance?
- Should the component render a semantic HTML element, a native primitive, or a client island?
- Does it own global CSS, or should it be scoped?
- Is the component part of a published package API?

Avoid a monolithic global theme object that every component reads without clear ownership. Also avoid dozens of one-off style wrappers with no shared behavior. Review boundaries as the product evolves.

## 5. Server rendering and runtime topology

For SSR, ensure the framework has one consistent integration. Use request-scoped sheets/registries, matching server/client compiler settings, and a single runtime instance. Test direct loads and hydration in production mode.

For a component library, peer-depend on styled-components and externalize it from the bundle unless the distribution model says otherwise. Check lockfiles and built artifacts for duplicate runtime copies. See Chapters 047–049.

## 6. Performance: measure before optimizing

Good defaults:

- Define components outside render functions.
- Prefer small finite variants over high-cardinality arbitrary style generation.
- Keep expensive computations out of interpolations.
- Avoid needless global styles and huge generated rule sets.
- Use React memoization based on measured render cost, not by default everywhere.
- Inspect production bundles and stylesheet size.

A fast dev render does not prove good production performance. Measure route load, style payload, re-render frequency, and interaction responsiveness with representative data.

## 7. Accessibility and quality are part of styling

A polished component library should provide semantic structure, visible focus, sufficient color contrast, reduced-motion support where relevant, and clear disabled/selected states. Styling cannot compensate for missing labels, incorrect roles, or keyboard-inaccessible behavior.

Include accessibility checks in design review and automated tests. Test high contrast, zoom, text resizing, and keyboard navigation for web interfaces.

## 8. Code review checklist

When reviewing a styled-components change, ask:

1. Is the DOM/native primitive semantically appropriate?
2. Are internal props filtered or transient?
3. Are selectors scoped and intentional?
4. Are theme values typed and documented?
5. Can dynamic values create unbounded CSS or accept untrusted input?
6. Does SSR/hydration remain deterministic?
7. Are focus, disabled, error, and reduced-motion states handled?
8. Does this need a visual regression or browser check?
9. Are tests asserting behavior and CSS rules rather than generated class names?
10. Are framework/plugin/version changes supported by the official docs?

## 9. Exercises with answers

### Exercise 1: Find the token

A brand color appears as the same hex literal in 18 components. What should you do?

**Answer:** Move it to a semantic design token and migrate the repeated references. Check that each usage really means the same thing before replacing it.

### Exercise 2: Too many classes

A chart produces a unique interpolated CSS class for every animation frame. What direction should you investigate?

**Answer:** Use a stable rule with a CSS custom property or a renderer-appropriate animation API, then measure. Avoid generating a new class for every frame.

### Exercise 3: Review semantic controls

A navigation item is implemented with a styled `div` and click handler. What should the reviewer ask?

**Answer:** Whether it should be an anchor with an `href` for navigation or a button for an action. Add keyboard behavior and accessible semantics through the correct element.

### Exercise 4: SSR readiness

A new component library passes unit tests but fails to include its styles on a direct server route. Which architecture areas should be checked?

**Answer:** The host app's registry, package peer/external configuration, duplicate runtime copies, and server/client transform/version compatibility.

## 10. Challenge: conduct a production-readiness review

Review one route or design-system package. Document token ownership, component boundaries, dynamic style cardinality, accessibility states, SSR setup, duplicate runtime risk, and production bundle measurements. Choose three improvements and define a measurable acceptance check for each.

**Example review result:** “Move repeated status colors to semantic tokens; replace per-record dynamic width classes with a clamped CSS variable; add a hard-refresh SSR smoke test. Acceptance: no unbounded generated class growth in a 500-row fixture, contrast meets the product target, and server styles are present before hydration.”

## Key takeaways

- Maintainable styling comes from explicit tokens, variants, and component boundaries.
- Measure style generation and bundle costs before optimizing.
- SSR, package topology, and accessibility belong in production review.
- Keep user-facing semantics and state independent of visual styling alone.
- Review version and framework integration against current primary documentation.

## References

- [styled-components: Performance](https://styled-components.com/docs/advanced#performance)
- [styled-components: Accessibility](https://styled-components.com/docs/advanced#accessibility)
- [styled-components: Dynamic styles FAQ](https://styled-components.com/docs/faqs#how-should-i-handle-dynamic-styles)
- [React: Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)
- [W3C: Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
