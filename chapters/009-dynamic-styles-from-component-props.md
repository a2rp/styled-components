# Chapter 009: Dynamic Styles from Component Props

A styled component can use its props to choose styles. This is useful for meaningful visual states: a primary button, a selected tab, or an error message. Props are inputs to the component. Choose a small, documented set of values rather than allowing every caller to construct arbitrary CSS.

## A boolean prop for one clear state

~~~jsx
const SaveButton = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: ${(props) => (props.$primary ? "#1d4ed8" : "#e2e8f0")};
  color: ${(props) => (props.$primary ? "white" : "#0f172a")};
`;

<SaveButton $primary>Save</SaveButton>
<SaveButton>Cancel</SaveButton>
~~~

The function interpolation receives the component props and returns a CSS value. The first button is primary; the second receives the default appearance. Because primary is only for styling, the example uses a transient prop with a dollar prefix. Chapter 010 explains the forwarding behavior.
 
## Use a finite variant map
 
When there are several states, a map is often easier to read than nested ternaries:
 
~~~jsx
const buttonVariants = {
  primary: { background: "#1d4ed8", color: "#ffffff" },
  secondary: { background: "#e2e8f0", color: "#0f172a" },
  danger: { background: "#b91c1c", color: "#ffffff" },
};
 
const ActionButton = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: ${(props) =>
    (buttonVariants[props.$variant] ?? buttonVariants.secondary).background};
  color: ${(props) =>
    (buttonVariants[props.$variant] ?? buttonVariants.secondary).color};
`;
 
<ActionButton $variant="primary">Save</ActionButton>
<ActionButton $variant="danger">Delete</ActionButton>
<ActionButton>More options</ActionButton>
~~~
 
The fallback is important in plain JavaScript because a caller may pass an unexpected value. In TypeScript, restrict the prop to the keys of the variant map or to a union of the allowed strings. A good component API should make invalid choices difficult.
 
## Separate content props from style props
 
A prop may be used to render content, change behavior, or choose styles. These roles are related but not interchangeable. In this example, title is user-visible content, while $variant is an internal styling choice:
 
~~~jsx
function ConfirmButton({ title, onConfirm }) {
  return (
    <ActionButton $variant="danger" type="button" onClick={onConfirm}>
      {title}
    </ActionButton>
  );
}
~~~
 
Do not duplicate the same decision in several layers. If the parent already knows an action is destructive, pass one documented variant instead of passing unrelated color, background, and border props.
 
## Avoid too many unique style values
 
Props can technically describe measurements and colors, but unbounded values can create a large variety of generated rules. Before adding a prop such as color or pixelWidth, ask whether a named design token or CSS custom property is clearer. Use dynamic values only when the use case is real, controlled, and tested.
 
A finite spacing scale is easier to review:
 
~~~js
const spacing = {
  compact: "0.5rem",
  normal: "1rem",
  spacious: "1.5rem",
};
~~~
 
A component can map a size prop to one of these choices. Do not accept arbitrary CSS strings from a text field. Security concerns are covered in Chapter 042; performance and rule cardinality are covered in Chapter 034.
 
## Test every supported state
 
A visual component with three variants has three meaningful style paths. Check each one in the browser and add tests for important output or behavior. Test what users need to rely on, such as the accessible label, disabled behavior, or selected state, instead of asserting the exact generated class name.
 
## Exercises
 
### Exercise 1: Explain the function
 
What does the function inside a styled template receive?
 
**Answer:** It receives the styled component's props and returns a value or style fragment used to build the CSS for that render.
 
### Exercise 2: Add a safe default
 
A badge accepts success, warning, or error, but no prop is passed. What should happen?
 
**Answer:** Choose a documented default, such as neutral or info. Do not let a missing value create undefined CSS or crash the render.
 
### Exercise 3: Reduce prop count
 
A button accepts textColor, backgroundColor, borderColor, and radius from every caller. What design might be simpler?
 
**Answer:** Define a smaller set of named variants and shared design tokens. The component owns the consistent combination of colors and borders.
 
### Exercise 4: Avoid selector testing
 
Why is asserting that a button has generated class sc-a1b2c3 a brittle test?
 
**Answer:** Generated class strings are implementation details and can change with builds or versions. Test rendered semantics, behavior, or stable styles using the project's supported testing tools.
 
## Challenge: Add size variants
 
Create a Button with compact, regular, and large sizes. Use a finite map, a default size, and transient props.
 
**One possible solution:**
 
~~~jsx
const buttonSizes = {
  compact: { padding: "0.35rem 0.65rem", fontSize: "0.875rem" },
  regular: { padding: "0.6rem 1rem", fontSize: "1rem" },
  large: { padding: "0.8rem 1.25rem", fontSize: "1.125rem" },
};
 
const Button = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: ${(props) =>
    (buttonSizes[props.$size] ?? buttonSizes.regular).padding};
  font-size: ${(props) =>
    (buttonSizes[props.$size] ?? buttonSizes.regular).fontSize};
`;
 
<Button $size="compact" type="button">Back</Button>
<Button type="button">Save</Button>
<Button $size="large" type="button">Continue</Button>
~~~
 
With TypeScript, type $size to the keys compact, regular, and large. In all variants, also review text contrast, focus indication, and disabled behavior.
 
## Key takeaways
 
- Props can select dynamic CSS values through function interpolations.
- Prefer finite variants and design tokens over arbitrary values.
- Provide a safe default and type the allowed values.
- Keep user-facing content, behavior props, and styling props conceptually separate.
- Verify every meaningful variant without depending on generated class names.
 
## References
 
- [Styled Components: Adapting based on props](https://styled-components.com/docs/basics#adapting-based-on-props)
- [Styled Components: Passed props](https://styled-components.com/docs/basics#passed-props)
- [Styled Components: Performance](https://styled-components.com/docs/advanced#performance)