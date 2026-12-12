# Chapter 033: Testing Theme Variants and Rendered Behavior

A component that uses themes or variants has multiple meaningful outputs. Test the contract for each supported state, including default behavior. Avoid testing every possible internal detail; focus on what callers and users depend on.

## Render with a theme
 
A component that reads props.theme needs to be rendered under ThemeProvider in a test:
 
~~~tsx
const testTheme = {
  colors: {
    text: "#0f172a",
    surface: "#ffffff",
    action: "#1d4ed8",
  },
};

function renderWithTheme(ui: React.ReactElement) {
  return render(
    <ThemeProvider theme={testTheme}>
      {ui}
    </ThemeProvider>
  );
}

test("renders card content under the theme", () => {
  renderWithTheme(<Card>Saved lesson</Card>);
  expect(screen.getByText("Saved lesson")).toBeInTheDocument();
});
~~~
 
A project can create a shared render helper so every test does not repeat provider setup. Keep the helper small and allow per-test wrappers when a test needs a different theme.
 
## Test all finite variants
 
For a Button with primary, secondary, and danger states, verify the documented states. A table-driven test can reduce repetition:
 
~~~tsx
test.each([
  ["primary", "#1d4ed8"],
  ["secondary", "#e2e8f0"],
  ["danger", "#b91c1c"],
])("%s variant uses its background", (variant, background) => {
  render(<Button $variant={variant}>Continue</Button>);
  expect(screen.getByRole("button", { name: "Continue" }))
    .toHaveStyleRule("background", background);
});
~~~
 
Use the CSS matcher if you intentionally want to verify a declaration. Also test the default, disabled state, and keyboard behavior when they are part of the component contract. Do not make the test depend on a hash class.
 
## Check behavior as well as styles
 
A danger button should still have the correct label and invoke the correct callback. A dark theme should not make the text disappear. CSS assertions alone do not prove behavior; DOM assertions alone do not prove visual design. Choose a balanced suite:
 
- Semantic role and accessible name.
- Event behavior and disabled interaction.
- CSS rule for an important state.
- Browser or visual check for layout and contrast where relevant.
 
## Test system and custom themes
 
If a component supports two theme objects, render it with both. If a test only uses one provider theme, token names can be correct while the alternate theme omits a required value. Use the same type contract for theme objects and verify critical combinations.
 
Avoid writing a full copy of production theme values in dozens of tests. Import a stable test fixture or construct a minimal theme that includes only the contract the component needs.
 
## Exercises
 
### Exercise 1: Provider wrapper
 
Why does Card fail in a test when it expects props.theme.colors.surface?
 
**Answer:** It may be rendered outside ThemeProvider. Wrap it with a test theme or use a custom render helper.
 
### Exercise 2: Variant coverage
 
A Button supports three variants and a default. What should the test suite cover?
 
**Answer:** Cover each public variant and the default behavior, plus important semantic behavior such as the accessible name, disabled state, or click action.
 
### Exercise 3: Avoid snapshots alone
 
What is a limitation of one snapshot for a themed component?
 
**Answer:** It may only capture one theme and one state, and reviewers can overlook visual changes in a large snapshot. Add focused assertions for important behaviors and variants.
 
### Exercise 4: CSS vs behavior
 
A CSS matcher proves the danger background is red. Does that prove the delete action works?
 
**Answer:** No. Test the callback or confirmation flow separately. Visual style does not establish behavior.
 
## Challenge: Test two themes and one variant
 
Write a focused test plan for a card under light and dark themes and a primary Button. Include at least one semantic assertion and one style assertion.
 
**Sample solution:**
 
1. Render Card under light theme; find its heading by role and accessible name.
2. Render Card under dark theme; confirm the heading remains present and inspect its intended text/surface rules with the CSS matcher.
3. Render primary Button; query by role and name and verify its background declaration.
4. Click the button with user-event and assert the callback runs once.
 
The plan separates structure, styles, and behavior. A browser-based visual test can complement it for contrast and responsive layout.
 
## Key takeaways
 
- Render theme-dependent components under a ThemeProvider.
- Exercise every documented variant and its default.
- Pair CSS assertions with semantic and behavior tests.
- Test both theme objects when the component supports theme switching.
- Use browser or visual checks for layout and contrast.
 
## References
 
- [Styled Components: Testing](https://styled-components.com/docs/tooling#testing)
- [Testing Library: Custom render setup](https://testing-library.com/docs/react-testing-library/setup/)
- [jest-styled-components](https://github.com/styled-components/jest-styled-components)
- [Vitest: Test API](https://vitest.dev/api/)