# Chapter 022: CSS Custom Properties and createTheme

CSS custom properties, often called CSS variables, are values declared with names such as --color-action and read with var(). They cascade through the DOM. styled-components can use these browser-native values, and v6.4+ provides createTheme to derive CSS variable references from a theme object.

Check the installed version before using createTheme. It is documented for styled-components v6.4 and later. On older versions, write CSS custom properties yourself or use the theme approach supported by that version.

## Use CSS variables directly

~~~jsx
const AppFrame = styled.div`
  --color-text: #0f172a;
  --color-surface: #ffffff;
  --space-card: 1rem;

  color: var(--color-text);
  background: var(--color-surface);
`;
 
const Card = styled.article`
  padding: var(--space-card, 1rem);
  background: var(--color-surface, white);
  color: var(--color-text, black);
`;
~~~
 
A variable declared on a parent is available to its descendants through the CSS cascade. var() can provide a fallback used when a variable is not defined. CSS variables can change without rebuilding every component's style rule.
 
## Create a theme from an object
 
With v6.4+, createTheme converts leaf values into CSS variable references:
 
~~~jsx
import styled, { createTheme } from "styled-components";

const theme = createTheme({
  colors: {
    primary: "#1d4ed8",
    text: "#0f172a",
  },
  spacing: {
    medium: "1rem",
  },
});

const Button = styled.button`
  background: ${theme.colors.primary};
  color: white;
  padding: ${theme.spacing.medium};
`;
~~~
 
On web, theme.colors.primary is a CSS value like var(--sc-colors-primary, #1d4ed8). Interpolate the token directly in a CSS-value position. Do not try to concatenate it with JavaScript arithmetic as though it were the original number; use CSS calc() when combining CSS values.
 
Mount the generated global style so the CSS variables are declared:
 
~~~jsx
function App() {
  return (
    <>
      <theme.GlobalStyle />
      <MainContent />
    </>
  );
}
~~~
 
createTheme also exposes a vars object for referencing generated custom property names in overrides. This avoids manually repeating the internal variable naming convention. See the API reference before using advanced override patterns.
 
## Custom prefix and selector
 
You can provide a prefix to avoid variable-name collisions when embedding a widget into a host page:
 
~~~js
const theme = createTheme(
  { colors: { primary: "#1d4ed8" } },
  { prefix: "reading", selector: ":root" }
);
~~~
 
Use a selector appropriate for the application boundary. For a Shadow DOM host, the selector may need to target :host. Confirm the exact API options against the installed version's documentation.
 
## When CSS variables are useful
 
CSS variables are a good fit for theme switching, values that should cascade to a subtree, and runtime changes that should not create a unique CSS rule for every component instance. They are also useful when styling must work in React Server Components where React context is unavailable, subject to the version's documented support.
 
A regular ThemeProvider and a CSS-variable theme solve related but different problems. ThemeProvider gives JavaScript style interpolations a theme object through context. CSS custom properties are resolved by the browser cascade. Choose based on where the value is consumed and which rendering environments must support it.
 
## Exercises
 
### Exercise 1: Read a fallback
 
What does var(--color-text, black) do if --color-text is not defined?
 
**Answer:** The browser uses black as the fallback value.
 
### Exercise 2: Check version support
 
Your application uses styled-components v6.2. Can you assume createTheme is available?
 
**Answer:** No. The documented helper requires v6.4+. Upgrade deliberately or use CSS custom properties directly.
 
### Exercise 3: JavaScript arithmetic
 
Why should you not add a number directly to a generated theme token in JavaScript?
 
**Answer:** The token is a CSS variable reference string, not necessarily the raw numeric value. Use CSS calc() to combine CSS lengths, or retain a separate numeric source when JavaScript arithmetic is truly required.
 
### Exercise 4: Scope a variable
 
A panel needs a one-off accent color only for its descendants. Where can you declare the custom property?
 
**Answer:** Declare it on the panel root so it cascades to descendants, or use a scoped theme selector. Avoid changing a global root value if the intent is local.
 
## Challenge: Build a CSS-variable card theme
 
Create a theme with surface, text, border, and spacing values, render its generated global style, and use the tokens directly in a Card.
 
**One possible solution:**
 
~~~jsx
const theme = createTheme({
  colors: {
    surface: "#ffffff",
    text: "#0f172a",
    border: "#cbd5e1",
  },
  space: {
    card: "1rem",
  },
});

const Card = styled.article`
  padding: ${theme.space.card};
  color: ${theme.colors.text};
  background: ${theme.colors.surface};
  border: 1px solid ${theme.colors.border};
`;

function ReadingPage() {
  return (
    <>
      <theme.GlobalStyle />
      <Card>Theme values come from CSS custom properties.</Card>
    </>
  );
}
~~~
 
This code assumes styled-components v6.4 or later. Verify the generated CSS variables in developer tools and test the card when the values change.
 
## Key takeaways
 
- CSS custom properties cascade and are resolved by the browser.
- createTheme is documented for styled-components v6.4+.
- Render the generated GlobalStyle so variables are declared.
- Use generated tokens directly in CSS; use calc() for CSS arithmetic.
- CSS variables can help with theming and server-component boundaries.
 
## References
 
- [Styled Components: createTheme API](https://styled-components.com/docs/api#createtheme)
- [Styled Components: Advanced theming](https://styled-components.com/docs/advanced#theming)
- [MDN: Using CSS custom properties](https://developer.mozilla.org/docs/Web/CSS/Using_CSS_custom_properties)