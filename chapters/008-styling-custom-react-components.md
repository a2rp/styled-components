# Chapter 008: Styling Custom React Components

styled-components can style an HTML element or an existing React component. When you style a custom component, that component must pass the received className to a DOM element. The generated class is how the library attaches its CSS. If className is dropped, the component renders but the expected styles do not appear.

## A component that forwards className

~~~jsx
function Label({ className, children }) {
  return <span className={className}>{children}</span>;
}

const EmphasizedLabel = styled(Label)`
  display: inline-block;
  border-radius: 999px;
  padding: 0.25rem 0.6rem;
  background: #e0e7ff;
  color: #3730a3;
`;
~~~

The styled wrapper supplies a generated class to Label. Label forwards it to its span. The browser then matches the generated CSS rule. Without className forwarding, that final connection is missing.

## The common broken component

~~~jsx
function BrokenLabel({ children }) {
  return <span>{children}</span>;
}

const StyledBrokenLabel = styled(BrokenLabel)`
  color: crimson;
`;
~~~

The wrapper can pass className, but BrokenLabel ignores it. The span never receives the generated class, so the intended color rule cannot match. Fix the component by accepting className and applying it to the root DOM element:
 
~~~jsx
function FixedLabel({ className, children }) {
  return <span className={className}>{children}</span>;
}
~~~
 
If a component renders multiple root elements, decide deliberately which element owns the style. A class cannot automatically style several unrelated roots. You may create a wrapper element, expose separate components, or use an API that clearly assigns className to the intended root.
 
## Preserve existing props
 
A custom component often has required behavior and attributes. Keep them when adding className:
 
~~~jsx
function ExternalLink({ className, href, children, ...rest }) {
  return (
    <a className={className} href={href} {...rest}>
      {children}
    </a>
  );
}
 
const StyledExternalLink = styled(ExternalLink)`
  color: #1d4ed8;
  text-decoration: underline;
`;
~~~
 
This component forwards href, title, target, rel, event handlers, and other supported props to the anchor. In a production component, define the accepted prop types and be intentional about which props reach the DOM. Do not spread internal styling values onto an element if they are not valid attributes; Chapter 010 covers this in detail.
 
When using target blank, consider the security and usability implications and set appropriate rel behavior. Styling does not replace the responsibility to implement navigation safely.
 
## Styling a third-party component
 
The same rule applies to a component from a UI library: it must forward className to a DOM node or document another supported styling mechanism. Before wrapping a third-party component, check its public API and test the rendered output. Some libraries expose a slot prop, style prop, or theme API instead.
 
A quick debugging checklist:
 
1. Inspect the React component's props and find whether it accepts className.
2. Inspect the rendered DOM and confirm the generated class is present.
3. Confirm that className is attached to the element you meant to style.
4. Check computed styles for a competing rule or invalid declaration.
5. Check the library version and official integration documentation.
 
## Exercises
 
### Exercise 1: Find the missing link
 
A styled wrapper receives className, but its child component returns a div without a class. Why are wrapper styles missing?
 
**Answer:** The custom component did not forward the generated className to a DOM element. Add className to the props and place it on the intended root element.
 
### Exercise 2: Choose the styled root
 
A component returns a header and a main as siblings. Where will the generated class go?
 
**Answer:** It cannot automatically be attached to both siblings. Choose an explicit root wrapper or redesign the API so the styled wrapper targets a component with one clear root.
 
### Exercise 3: Preserve link behavior
 
You wrap a navigation component with styled and it previously supported href and onClick. What should the custom component do?
 
**Answer:** Keep forwarding documented navigation props and handlers to the underlying anchor or element. Styling should not silently discard behavior.
 
### Exercise 4: Diagnose a third-party wrapper
 
The wrapped component renders a portal and no class appears on the visible element. What should you do?
 
**Answer:** Check the component's documented styling API. The visible DOM may be created elsewhere, so a wrapper class might not reach it. Use a supported slot, className callback, or theme mechanism and verify the actual rendered DOM.
 
## Challenge: Create a styled external link
 
Build an ExternalLink component that accepts className, href, and children, forwards additional anchor props, and can be wrapped with styled.
 
**One possible solution:**
 
~~~jsx
function ExternalLink({ className, href, children, ...anchorProps }) {
  return (
    <a
      className={className}
      href={href}
      {...anchorProps}
    >
      {children}
    </a>
  );
}
 
const ReadingSourceLink = styled(ExternalLink)`
  color: #1d4ed8;
  font-weight: 600;
  text-underline-offset: 0.15em;
`;
 
<ReadingSourceLink href="https://example.com" target="_blank" rel="noreferrer">
  Open the source
</ReadingSourceLink>
~~~
 
For a real link, validate the destination and choose link text that makes sense out of context. If the link opens a new tab, communicate that behavior when it matters to users.
 
## Key takeaways
 
- A styled custom component must forward className to a DOM element.
- Select a clear root element when a component has multiple children.
- Preserve intended props and behavior when adding styling.
- Third-party components may provide a different documented styling API.
- Inspect the rendered DOM instead of assuming the wrapper worked.
 
## References
 
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [Styled Components: Passed props](https://styled-components.com/docs/basics#passed-props)
- [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [MDN: class attribute](https://developer.mozilla.org/docs/Web/HTML/Global_attributes/class)