# Chapter 016: Reusable Primitives and Component API Design

A reusable styled component is a small part of a design system. A good component API gives callers useful choices while keeping the implementation consistent. It should be obvious which props affect content, behavior, accessibility, and visual variants.

## Start with a real repeated need

If several pages use the same spacing between children, a Stack primitive may help:
 
~~~jsx
const Stack = styled.div`
  display: flex;
  flex-direction: column;
  gap: 1rem;
`;
~~~
 
If one page needs custom one-off spacing, a new abstraction may not be useful. Build a component when repetition or shared behavior exists; avoid abstracting solely because a style can be wrapped.
 
## A button API with meaningful choices
 
~~~jsx
const Button = styled.button`
  border: 1px solid transparent;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  font: inherit;
  font-weight: 600;
  cursor: pointer;

  &:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 2px;
  }

  &:disabled {
    cursor: not-allowed;
    opacity: 0.55;
  }
`;
~~~
 
This base has shared interaction rules. A public component might expose a finite variant and size rather than separate props for background, foreground, border, padding, and font size. Too many low-level style props make every caller responsible for design decisions.
 
A clear API could look like:
 
~~~jsx
<Button $variant="primary" $size="compact" type="button">
  Save
</Button>
~~~
 
The variant and size are styling inputs. type and disabled are meaningful native button attributes. The component should document supported choices and defaults.
 
## Separate design tokens from component roles
 
A token represents a shared design value, such as color, spacing, or radius. A component role describes how the interface uses that value. Components should use tokens so an update can be coordinated:
 
~~~js
const colors = {
  action: "#1d4ed8",
  text: "#0f172a",
  border: "#cbd5e1",
};
~~~
 
A Button can use the action color; a Card can use the border token. Avoid token names tied only to current appearance when the value has a semantic role. Chapters 019–022 develop token and theme patterns.
 
## Keep component boundaries purposeful
 
A reusable component should answer these questions:
 
- What is its semantic role?
- Which props are public and supported?
- What is the default state?
- Which attributes must reach the DOM?
- What accessibility behavior does it guarantee?
- Which parts can callers customize, and which rules remain consistent?
 
If the component forwards arbitrary props without review, it may emit invalid attributes or expose an unclear contract. If it hides all native attributes, it may be hard to use with forms and accessibility tools. Strike a deliberate balance and test the result.
 
## Composition over complicated props
 
Sometimes children composition makes a clearer API than many boolean props:
 
~~~jsx
<Card>
  <CardHeader>
    <h2>Saved lessons</h2>
    <p>Five articles</p>
  </CardHeader>
  <CardBody>
    <ArticleList />
  </CardBody>
</Card>
~~~
 
This is more flexible than a Card with title, subtitle, list, footer, icon, and many layout flags. However, expose subcomponents only when consumers benefit from arranging them. The goal is clarity, not the largest possible component API.
 
## Exercises
 
### Exercise 1: Find too many style props
 
A Button exposes background, border, text color, radius, padding, and shadow as six independent props. What is the risk?
 
**Answer:** Callers can create inconsistent combinations and the design system becomes difficult to change. Prefer shared defaults and a small set of meaningful variants and sizes.
 
### Exercise 2: Distinguish prop roles
 
Classify disabled, $variant, and aria-label as behavior/native, styling, or accessibility.
 
**Answer:** disabled is a native behavior attribute; $variant is a styling-only input; aria-label supplies an accessible name.
 
### Exercise 3: Decide whether to abstract
 
A one-off page contains a single decorative divider that is never reused and has no behavior. Must it be a styled component?
 
**Answer:** No. A local CSS rule or nearby component style may be clearer. Abstraction should solve a real reuse or ownership problem.
 
### Exercise 4: Composition choice
 
A Card layout has a title, optional actions, and arbitrary body content. Why might child composition be clearer than five boolean flags?
 
**Answer:** Callers can place meaningful content in slots without the Card component needing to understand every content combination. The API stays closer to the structure users see.
 
## Challenge: Design a small component contract
 
Write a short API contract for a reusable button with primary, secondary, and danger variants, plus compact and regular sizes. State defaults and which props are native.
 
**Sample solution:**
 
- The component renders a native button by default and forwards standard button attributes.
- The default variant is secondary; allowed variants are primary, secondary, and danger.
- The default size is regular; allowed sizes are compact and regular.
- Variant and size are transient styling props and never become arbitrary DOM attributes.
- The component supplies a visible focus indicator and respects disabled.
- Callers provide the accessible label and the action handler.
 
This contract makes the component predictable and testable without granting every caller control over every CSS declaration.
 
## Key takeaways
 
- Build reusable primitives around a real repeated need.
- Expose a small set of meaningful choices instead of low-level style knobs.
- Distinguish styling props from native and accessibility attributes.
- Use composition when content structure varies substantially.
- Document defaults and test the behavior the component promises.
 
## References
 
- [Styled Components: The Basics](https://styled-components.com/docs/basics)
- [Styled Components: Extending styles](https://styled-components.com/docs/basics#extending-styles)
- [React: Passing Props](https://react.dev/learn/passing-props-to-a-component)
- [WAI: Buttons](https://www.w3.org/WAI/ARIA/apg/patterns/button/)