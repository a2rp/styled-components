# Chapter 034: Performance, Caching, and Dynamic Rule Cardinality

Performance work should be guided by measurements. styled-components can cache and reuse generated styles, especially when a component's styles are static or a small number of variants are used. Problems appear when definitions are recreated during render or when every item produces a unique CSS rule.

## Keep definitions at module scope
 
~~~jsx
const ResultCard = styled.article`
  border: 1px solid #cbd5e1;
  padding: 1rem;
`;

function Results({ items }) {
  return items.map((item) => (
    <ResultCard key={item.id}>{item.title}</ResultCard>
  ));
}
~~~
 
The component definition is shared by all rows. If it were declared inside Results, each render could create a new component type and add avoidable work. This can affect reconciliation and state preservation, not only CSS generation.
 
## Static versus dynamic styles
 
A component with no function interpolation is static. Dynamic interpolations can be cached for repeated results, but a very large number of unique results can produce many distinct classes and style rules.
 
A finite variant is usually fine:
 
~~~jsx
const Badge = styled.span`
  background: ${(props) =>
    props.$tone === "warning" ? "#fef3c7" : "#dcfce7"};
`;
~~~
 
If a table has thousands of rows and each row passes a unique hue or exact pixel value, the stylesheet can grow with the data. The HTML output can also grow in server-rendered scenarios.
 
## Keep structure static and values per instance
 
For a truly unique value, use a CSS custom property or inline style for the value while keeping the component's structural CSS static:
 
~~~jsx
const ColorSwatch = styled.div`
  width: 2rem;
  height: 2rem;
  background: var(--swatch-color);
`;

<ColorSwatch style={{ "--swatch-color": validatedColor }} />
~~~
 
The code uses a CSS custom property value per rendered element. In TypeScript, the React style type may require a small helper type or a supported custom-property declaration. Validate the input and keep it under application control.
 
For discrete states in React Server Components, current docs recommend static styles and data attributes instead of generating a separate interpolated result for each state. Check the installed version and RSC guidance.
 
## Measure the actual application
 
Use React profiling tools and browser performance tools to find expensive renders or style recalculation. Compare realistic data sizes and interactions. Do not optimize a tiny component based only on theoretical concerns. Also inspect generated CSS size and server-rendered output where relevant.
 
Other useful practices:
 
- Keep theme object references stable when values do not change.
- Avoid passing freshly created objects when the component depends on identity.
- Use CSS for layout and animation instead of repeatedly calculating geometry in JavaScript.
- Keep selectors simple and avoid needlessly broad DOM work.
- Test with production builds because development tooling changes performance.
 
## Exercises
 
### Exercise 1: Find the render-time definition
 
Why is a styled component declared inside a function that maps 500 items a concern?
 
**Answer:** It can recreate a component type during rendering for every call and on every parent render. Define the styled component once at module scope and reuse it.
 
### Exercise 2: Finite or unbounded
 
A Badge accepts three tone values. Is that the same risk as a chart assigning a unique interpolated color to each of 5,000 rows?
 
**Answer:** No. Three finite results can be reused and are easy to test. Thousands of unique results can create many style rules and larger output.
 
### Exercise 3: Pick a per-instance mechanism
 
A user-selected, validated color must be shown in a small swatch. What could hold the unique value while CSS stays static?
 
**Answer:** A CSS custom property or inline style can carry the per-instance value, while the styled rule remains static.
 
### Exercise 4: Profile before changing
 
Name one tool or environment that can help measure a performance issue.
 
**Answer:** React Profiler can show component render work; browser performance tools can show style recalculation and layout. Use realistic production-like data.
 
## Challenge: Refactor a large list
 
A list renders 2,000 rows and each row creates a styled component inside the map. Each row also gets a unique color. Propose a structural refactor and explain how you would measure it.
 
**Sample solution:**
 
Move Row to module scope and render one shared styled component. Keep common layout styles static. Pass the validated unique color through a CSS custom property or inline style instead of creating a unique interpolated stylesheet rule for each row. Compare React render time, style recalculation, and generated stylesheet size before and after using the same data and production build.
 
## Key takeaways
 
- Define styled components once outside render functions.
- Finite variants are easier to cache, test, and reason about.
- High-cardinality dynamic values can expand CSS and server output.
- Use CSS variables or inline styles for legitimate per-instance values.
- Measure with realistic data before optimizing.
 
## References
 
- [Styled Components: Performance](https://styled-components.com/docs/advanced#performance)
- [Styled Components: React Server Components](https://styled-components.com/docs/advanced#react-server-components)
- [React: Profiler](https://react.dev/reference/react/Profiler)
- [Chrome DevTools: Performance](https://developer.chrome.com/docs/devtools/performance/)