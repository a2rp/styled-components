# 043 — styled-components for React Native

styled-components includes a React Native entry point that creates React Native style objects instead of browser CSS. The API feels familiar, but the platform is different: there is no DOM, no stylesheet cascade, and only a supported subset of CSS-like properties.

This chapter introduces the native entry point and helps you decide when sharing styled component code is useful. Check the compatibility of the exact `styled-components`, React Native, and Expo versions in your project before relying on a particular feature.

## 1. Use the native entry point

In a React Native app, import from `styled-components/native`:

```tsx
import styled from 'styled-components/native';

const Screen = styled.View`
  flex: 1;
  padding: 24px;
  background-color: #f8fafc;
`;

const Title = styled.Text`
  color: #0f172a;
  font-size: 24px;
  font-weight: bold;
`;

export function WelcomeScreen() {
  return (
    <Screen>
      <Title>Welcome</Title>
    </Screen>
  );
}
```

The primitives correspond to React Native components such as `View`, `Text`, `Pressable`, and `Image`. Use the actual native primitive for layout and interaction; a web `div` or `button` does not exist in the native renderer.

## 2. The style model differs from browser CSS

React Native does not parse browser CSS text. styled-components' native entry point parses the familiar template syntax and converts supported declarations to native style props. This is not the entire web CSS language.

Examples of practical differences:

- Native layout uses Flexbox, with defaults that differ from the web (for example, the main axis direction).
- Some CSS properties, selectors, pseudo-classes, and browser features have no native equivalent.
- Values and units must follow React Native's style rules.
- There is no cascade from arbitrary external stylesheets in the browser sense.
- Styling is attached to native component props rather than emitted into a browser `<style>` tag.

Consult React Native's style reference and the styled-components Native docs for supported values. Do not assume every web snippet in earlier chapters works unchanged on native.

## 3. Props, themes, and variants

Props can drive styles, much like on the web. Use transient props for styling-only values so that they are not passed to the native component as unintended props:

```tsx
import styled from 'styled-components/native';

type ButtonProps = { $disabled?: boolean };

const ButtonSurface = styled.Pressable<ButtonProps>`
  padding: 12px 16px;
  border-radius: 8px;
  background-color: ${props => props.$disabled ? '#94a3b8' : '#2563eb'};
`;

const ButtonLabel = styled.Text`
  color: white;
  font-weight: bold;
`;

export function SaveButton({ disabled }: { disabled: boolean }) {
  return (
    <ButtonSurface $disabled={disabled} disabled={disabled} accessibilityRole="button">
      <ButtonLabel>Save</ButtonLabel>
    </ButtonSurface>
  );
}
```

The `disabled` prop is passed to the real Pressable because it controls behavior; `$disabled` is only for styling. Keep those responsibilities clear.

A theme provider can supply shared values in a normal React Native tree where context is supported. Keep theme token shapes typed and test on-device. If a component must work in RSC, refer to the RSC boundary guidance instead of assuming React context is universally available.

## 4. Dynamic style values

Native style values often come from measurements, user settings, or platform APIs. Validate the values and keep dynamic combinations bounded. Avoid constructing arbitrary style text from user input. For values with native units or platform-specific types, follow the React Native style type definitions rather than web CSS assumptions.

A common layout should use flex and spacing values rather than absolute coordinates:

```tsx
const Row = styled.View`
  flex-direction: row;
  align-items: center;
  gap: 12px;
`;
```

Check the minimum React Native version supported by your app for a property such as `gap`. If an older target does not support it, use margins or a small wrapper style that matches that platform's behavior.

## 5. Accessibility and platform behavior

Styled components do not automatically make a control accessible. Use native accessibility props, labels, roles, and states. Test with screen readers and on both iOS and Android.

For example, a pressable should communicate its action and disabled state through the native accessibility and interaction props. Styling such as reduced opacity is only a visual cue.

```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel="Save changes"
  accessibilityState={{ disabled }}
  disabled={disabled}
>
  <Text>Save</Text>
</Pressable>
```

Also consider safe areas, dynamic text sizing, touch target size, platform navigation patterns, and contrast. Native visual conventions differ from a responsive browser page.

## 6. Share design tokens, not every component

A monorepo can often share color tokens, spacing decisions, and naming conventions between web and native. It is not always wise to share the exact component implementation. A web `button` and a native `Pressable` have different semantics and capabilities.

Useful sharing approaches include:

- A platform-neutral token package exporting colors and spacing.
- Separate web and native components that use the same design decisions.
- Platform-specific files such as `Button.web.tsx` and `Button.native.tsx` where the framework supports resolution.

Keep accessibility and platform behavior explicit even when visual design is shared.

## 7. Exercises with answers

### Exercise 1: Select the correct import

A React Native screen imports `styled` from `styled-components` and attempts `styled.View`. What should it use?

**Answer:** Import from `styled-components/native` so the library creates styles for React Native primitives.

### Exercise 2: Identify a web-only assumption

A developer copies a `:hover` rule and a `div` component from a web chapter into native code. Why will this not translate directly?

**Answer:** React Native has no browser DOM or pointer hover selector in the web CSS sense. Use native components and a platform-appropriate interaction state.

### Exercise 3: Separate style and behavior props

Why pass both `$disabled` and `disabled` to the example Pressable?

**Answer:** `$disabled` controls visual styling and should not be forwarded. `disabled` controls the actual Pressable behavior and accessibility state.

### Exercise 4: Plan a shared package

What is safer to share between web and native: a button implementation or a color token map?

**Answer:** A color token map is broadly platform-neutral. Buttons often need separate implementations because their primitives, semantics, accessibility, and interactions differ.

## 8. Challenge: build a native profile panel

Create a native profile panel with a row layout, a text label, and a Pressable action. Use a shared color token, an explicit transient styling prop for one visual variant, and accessible labels. Test it on both iOS and Android, including large text and disabled states.

**Solution checklist:** Import from `styled-components/native`; use `View`/`Text`/`Pressable`; apply `accessibilityRole`, `accessibilityLabel`, and disabled state; do not rely on web selectors; verify layout and spacing on both target platforms.

## Key takeaways

- Use the `styled-components/native` entry point with React Native primitives.
- Familiar template syntax does not mean the full browser CSS language is available.
- Keep styling props separate from native behavior and accessibility props.
- Share platform-neutral tokens where useful; implement platform semantics appropriately.
- Validate compatibility against your React Native and styled-components versions.

## References

- [styled-components: React Native](https://styled-components.com/docs/basics#react-native)
- [React Native: Style](https://reactnative.dev/docs/style)
- [React Native: Accessibility](https://reactnative.dev/docs/accessibility)
- [React Native: Pressable](https://reactnative.dev/docs/pressable)
