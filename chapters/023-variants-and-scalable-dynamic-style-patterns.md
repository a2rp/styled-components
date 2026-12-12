# Chapter 023: Variants and Scalable Dynamic Style Patterns

A component variant is a named visual state with a known meaning: primary, secondary, danger, compact, or selected. A good variant API is finite, documented, and easy to test. This chapter compares common patterns and helps you avoid combinations that create an unmanageable component.

## Use an explicit variant map

~~~jsx
const variants = {
  primary: { background: "#1d4ed8", color: "white" },
  secondary: { background: "#e2e8f0", color: "#0f172a" },
  danger: { background: "#b91c1c", color: "white" },
};

const Button = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: ${(props) =>
    (variants[props.$variant] ?? variants.secondary).background};
  color: ${(props) =>
    (variants[props.$variant] ?? variants.secondary).color};
`;
~~~
 
The map makes allowed choices visible in one place. The default is explicit. In TypeScript, type the variant as a union of the map's keys so misspellings are caught. In JavaScript, use runtime validation or a fallback.
 
## Keep the number of choices small
 
Suppose a component has four color variants, three sizes, two shapes, and three emphasis states. That can create dozens of combinations. Before adding another prop, decide whether it represents a real design need and whether all combinations are supported.
 
Avoid APIs like:
 
~~~jsx
<Button color="blue" padding="large" border="round" shadow="deep" />
~~~
 
A caller can create combinations that were never reviewed. Prefer meaningful variants, or split distinct roles into separate components. Compose modifiers only when the design system intentionally supports those combinations.
 
## Discrete variants and static selectors
 
For a small set of choices, function interpolations are straightforward. In React Server Component environments, the current styled-components documentation recommends static styles with data attributes for discrete variants rather than producing a distinct interpolated CSS result for each state. This approach keeps the CSS rule static:
 
~~~jsx
const Action = styled.button`
  background: #e2e8f0;
  color: #0f172a;

  &[data-variant="primary"] {
    background: #1d4ed8;
    color: white;
  }

  &[data-variant="danger"] {
    background: #b91c1c;
    color: white;
  }
`;
 
<Action data-variant="primary" type="button">Save</Action>
<Action data-variant="danger" type="button">Delete</Action>
~~~
 
A data attribute appears in HTML. Use it intentionally and keep it aligned with actual state. In a client-only app, a transient prop and function interpolation may be a better API. The best choice depends on where the component renders and how its state should be exposed.
 
## Keep truly per-instance values separate
 
A discrete variant and a unique value are different. If each row receives a unique color from data, generating a new CSS class for every row can expand the stylesheet. Consider a CSS custom property or inline style for the unique value while keeping structural styling static. Chapter 034 discusses performance and rule cardinality.
 
Do not treat arbitrary user input as a safe design token. Validate values and keep style values under application control.
 
## Exercises
 
### Exercise 1: Set the default
 
A button has primary, secondary, and danger variants. What should happen when variant is omitted?
 
**Answer:** The component should use a documented safe default, commonly secondary. It should not produce undefined CSS.
 
### Exercise 2: Reduce combinations
 
A card has 5 boolean props controlling shadow, border, background, padding, and density. What could improve the API?
 
**Answer:** Identify which combinations are actual supported designs, then expose a smaller set of named variants or separate components. This reduces invalid combinations and makes the contract easier to test.
 
### Exercise 3: Choose a data attribute
 
Why might a static data-variant selector be useful in a server component?
 
**Answer:** It keeps the CSS rules static for a finite state set and follows current styled-components recommendations for discrete variants in React Server Component environments.
 
### Exercise 4: Dynamic unique values
 
A chart has 500 data points with individually calculated colors. Should each point necessarily create its own interpolated rule?
 
**Answer:** No. Use a static rule plus a per-instance CSS custom property or inline style where appropriate, and profile the actual rendering and stylesheet output.
 
## Challenge: Define an intentional badge API
 
Create a Badge that supports neutral, success, and warning states. Provide a default and a strategy for client rendering versus server components.
 
**One possible solution:**
 
For a client-rendered component, use a finite map and a transient prop:
 
~~~jsx
const badgeStyles = {
  neutral: { background: "#e2e8f0", color: "#334155" },
  success: { background: "#dcfce7", color: "#166534" },
  warning: { background: "#fef3c7", color: "#92400e" },
};

const Badge = styled.span`
  background: ${(props) =>
    (badgeStyles[props.$tone] ?? badgeStyles.neutral).background};
  color: ${(props) =>
    (badgeStyles[props.$tone] ?? badgeStyles.neutral).color};
  border-radius: 999px;
  padding: 0.2rem 0.55rem;
`;
~~~
 
For a server component, consider static CSS rules selected by data-tone and render a validated value from the same finite set. In either case, provide a type or validation and check contrast.
 
## Key takeaways
 
- Variants should be finite, named, and documented.
- Define defaults and validate unsupported values.
- Avoid exposing many independent low-level style props.
- Current RSC guidance favors static styles and data attributes for discrete variants.
- Use CSS variables or inline styles for legitimate per-instance values when profiling supports that choice.
 
## References
 
- [Styled Components: Adapting based on props](https://styled-components.com/docs/basics#adapting-based-on-props)
- [Styled Components: React Server Components](https://styled-components.com/docs/advanced#react-server-components)
- [Styled Components: Performance](https://styled-components.com/docs/advanced#performance)
- [MDN: data-* attributes](https://developer.mozilla.org/docs/Web/HTML/Global_attributes/data-*)