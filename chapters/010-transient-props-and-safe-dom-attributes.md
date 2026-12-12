# Chapter 010: Transient Props and Safe DOM Attributes

A React component can receive props for several reasons: content, behavior, accessibility, or styling. A styling-only prop should not accidentally appear as an unknown attribute on a native HTML element. In styled-components, prefix an internal styling prop with a dollar sign to make it a transient prop.

## A styling prop should stay out of HTML

~~~jsx
const Pill = styled.span`
  background: ${(props) =>
    props.$tone === "warning" ? "#fef3c7" : "#dcfce7"};
  color: ${(props) =>
    props.$tone === "warning" ? "#92400e" : "#166534"};
  border-radius: 999px;
  padding: 0.25rem 0.6rem;
`;

<Pill $tone="warning">Needs review</Pill>
~~~
 
$tone is used to select styles. The DOM element should not receive tone as a made-up HTML attribute. The dollar prefix marks it as styling-only so styled-components filters it when forwarding props to the underlying element.
 
Use this pattern for props such as $size, $variant, $active, and $density when they exist only to choose styles. A component can still receive normal attributes such as id, title, disabled, name, and type.
 
## Keep actual DOM attributes intact
 
Some props are intended to reach the browser because they have standard meaning. Accessibility attributes and data attributes are examples:
 
~~~jsx
<Pill
  $tone="warning"
  role="status"
  aria-live="polite"
  data-testid="review-status"
>
  Needs review
</Pill>
~~~
 
role and aria-live communicate behavior to assistive technology. data-testid is a testing hook if the project uses one; do not add test-only attributes by default when a semantic query is available. The $tone prop remains an internal styling input.
 
## React component forwarding
 
When you style a custom React component, props may first reach that component before it renders a DOM node. The custom component should explicitly separate styling props from props it intends to forward. For example:
 
~~~jsx
function StatusLabel({ className, $tone, children, ...spanProps }) {
  return (
    <span className={className} {...spanProps}>
      {children}
    </span>
  );
}
~~~
 
The $tone argument is consumed by the component and not spread onto the span. className is preserved so styled-components can attach its generated class. In a real codebase, type the props and decide which attributes are supported instead of forwarding arbitrary input blindly.
 
## Do not confuse state attributes with style props
 
If an element's state has meaning in the DOM, use the real attribute or a data attribute deliberately. For example, a button should use disabled when it is disabled; a selected tab may need aria-selected. Styling can respond to attributes, but the attribute must represent actual state.
 
~~~jsx
const TabButton = styled.button`
  color: #334155;
  &[aria-selected="true"] {
    color: #1d4ed8;
    border-bottom: 2px solid currentColor;
  }
`;
 
<TabButton role="tab" aria-selected={selected} type="button">
  Saved
</TabButton>
~~~
 
A transient prop is best for internal implementation details. A real aria or data attribute is appropriate when the rendered DOM should expose state for assistive technology, browser behavior, testing, or integration.
 
## Debug a prop warning
 
If React reports an invalid DOM property:
 
1. Find which component passes the prop.
2. Decide whether it is meant to be styling-only, a real HTML attribute, or a custom component prop.
3. Use a transient prop for styling-only values.
4. For custom components, consume internal props before spreading to a DOM node.
5. Inspect the rendered DOM and rerun the page or test.
 
Avoid globally suppressing warnings. A warning can reveal a real accessibility or markup bug.
 
## Exercises
 
### Exercise 1: Pick the prop style
 
A badge accepts variant to select a background and does not need to expose it in HTML. What naming convention should you use?
 
**Answer:** Use a transient prop such as $variant so it can drive styling without being forwarded to the native element.
 
### Exercise 2: Preserve accessibility
 
A status message needs to announce updates to assistive technology. Should aria-live be transient?
 
**Answer:** No. aria-live is a real accessibility attribute and should reach the DOM. Keep styling-only values transient.
 
### Exercise 3: Fix a custom component
 
A wrapper receives className and $tone, but spreads both into a div. What is the problem?
 
**Answer:** className must reach the DOM for styles to attach, but $tone is internal and should be consumed rather than spread. Destructure the two props and forward only valid remaining attributes.
 
### Exercise 4: Choose data or transient
 
A visual state must be exposed for a test integration and also drives CSS. Could data-state be appropriate?
 
**Answer:** Yes, if exposing that state on the DOM is intentional and stable. If it is only an internal styling implementation detail, use a transient prop instead.
 
## Challenge: Create a safe Notice component
 
Build a Notice that supports info and warning tones, uses transient styling props, and exposes a real status role. Include a safe fallback.
 
**One possible solution:**
 
~~~jsx
const noticeColors = {
  info: { background: "#eff6ff", text: "#1e40af" },
  warning: { background: "#fffbeb", text: "#92400e" },
};
 
const Notice = styled.div`
  background: ${(props) =>
    (noticeColors[props.$tone] ?? noticeColors.info).background};
  color: ${(props) =>
    (noticeColors[props.$tone] ?? noticeColors.info).text};
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
`;
 
<Notice $tone="warning" role="status">
  This article has not been reviewed.
</Notice>
~~~
 
For a TypeScript application, restrict $tone to info or warning. Check that each color pair has sufficient contrast for the text size.
 
## Key takeaways
 
- Use dollar-prefixed transient props for styling-only values.
- Preserve standard HTML attributes and accessibility attributes.
- Custom components should consume internal props and forward className.
- Use real state attributes when they have DOM or accessibility meaning.
- Investigate React warnings instead of hiding them.
 
## References
 
- [Styled Components: Transient props](https://styled-components.com/docs/api#transient-props)
- [Styled Components: Passed props](https://styled-components.com/docs/basics#passed-props)
- [React: Common DOM props](https://react.dev/reference/react-dom/components/common)
- [WAI: ARIA live regions](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA19)