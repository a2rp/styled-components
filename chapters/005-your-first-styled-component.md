# Chapter 005: Your First Styled Component

The package is installed. This chapter turns a CSS rule into a React component. Call styled with an HTML element, then write CSS in a tagged template literal. The result behaves like a React component.

## Make a title component

~~~jsx
import styled from "styled-components";

const PageTitle = styled.h1`
  color: #243b53;
  font-size: 2rem;
  line-height: 1.2;
  margin: 0 0 1rem;
`;

export function ReadingPage() {
  return (
    <main>
      <PageTitle>My Reading List</PageTitle>
      <p>Articles saved for later.</p>
    </main>
  );
}
~~~

styled.h1 chooses the HTML element. The CSS between the template delimiters describes its appearance. PageTitle is used like another React component. It renders an h1 with a generated class connected to its styles. The browser still applies ordinary CSS; the library manages the class and associated style rule.

Open developer tools and inspect the h1. You should see an h1 element and a generated class name. That class name is an implementation detail and may differ between development and production builds. Avoid writing application logic that depends on its exact text.

## Style semantic elements

~~~jsx
const PageShell = styled.main`
  max-width: 64rem;
  margin: 0 auto;
  padding: 2rem 1rem;
`;

const IntroText = styled.p`
  color: #52606d;
  line-height: 1.6;
`;
~~~

Use elements based on meaning. A heading should remain a heading, navigation should use navigation landmarks, and an action should use a button. Styling changes appearance; it should not erase semantics.

## Define once, render many times

~~~jsx
const Notice = styled.aside`
  border-left: 4px solid #2563eb;
  padding: 1rem;
  background: #eff6ff;
`;

function Lesson() {
  return (
    <div>
      <Notice>Try the example first.</Notice>
      <Notice>Then change one CSS value.</Notice>
    </div>
  );
}
~~~

Both instances use the same component definition. Define styled components outside the function that renders them. Recreating definitions during render can produce new component identities, unnecessary work, and state-preservation problems. A later performance chapter explains this further.

Use normal CSS declarations with property names, colons, values, and semicolons. Relative units such as rem, layout properties such as grid and gap, pseudo-classes, and media queries work as CSS concepts. A misspelled property or invalid value may be ignored by the browser, so inspect computed styles when a rule appears not to work.

Component names should describe a role. PageTitle, Notice, and EmptyState tell readers what an element means. BlueBox describes only its current appearance, which may change. Create a styled component when the style, behavior, reuse, or semantic role has a clear owner; not every decorative span needs its own abstraction.

## Exercises

### Exercise 1: Read the declaration

Which part of the example chooses the HTML element, and which part supplies CSS?

**Answer:** styled.h1 chooses the h1 element. The tagged template contents supply the CSS declarations.

### Exercise 2: Move a definition

A teammate defined a styled section inside the ReadingPage function. Where should it normally go?

**Answer:** Move the styled declaration to module scope, outside ReadingPage. Render the named component from ReadingPage.

### Exercise 3: Fix the semantics

A page title is visually large, but the developer used a div. What should you consider?

**Answer:** Use h1 if the content is the page's main heading. CSS controls its appearance; semantic structure should reflect document hierarchy.

### Exercise 4: Choose a name

You are styling a reusable message box with success, error, and info states. Is InfoBlueBox a good base name?

**Answer:** A neutral name such as MessageBox or Notice describes the component's role. Express success, error, and info as variants.

## Challenge: Build a page header

Create a reusable header with a heading and description. Keep definitions outside render functions and use semantic HTML.

**One possible solution:**

~~~jsx
import styled from "styled-components";

const Header = styled.header`
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #cbd5e1;
`;

const Heading = styled.h1`
  margin: 0 0 0.5rem;
  color: #1e293b;
  font-size: 2rem;
`;

const Description = styled.p`
  max-width: 60ch;
  margin: 0;
  color: #475569;
  line-height: 1.6;
`;

export function PageHeader() {
  return (
    <Header>
      <Heading>My Reading List</Heading>
      <Description>Useful lessons saved for future study.</Description>
    </Header>
  );
}
~~~

## Key takeaways

- styled.h1 returns a React component that renders an h1 with associated CSS.
- The template contains ordinary CSS declarations.
- Define styled components outside render functions.
- Keep semantic HTML and name components by their role.
- Inspect browser tools when declarations do not behave as expected.

## References

- [Styled Components: Getting Started](https://styled-components.com/docs/basics#getting-started)
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [React: Your First Component](https://react.dev/learn/your-first-component)