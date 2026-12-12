# Chapter 020: ThemeProvider and Context-Based Themes

ThemeProvider makes a theme object available to styled components below it in the React tree. A component can read shared values through its theme prop. This keeps design values centralized while allowing components to remain reusable.

## Define and provide a theme

~~~jsx
import styled, { ThemeProvider } from "styled-components";

const lightTheme = {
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
  },
};

const Page = styled.main`
  min-height: 100vh;
  padding: ${(props) => props.theme.space.medium};
  background: ${(props) => props.theme.colors.page};
  color: ${(props) => props.theme.colors.text};
`;

const Card = styled.article`
  padding: ${(props) => props.theme.space.medium};
  background: ${(props) => props.theme.colors.surface};
  border: 1px solid ${(props) => props.theme.colors.border};
`;

function App() {
  return (
    <ThemeProvider theme={lightTheme}>
      <Page>
        <Card>Saved articles appear here.</Card>
      </Page>
    </ThemeProvider>
  );
}
~~~
 
ThemeProvider supplies the object to descendants using React context. If a styled component renders outside the provider, it may receive an empty or default theme depending on the setup. Provide a safe theme for every app tree that expects theme values.
 
## Keep theme data stable
 
Define theme objects outside render functions when their values do not change. Recreating a new object on every render changes its reference and can cause avoidable context updates. If the theme is selected dynamically, memoize or store the selected theme appropriately.
 
~~~jsx
const themes = {
  light: lightTheme,
  dark: darkTheme,
};

function App({ mode }) {
  return (
    <ThemeProvider theme={themes[mode] ?? themes.light}>
      <Page />
    </ThemeProvider>
  );
}
~~~
 
This example selects one of two existing objects. In a real app, type mode as light or dark and persist the user's preference according to the product requirements.
 
## Nested themes
 
A nested ThemeProvider can override or derive values for a subtree. A function theme receives the outer theme and returns a new theme. This is powerful but should be used sparingly:
 
~~~jsx
<ThemeProvider theme={lightTheme}>
  <Page>
    <ThemeProvider
      theme={(outerTheme) => ({
        ...outerTheme,
        colors: {
          ...outerTheme.colors,
          action: "#7c3aed",
        },
      })}
    >
      <BrandPanel />
    </ThemeProvider>
  </Page>
</ThemeProvider>
~~~
 
Copy nested objects when replacing one value. If you mutate the outer theme or discard other keys, unrelated components may break. Prefer a small number of clear theme boundaries, such as a branded panel, rather than nesting providers for every component.
 
## Theme context and rendering environments
 
ThemeProvider relies on React context. This matters in server components and frameworks with distinct server and client component boundaries. Modern styled-components versions have version-specific guidance for React Server Components; CSS custom properties or createTheme may be more appropriate in server-only areas. Chapter 038 covers the boundary. Do not assume a context-based theme works in every rendering environment.
 
## Exercises
 
### Exercise 1: Find the provider
 
A Card reads props.theme.colors.surface but renders outside any ThemeProvider. What should you inspect?
 
**Answer:** Check whether an outer provider exists in the rendered React tree, whether a default theme is configured, and whether the component is rendered in a server/client environment where context is supported.
 
### Exercise 2: Avoid object recreation
 
Why define a constant theme outside a component instead of creating the same object literal on every render?
 
**Answer:** A new object has a new reference on every render, which can trigger avoidable context updates and styling work. Stable theme objects keep unchanged values referentially stable.
 
### Exercise 3: Preserve nested values
 
When changing only the action color in a nested theme, why spread the existing colors object?
 
**Answer:** Without copying the other color keys, the nested theme would replace the entire colors object and components may lose page, text, surface, or border values.
 
### Exercise 4: Choose the right environment
 
A server component depends on ThemeProvider context. What should you verify before relying on it?
 
**Answer:** Verify the exact styled-components version and the framework's React Server Components behavior in current official docs. ThemeProvider context may not be available in server components; CSS variable-based theming may be needed.
 
## Challenge: Add theme-aware text
 
Create a Text component that reads a semantic text token and render it under ThemeProvider. Keep the theme object at module scope.
 
**One possible solution:**
 
~~~jsx
const theme = {
  colors: {
    text: "#0f172a",
    page: "#f8fafc",
  },
};

const Text = styled.p`
  margin: 0;
  color: ${(props) => props.theme.colors.text};
`;

function Example() {
  return (
    <ThemeProvider theme={theme}>
      <main style={{ background: theme.colors.page }}>
        <Text>Theme values are shared through context.</Text>
      </main>
    </ThemeProvider>
  );
}
~~~
 
The example demonstrates context, though a larger application may also theme the page wrapper with styled-components or CSS variables rather than inline style.
 
## Key takeaways
 
- ThemeProvider makes a theme object available to styled descendants.
- Keep theme objects stable when their values are unchanged.
- Nested themes should preserve existing token keys.
- Limit provider nesting to meaningful boundaries.
- Verify context support for server components and use version-specific guidance.
 
## References
 
- [Styled Components: Theming](https://styled-components.com/docs/advanced#theming)
- [Styled Components: ThemeProvider API](https://styled-components.com/docs/api#themeprovider)
- [Styled Components: React Server Components](https://styled-components.com/docs/advanced#react-server-components)
- [React: useContext](https://react.dev/reference/react/useContext)