# Chapter 019: Theming Concepts and Design Tokens

A theme is a shared collection of design decisions: colors, spacing, typography, radii, and other values used across components. A token gives a repeated value a name. Instead of repeating a hex color in many components, name the role and use that role consistently.

## Values and semantic tokens

A raw palette might contain:
 
~~~js
const palette = {
  blue600: "#2563eb",
  gray900: "#0f172a",
  gray200: "#e2e8f0",
};
~~~
 
These names describe appearance. Semantic tokens describe purpose:
 
~~~js
const lightTheme = {
  colors: {
    text: "#0f172a",
    surface: "#ffffff",
    page: "#f8fafc",
    border: "#cbd5e1",
    action: "#1d4ed8",
    onAction: "#ffffff",
    danger: "#b91c1c",
  },
  space: {
    small: "0.5rem",
    medium: "1rem",
    large: "1.5rem",
  },
  radius: {
    control: "0.5rem",
    card: "0.75rem",
  },
};
~~~
 
A button can ask for the action color without knowing whether it is blue, green, or something else. A dark theme can map action to another color without changing the button's component code.
 
## Why tokens help
 
Tokens reduce repeated values and make coordinated updates easier. If every card uses the same border token, the design can change that border in one theme object. Tokens also communicate intent: text, surface, action, and danger are easier to discuss than a collection of unexplained color literals.
 
Tokens should not become an enormous abstraction for every CSS value. Promote a value to a token when it is repeated, meaningful, or expected to vary by theme. A one-off illustration detail may remain local CSS.
 
## A component reading a theme
 
styled-components can expose a theme object to style interpolations when the component is rendered inside a ThemeProvider. Chapter 020 covers provider setup. Conceptually, the component requests a semantic value:
 
~~~jsx
const Card = styled.article`
  background: ${(props) => props.theme.colors.surface};
  color: ${(props) => props.theme.colors.text};
  border: 1px solid ${(props) => props.theme.colors.border};
  border-radius: ${(props) => props.theme.radius.card};
  padding: ${(props) => props.theme.space.medium};
`;
~~~
 
The component depends on the token contract, not the specific color values. If the theme shape changes, update the theme and types together. Keep token names stable enough for component authors to understand their purpose.
 
## Color roles and contrast
 
A theme is not only about matching colors. Text and controls must remain readable in every theme. Check contrast for normal text, large text, borders that communicate control boundaries, focus rings, and disabled states. Do not assume a dark theme is accessible simply because it uses a dark background.
 
Some roles should be distinct: page versus surface, text versus muted text, action versus danger. If the same token is used for incompatible purposes, future design updates become difficult.
 
## Choosing token scale
 
Spacing tokens can follow a small scale, such as small, medium, large, and extra-large. Use consistent units and document the intended rhythm. Avoid adding a new token for every pixel measurement unless the design really requires it.
 
Typography tokens can include font families, sizes, weights, line heights, and letter spacing. A shared type scale makes headings and body copy consistent. Components can still have local rules for a unique visual requirement.
 
## Exercises
 
### Exercise 1: Replace a literal
 
Five components repeat the same page background hex value. What is one benefit of a page token?
 
**Answer:** A named page token centralizes the value and communicates its role. A theme change can update the page background consistently without editing every component.
 
### Exercise 2: Semantic or appearance name
 
Which is more useful for a button background across light and dark themes: blue600 or action?
 
**Answer:** action is usually more semantic because it describes what the color does. A raw palette token can still exist beneath the semantic mapping.
 
### Exercise 3: Token everything?
 
Should a unique decorative shape's one-off offset always become a global token?
 
**Answer:** No. Tokens are most useful for repeated, meaningful, or theme-varying decisions. Unnecessary tokens make the system harder to navigate.
 
### Exercise 4: Theme accessibility
 
What should you check after changing surface and text colors?
 
**Answer:** Check text contrast, control boundaries, focus indicators, and important state colors across the affected contexts. Also verify the actual rendered combinations rather than judging each color alone.
 
## Challenge: Design a small theme contract
 
Define tokens for page, surface, text, border, action, and three spacing values. Explain which components might use each token.
 
**One possible solution:**
 
~~~js
const theme = {
  colors: {
    page: "#f8fafc",
    surface: "#ffffff",
    text: "#0f172a",
    border: "#cbd5e1",
    action: "#1d4ed8",
  },
  space: {
    small: "0.5rem",
    medium: "1rem",
    large: "1.5rem",
  },
};
~~~
 
PageShell can use colors.page, Card can use colors.surface and colors.border, body copy can use colors.text, and a primary action can use colors.action. Components should consume the same names across themes.
 
## Key takeaways
 
- A theme stores shared design decisions.
- Semantic tokens express purpose; palette tokens express raw values.
- Tokens help consistency and enable theme changes without rewriting components.
- Promote repeated or meaningful values, not every one-off declaration.
- Check contrast and focus states for every theme.
 
## References
 
- [Styled Components: Theming](https://styled-components.com/docs/advanced#theming)
- [Styled Components: ThemeProvider API](https://styled-components.com/docs/api#themeprovider)
- [W3C: Understanding contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [Design Tokens Community Group](https://www.designtokens.org/)