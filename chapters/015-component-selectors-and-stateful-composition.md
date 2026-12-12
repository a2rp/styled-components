# Chapter 015: Component Selectors and Stateful Composition

A component selector lets one styled component target another styled component by referring to the component itself rather than inventing a global class name. This is useful when a parent component's state changes the appearance of a child, such as an icon inside a hovered link.

This is a web styling feature. Do not assume component selectors apply to React Native. Always check the documentation for the target platform and installed version.

## Build a link with an icon

~~~jsx
const Icon = styled.svg`
  width: 1rem;
  height: 1rem;
  color: #64748b;
  transition: color 150ms ease;
`;

const ResourceLink = styled.a`
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: #1d4ed8;
  text-decoration: none;

  &:hover $`{Icon} {
    color: #0f172a;
  }

  &:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 3px;
  }
`;
~~~
 
When the link is hovered, its Icon child changes color. The selector is tied to the Icon component identity. A developer can rename or refactor a local class without changing a manually maintained selector string.
 
Render the two components in the expected relationship:
 
~~~jsx
<ResourceLink href="/articles">
  <Icon viewBox="0 0 16 16" aria-hidden="true">
    <path d="M3 8h10M8 3l5 5-5 5" fill="none" stroke="currentColor" />
  </Icon>
  Browse articles
</ResourceLink>
~~~
 
Because the icon is decorative next to visible link text, aria-hidden is appropriate. If the icon communicates information that is not present in text, provide an accessible name or description instead.
 
## Parent state can style a child
 
Component selectors can express a relationship between components:
 
~~~jsx
const CardLink = styled.a`
  display: block;
  color: #0f172a;
  text-decoration: none;

  &:hover $`{Icon} {
    transform: translateX(0.2rem);
  }
`;
~~~
 
The child selector is meaningful only if the component hierarchy contains Icon inside CardLink. If the icon is rendered elsewhere, the rule has no matching target.
 
Keep these relationships local and clear. A parent reaching through several nested components to style an implementation detail can make those components tightly coupled. Prefer a documented child slot or explicit state prop if the relationship is part of a reusable component API.
 
## How it works and how to debug it
 
Styled components receive generated class selectors that can be referenced through the component interpolation. You do not need to copy the generated class string manually. The build transform may improve stable identifiers and debugging output, but generated selectors remain implementation details.
 
If a component selector does not work:
 
1. Verify both components are styled-components components and are rendered in the expected DOM relationship.
2. Inspect the generated DOM and computed styles.
3. Check selector syntax and whether another rule overrides it.
4. Confirm a custom child component forwards className.
5. Verify the target is web, and review the documentation for your installed major version.
 
Do not use generated class strings as hardcoded selectors. They may change between builds and versions.
 
## Exercises
 
### Exercise 1: What is selected?
 
In &:hover followed by the interpolated Icon selector, which element is hovered and which element receives the rule?
 
**Answer:** The parent link is hovered. The rule applies to the Icon component rendered within that link.
 
### Exercise 2: Missing child
+
The link selector is correct, but no icon appears in the rendered tree. Why is the icon rule invisible?
 
**Answer:** There is no Icon child for the selector to match. Add the icon in the component tree or remove the unused rule.
 
### Exercise 3: Custom component
+
A styled child wraps a custom React component. What must the custom component do?
 
**Answer:** It must forward className to the DOM element that should receive the generated component selector.
 
### Exercise 4: Scope
+
Should a component selector target every div on the page?
 
**Answer:** No. Use component selectors to express a relationship between specific styled components. For broad page styling, choose a deliberate global rule or shared primitive.
 
## Challenge: Make a card title react to card hover
 
Create a Card and CardTitle. When a card link is hovered or keyboard-focused, underline the title. Keep the title as a heading and the card as a real link to its destination.
 
**One possible solution:**
 
~~~jsx
const CardTitle = styled.h2`
  margin: 0;
  color: #0f172a;
`;

const ArticleCardLink = styled.a`
  display: block;
  padding: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  text-decoration: none;

  &:hover $`{CardTitle},
  &:focus-visible $`{CardTitle} {
    text-decoration: underline;
    text-underline-offset: 0.15em;
  }

  &:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
  }
`;

<ArticleCardLink href="/articles/css">
  <CardTitle>CSS foundations</CardTitle>
  <p>Learn layout, selectors, and the cascade.</p>
</ArticleCardLink>
~~~
 
The card is a link because it navigates to an article. The heading remains semantic, and keyboard focus receives a visible outline as well as the title treatment.
 
## Key takeaways
 
- Component selectors target another styled component without hardcoded generated class names.
- Use them for clear parent-child styling relationships.
- Keep relationships shallow and documented to avoid tight coupling.
- Custom components still need to forward className.
- Verify web/platform support and inspect generated styles when debugging.
 
## References
 
- [Styled Components: Referring to other components](https://styled-components.com/docs/advanced#referring-to-other-components)
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [WAI: Link purpose](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)