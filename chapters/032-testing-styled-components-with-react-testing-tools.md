# Chapter 032: Testing Styled Components with React Testing Tools

Test styled components as React components. A useful test checks what a user can perceive or do: text, semantics, accessible names, disabled behavior, and interaction. Avoid coupling most tests to the generated class-name string, which is an implementation detail.

## Test rendered semantics
 
~~~tsx
import { render, screen } from "@testing-library/react";
import "@testing-library/jest-dom";
import { SaveButton } from "./SaveButton";

test("renders a save action", () => {
  render(<SaveButton onClick={() => {}}>Save article</SaveButton>);

  expect(
    screen.getByRole("button", { name: "Save article" })
  ).toBeInTheDocument();
});
~~~
 
The role and accessible name match how users and assistive technologies find the button. This test remains useful if the component's CSS changes.
 
## Test behavior, not class text
 
~~~tsx
import userEvent from "@testing-library/user-event";

test("calls the action when activated", async () => {
  const user = userEvent.setup();
  const onSave = vi.fn();

  render(<SaveButton onClick={onSave}>Save article</SaveButton>);
  await user.click(screen.getByRole("button", { name: "Save article" }));

  expect(onSave).toHaveBeenCalledTimes(1);
});
~~~
 
For Jest, use jest.fn() instead of vi.fn(). Use the test runner already configured in the project. A button should also work with keyboard activation through native semantics; user-event can simulate realistic interactions.
 
## Inspect styles with the right tool
 
In jsdom, getComputedStyle does not reliably resolve CSS injected into style tags by styled-components. The official tooling guide recommends toHaveStyleRule from jest-styled-components for assertions about emitted CSS:
 
~~~tsx
import "jest-styled-components";

test("uses the primary color", () => {
  render(<SaveButton $variant="primary">Save</SaveButton>);
  expect(screen.getByRole("button", { name: "Save" }))
    .toHaveStyleRule("background", "#1d4ed8");
});
~~~
 
Follow the matcher version and test runner setup for the project. If you test real visual rendering, use a browser-based test or visual regression tool. A DOM-only test does not prove layout, contrast, or responsive behavior in a real browser.
 
## Test accessibility states
 
For a disabled action:
 
~~~tsx
test("does not enable a disabled action", () => {
  render(
    <SaveButton disabled onClick={() => {}}>
      Save
    </SaveButton>
  );

  expect(
    screen.getByRole("button", { name: "Save" })
  ).toBeDisabled();
});
~~~
 
Testing Library's role query and disabled matcher check meaningful behavior, not a gray color token. You can test that a focus indicator rule exists separately, but keyboard interaction and browser behavior still need appropriate coverage.
 
## Keep snapshots focused
 
Snapshots can help review a stable component's structure and CSS, especially when jest-styled-components transforms generated class output into readable rules. Huge full-page snapshots are noisy and easy to approve without reading. Prefer focused snapshots and direct assertions for important behavior.
 
Do not assert exact generated class strings. A compiler plugin or package update can change them without changing the user-visible result.
 
## Exercises
 
### Exercise 1: Query the button
 
Why is getByRole with a button name better than querying a generated class?
 
**Answer:** It verifies semantic behavior and accessible text that users rely on. Generated classes are internal implementation details.
 
### Exercise 2: CSS assertion in jsdom
 
Why might toHaveStyle from a general DOM matcher fail to see a styled-components rule?
 
**Answer:** jsdom may not resolve CSS injected in style tags through getComputedStyle the same way as a browser. The official tooling guide recommends the styled-components-aware toHaveStyleRule matcher for CSS assertions.
 
### Exercise 3: Test the action
 
What should a test assert after the user activates Save?
 
**Answer:** Assert that the expected callback or user-visible state change occurred. Do not only check that the component has a generated class.
 
### Exercise 4: Visual confidence
 
Does a passing role query prove the button has sufficient contrast?
 
**Answer:** No. Semantic tests do not measure visual contrast. Use design review, contrast analysis, browser testing, and appropriate visual checks.
 
## Challenge: Test a disabled and enabled button
 
Write one test that the button can be found by role and another that confirms a disabled button cannot be activated. Include the label in each query.
 
**One possible solution:**
 
~~~tsx
test("exposes the save action by its accessible name", () => {
  render(<SaveButton onClick={() => {}}>Save article</SaveButton>);
  expect(
    screen.getByRole("button", { name: "Save article" })
  ).toBeInTheDocument();
});

test("disabled state is reflected in the native button", () => {
  render(
    <SaveButton disabled onClick={() => {}}>
      Save article
    </SaveButton>
  );
  expect(
    screen.getByRole("button", { name: "Save article" })
  ).toBeDisabled();
});
~~~
 
For a full suite, use user-event to attempt activation and assert the callback was not called. Add a CSS rule assertion only if the visual disabled styling is part of the component contract.
 
## Key takeaways
 
- Test semantics and behavior before generated classes.
- Use role and accessible-name queries for interactive components.
- Use styled-components-aware matchers for injected CSS when needed.
- jsdom tests do not prove actual browser layout or contrast.
- Keep snapshots small and reviewable.
 
## References
 
- [Styled Components: Testing](https://styled-components.com/docs/tooling#testing)
- [Testing Library: Guiding principles](https://testing-library.com/docs/guiding-principles/)
- [Testing Library: ByRole](https://testing-library.com/docs/queries/byrole/)
- [jest-styled-components](https://github.com/styled-components/jest-styled-components)