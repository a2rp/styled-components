# 044 — Web versus native styling and platform limits

The same product may have a browser interface and a React Native app. Both can use styled-components syntax, but the result is not one universal stylesheet. The browser renders DOM elements and CSS; React Native maps style values onto native views and text. Understanding that boundary prevents fragile cross-platform abstractions.

## 1. Two renderers, different styling systems

On the web, a styled component typically generates CSS rules and classes, then applies them to DOM nodes. CSS has a cascade, selectors, pseudo-classes, media queries, inheritance, and many browser features.

In React Native, `styled-components/native` produces style values for native primitives. The platform does not render a browser stylesheet. It supports a CSS-like subset and native properties, but not arbitrary CSS syntax or DOM selectors.

The shared template literal is a familiar authoring experience, not a promise that every rule has the same meaning everywhere.

## 2. Example: responsive web layout and native layout

A web page can use a media query and a grid layout:

```tsx
import styled from 'styled-components';

const Catalog = styled.main`
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;

  @media (max-width: 700px) {
    grid-template-columns: 1fr;
  }
`;
```

A native screen usually uses Flexbox and layout decisions driven by available space:

```tsx
import styled from 'styled-components/native';

const Catalog = styled.View`
  flex: 1;
  flex-direction: column;
  padding: 16px;
`;
```

A web grid cannot simply be pasted into React Native. The native version might use a wrapping row or a platform-supported list/grid solution. The appropriate implementation depends on the app's minimum OS and React Native versions.

## 3. Units and defaults

Browser CSS uses units such as `rem`, `%`, `vw`, and `px`. React Native has its own style value rules, commonly using density-independent numeric units for dimensions. The template parser may accept familiar syntax, but you should follow the native renderer's supported values.

Defaults differ too. For example, browser Flexbox normally has a row direction, while React Native's flex direction defaults to a column. Set important layout values explicitly so the result is obvious to maintainers.

## 4. Selectors and interaction states

The web can style `:hover`, `:focus-visible`, sibling relationships, and DOM descendants with selectors. Native controls use component props and event state. A native button-like surface may use `Pressable` state or explicit props rather than a CSS `:hover` rule.

On the web, focus visibility is important for keyboard users:

```tsx
const LinkButton = styled.a`
  &:focus-visible {
    outline: 3px solid #f59e0b;
    outline-offset: 3px;
  }
`;
```

In native, expose accessibility focus and interaction behavior through native components and props. Do not simulate browser hover patterns when touch, switch access, and screen reader patterns are required.

## 5. What can be shared well

Good cross-platform sharing candidates:

- Color, spacing, and typography tokens represented as plain data.
- Component names and design intent.
- Validation and domain logic.
- Documentation and visual acceptance criteria.

Often poor sharing candidates:

- A component implementation tied to `button`, `input`, or DOM semantics.
- Browser-only media queries or pseudo-selectors.
- Native safe-area, accessibility, or platform navigation behavior.
- Assumptions about text measurement, scrolling, focus, or layout defaults.

A shared token might be:

```ts
export const colors = {
  brand: '#2563eb',
  text: '#172033',
  surface: '#ffffff',
};
```

Web and native components can each consume these values through their own renderer-specific styling approach.

## 6. Platform-specific files and API boundaries

In many React Native toolchains, platform-specific filenames allow separate implementations, such as `ProfileCard.web.tsx` and `ProfileCard.native.tsx`. Verify the resolution rules of your bundler or framework. Keep the exported component API similar when behavior should match, but allow the internals to use native or DOM semantics appropriately.

An alternative is one shared component with a small platform adapter. Use this only when the shared behavior is real and the adapter stays understandable. Avoid a large component filled with platform checks and conditional CSS strings.

## 7. Testing both outputs

A successful TypeScript build does not prove both renderers look or behave correctly. Test in a real browser and on target devices or emulators. Review:

- Layout at different viewport sizes and device orientations.
- Long localized text and dynamic text sizing.
- Keyboard focus on the web; screen reader labels and focus on native.
- Touch targets, safe areas, and scroll behavior.
- Color contrast and reduced-motion preferences.
- Browser and OS versions in your support policy.

## 8. Exercises with answers

### Exercise 1: Decide what to share

A web and native app use the same brand blue and spacing scale. Should both share a `Button` component or a token module?

**Answer:** Start by sharing the token module. A button often needs renderer-specific semantics and accessibility behavior, so separate implementations may be clearer.

### Exercise 2: Find the mismatch

A layout uses `:hover` and `grid-template-columns` and is expected to work in a native app. What is wrong with this assumption?

**Answer:** Those are browser CSS concepts and may have no equivalent in React Native's style model. Rebuild the interaction and layout with native primitives and supported APIs.

### Exercise 3: Make layout explicit

Why might `flex-direction: row` need to be written in native code even when omitted on the web?

**Answer:** React Native's Flexbox defaults differ from the browser's; the main axis direction commonly defaults to column in native. Explicit styles prevent incorrect layout assumptions.

### Exercise 4: Test plan

Name one important web-only and one native-only interaction check.

**Answer:** Web: keyboard focus and focus-visible indication. Native: screen reader accessibility label/state and touch target behavior. Both require their own verification.

## 9. Challenge: create a cross-platform profile card

Design a profile card that appears in a web app and a native app. Write down shared tokens, shared behavior, and renderer-specific elements. Implement one platform-specific file per renderer and verify that both expose the same semantic information and accessible name.

**Solution outline:** Share color and spacing constants. On web, use an `article` with a semantic link or button and visible keyboard focus. On native, use `View`, `Text`, and `Pressable`, with accessibility labels and state. Test long names, large text, and narrow layouts in both environments.

## Key takeaways

- Browser CSS and native styles are separate rendering systems.
- Shared syntax does not mean shared support for selectors, units, or layout behavior.
- Share design tokens and intent where possible; use platform-specific implementations for platform semantics.
- Explicit layout values and renderer-specific accessibility checks improve reliability.

## References

- [styled-components: React Native](https://styled-components.com/docs/basics#react-native)
- [React Native: Style](https://reactnative.dev/docs/style)
- [React Native: Accessibility](https://reactnative.dev/docs/accessibility)
- [MDN: CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
