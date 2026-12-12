# Chapter 001: Course Roadmap and Learning Setup

Welcome! This course teaches styled-components by building small, understandable examples and gradually combining them into a component library. You will learn how CSS can live beside React components, how to create reusable styles, how to make themes and responsive layouts, and how to test and render the result safely.

The goal is not to replace your knowledge of CSS. styled-components lets you write familiar CSS and associate it with React components. Good CSS fundamentals still matter: the cascade, selectors, layout, responsive rules, focus states, and accessible color contrast all continue to apply.

## What you will be able to do

By the end, you should be able to:

1. Create styled versions of HTML elements and existing React components.
2. Pass typed or ordinary props to select a small set of visual variants.
3. Build shared themes, design tokens, global styles, and accessible responsive components.
4. Test rendered behavior instead of relying only on generated class names.
5. Configure tooling and server rendering for the version and framework you use.
6. Diagnose common prop warnings, hydration mismatches, duplicate package instances, and performance issues.
7. Review a styled-components integration for security, accessibility, and maintainability.

## What you need before starting

You do not need previous experience with CSS-in-JS. You should be able to read basic JavaScript and JSX. It helps to recognize these CSS ideas:

- A selector chooses elements, such as a class selector or a button selector.
- A declaration is a property and a value, such as color set to navy.
- The cascade decides which matching declaration wins.
- A media query applies rules when a condition, often viewport width, is true.
- A pseudo-class describes a state such as hover, focus, or disabled.

If one of those terms is unfamiliar, that is fine. Chapter 002 reviews React and CSS foundations. Later chapters revisit selectors, responsive layouts, and focus behavior through practical components.

## Keep a small practice project

Use a local React application you can freely change. The exact starter tool is not important for the first lessons. Vite is a common option for a small learning project, but use the setup appropriate to your environment and current React version.

Once you have a project, install the package using its package manager. For npm, the basic command is:

~~~sh
npm install styled-components
~~~

For Yarn:

~~~sh
yarn add styled-components
~~~

For pnpm:

~~~sh
pnpm add styled-components
~~~

Do not install multiple package-manager lockfiles for the same project. Use the package manager already selected by the project. Keep the lockfile in version control so collaborators and CI install consistent dependencies.

Check the version actually installed:

~~~sh
npm ls styled-components
~~~

Version awareness is important. This course uses the stable v6 API for most examples. The official documentation currently also describes v7 alpha work. Alpha releases can change; Chapter 046 discusses them separately. Do not assume an alpha API is stable just because it appears in the latest documentation.

## A practical learning loop

For each chapter, use this repeatable sequence:

1. **Read the idea.** Identify the problem the API solves.
2. **Type the example.** Avoid copy-paste for the first pass; typing helps you notice JSX and CSS syntax.
3. **Predict the result.** Before refreshing, say what the browser should display.
4. **Change one value.** For example, change a spacing token or a variant prop.
5. **Inspect the page.** Check the visual result, browser console, and rendered HTML when relevant.
6. **Do the exercise.** Attempt it before reading the answer.
7. **Explain the tradeoff.** Ask whether the solution is clear, accessible, and appropriate for the size of the component.

This method prevents a common beginner problem: getting an example to render without understanding why it works.

## The course project

The course gradually builds a small interface kit for a fictional reading-list application. It will contain:

- A page shell and typography rules.
- Buttons with primary, secondary, and danger variants.
- Form controls with visible focus and invalid states.
- Cards, badges, and a responsive list.
- Light and dark themes.
- Tests for important behavior.
- A server-rendered version and a production-readiness review.

Each piece is intentionally small. You can reuse the patterns in a larger app, but you should not create abstractions before you can name the repeated problem they solve.

## A note about component placement

Styled component definitions should normally live at module scope, outside the React render function. A component definition creates a component identity and a style rule. Recreating it during every render can produce new component identities, unnecessary work, and problems with state preservation.

Prefer this overall shape:

~~~jsx
// Define reusable styled components once at module scope.
// Then render them inside the React component.
function ReadingList() {
  return <main>{/* page content */}</main>;
}
~~~

The following chapters will show the actual styled declaration and explain why its location matters.

## Exercises

### Exercise 1: Identify the building blocks

In the CSS declaration padding set to 12 pixels, name the property and the value.

**Answer:** The property is padding; the value is 12 pixels. The property describes which style is being set, and the value supplies its setting.

### Exercise 2: Plan your first component

Choose a simple interface element from an app you know. Write down its semantic HTML element, two visual states, and one behavior that should remain accessible.

**Sample answer:** A save action should be a button. It has default and saved states. It must have a visible keyboard focus indicator, and its label should tell a screen-reader user whether the item is saved.

### Exercise 3: Confirm the installed dependency

Run the version check from this chapter. What should you do if your project reports a different major version than the examples?

**Answer:** Check that version's official documentation and migration notes before copying version-specific APIs. Do not force-install another major version without considering the project's existing dependencies.

### Exercise 4: Diagnose the location

A teammate defines a styled button inside a component function that renders a list of 100 items. Name one reason this may be a problem.

**Answer:** The styled component is recreated during each parent render, instead of reusing one stable component definition. That can lead to avoidable work and component identity changes. Move the styled definition to module scope unless a framework-specific pattern explicitly requires otherwise.

## Challenge: Create a learning checklist

Write a short checklist for your practice project with one item each for styling, accessibility, testing, and version safety.

**One possible solution:**

- Styling: I can change spacing and color without duplicating an entire component.
- Accessibility: Every interactive control has a meaningful label and a visible keyboard focus state.
- Testing: A test checks the rendered label and behavior, not an unstable generated class name.
- Version safety: I have recorded the installed styled-components major version and will check official docs before using APIs from another major version.

## Key takeaways

- styled-components uses familiar CSS in a component-oriented React workflow.
- CSS knowledge remains essential; the library does not remove browser layout or cascade rules.
- Check the installed version before using version-specific examples.
- Define reusable styled components outside render functions.
- Practice by predicting, changing, inspecting, and explaining each example.

## References

- [Styled Components documentation](https://styled-components.com/docs)
- [The Basics](https://styled-components.com/docs/basics)
- [Styled Components FAQs and migration notes](https://styled-components.com/docs/faqs)
- [React: Your First Component](https://react.dev/learn/your-first-component)
