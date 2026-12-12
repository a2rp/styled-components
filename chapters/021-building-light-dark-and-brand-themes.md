# Chapter 021: Building Light, Dark, and Brand Themes

A dark theme is not just a dark background. It is a complete set of coordinated roles for page, surface, text, border, action, and status colors. This chapter builds two themes with the same shape and lets a user switch between them.

## Keep one token contract

~~~jsx
const lightTheme = {
  colors: {
    page: "#f8fafc",
    surface: "#ffffff",
    text: "#0f172a",
    mutedText: "#475569",
    border: "#cbd5e1",
    action: "#1d4ed8",
    onAction: "#ffffff",
  },
};

const darkTheme = {
  colors: {
    page: "#0b1220",
    surface: "#111c2e",
    text: "#f8fafc",
    mutedText: "#cbd5e1",
    border: "#334155",
    action: "#93c5fd",
    onAction: "#0b1220",
  },
};
~~~
 
Both objects have the same structure. Components can request colors.text without checking whether the current mode is light or dark:
 
~~~jsx
const Page = styled.main`
  min-height: 100vh;
  background: ${(props) => props.theme.colors.page};
  color: ${(props) => props.theme.colors.text};
`;

const Card = styled.article`
  padding: 1rem;
  border: 1px solid ${(props) => props.theme.colors.border};
  background: ${(props) => props.theme.colors.surface};
`;
~~~
 
The component uses semantic tokens and does not contain a theme-mode conditional.
 
## Switch the provider theme
 
A simple switch can use React state:
 
~~~jsx
function App() {
  const [mode, setMode] = React.useState("light");
  const theme = mode === "dark" ? darkTheme : lightTheme;

  function toggleMode() {
    setMode((current) => (current === "light" ? "dark" : "light"));
  }

  return (
    <ThemeProvider theme={theme}>
      <Page>
        <button type="button" onClick={toggleMode}>
          Switch to {mode === "light" ? "dark" : "light"} theme
        </button>
        <Card>Theme-aware content</Card>
      </Page>
    </ThemeProvider>
  );
}
~~~
 
This example stores mode as a small string, selects a stable theme object, and wraps the content once. A production toggle should expose its current state clearly. Consider aria-pressed for a toggle control or use a label that accurately states the action.
 
## Persisting a preference
 
If the product should remember a choice, localStorage can persist it. Access browser storage only in a browser-safe way. Server-rendered apps need extra care because the server does not know a browser's local preference unless it is sent through a cookie or other request data. Initializing to one theme on the server and another on the client can cause a flash or hydration mismatch.
 
Keep the preference optional. Many users expect the operating system theme, so a robust selector may support system, light, and dark modes rather than only a binary switch. Chapter 037 and 047 discuss framework rendering and visual flicker.
 
## Verify contrast for each theme
 
For each theme, test:
 
- Body text on the page and surface backgrounds.
- Muted text, which still needs to be readable.
- Action labels on action backgrounds.
- Focus outlines and control boundaries.
- Error, success, and warning states.
 
Do not simply invert every color. Some colors that work on white do not have enough contrast on dark surfaces. Choose and verify each semantic combination.
 
## Brand theme variation
 
A brand can often reuse the same token contract with different action or accent values. This lets shared components remain unchanged:
 
~~~js
const partnerTheme = {
  ...lightTheme,
  colors: {
    ...lightTheme.colors,
    action: "#6d28d9",
  },
};
~~~
 
Keep the rest of the token shape intact. Avoid creating a separate component implementation for each brand when only a small set of tokens changes.
 
## Exercises
 
### Exercise 1: Preserve the theme shape
 
Why should lightTheme and darkTheme expose the same keys?
 
**Answer:** Components can use the same token paths in either mode without branching. Matching shapes also help TypeScript catch missing tokens.
 
### Exercise 2: Avoid a flash
 
A server renders the light theme, but the browser immediately switches to a stored dark theme. What might users see?
 
**Answer:** They may see a brief light-to-dark flash, and server/client markup can differ in some setups. Choose a server-aware preference strategy or use CSS variables and a consistent initial state.
 
### Exercise 3: Contrast review
 
Why should muted text still be tested for contrast?
 
**Answer:** Muted text is still content. Lower visual emphasis does not remove the need for readable text contrast.
 
### Exercise 4: State the toggle clearly
 
What is a better button label than “Toggle” for a theme switch?
 
**Answer:** A label such as “Switch to dark theme” or a clearly exposed pressed state tells users what will happen. The exact wording should reflect whether the control describes the current mode or the action.
 
## Challenge: Add a three-mode selector
Create a theme selection control for light, dark, and system modes. Write the state and selection logic, and state one thing a production system mode needs to observe.
 
**One possible solution:**
 
~~~jsx
function ThemeSettings() {
  const [preference, setPreference] = React.useState("system");
  const systemPrefersDark = useSystemColorScheme();
  const mode =
    preference === "system"
      ? (systemPrefersDark ? "dark" : "light")
      : preference;
  const theme = mode === "dark" ? darkTheme : lightTheme;

  return (
    <ThemeProvider theme={theme}>
      <label>
        Color theme
        <select
          value={preference}
          onChange={(event) => setPreference(event.target.value)}
        >
          <option value="system">Use device setting</option>
          <option value="light">Light</option>
          <option value="dark">Dark</option>
        </select>
      </label>
      <Page>Current mode: {mode}</Page>
    </ThemeProvider>
  );
}
~~~
 
useSystemColorScheme is a placeholder for an application hook that observes the prefers-color-scheme media query and updates when it changes. Persist the user's explicit preference if required, but do not override system mode when the user chose system.
 
## Key takeaways
 
- Light and dark themes should share one token contract.
- Components consume semantic values rather than branching on theme mode.
- Select stable theme objects and wrap the intended application subtree.
- Handle persisted preference carefully in server-rendered apps.
- Test contrast and focus indication in every theme.
 
## References
 
- [Styled Components: Theming](https://styled-components.com/docs/advanced#theming)
- [MDN: prefers-color-scheme](https://developer.mozilla.org/docs/Web/CSS/@media/prefers-color-scheme)
- [W3C: Contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [React: useState](https://react.dev/reference/react/useState)