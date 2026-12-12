# Chapter 013: Polymorphic Components with as

The as prop lets a styled component render a different HTML tag or compatible component while keeping its styles. This is called polymorphic rendering: the visual component can change its underlying element. Because the HTML element affects semantics and behavior, choose the target deliberately.

## Reuse button styling on a link

~~~jsx
const Action = styled.button`
  display: inline-flex;
  align-items: center;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: #1d4ed8;
  color: white;
  font: inherit;
  text-decoration: none;
`;

<Action type="button" onClick={saveArticle}>Save</Action>
<Action as="a" href="/saved">View saved articles</Action>
~~~
 
The first Action renders a button, so it can trigger a local action. The second renders an anchor, so it navigates. Both reuse the visual rules, but only the button should receive button-specific attributes such as type. The link needs a meaningful href.
 
Do not use as just to make a control look right. If an element's purpose changes, its semantics and accessible behavior must also match.
 
## Use the target element's attributes
 
When rendering as an anchor, provide link attributes. When rendering as a button, provide button attributes:
 
~~~jsx
<Action as="a" href="/articles">Browse articles</Action>
<Action as="button" type="submit">Submit form</Action>
~~~
 
An anchor with no href is not an equivalent interactive link. A button with an href does not navigate by itself. Keep the prop set consistent with the rendered element.
 
## Keep component APIs understandable
 
Polymorphism is helpful for a small design-system primitive whose visual language is shared across elements. It can become confusing if one component can render as any element and accepts unrelated props. Consider separate LinkButton and ActionButton components when their semantics, keyboard behavior, or allowed attributes differ.
 
For example, a “delete” control is an action even if it is styled like a link. It should remain a button. A navigation link styled like a button remains a link. The styling can be shared without changing purpose.
 
For a custom component target, that component must accept and forward className. If it ignores the class, the styles cannot attach. Review Chapter 008 for the className contract.
 
## Nested styled components
 
When one styled component wraps another, the outer wrapper can pass an alternative target through a supported forwarded-as pattern. This is a specialized case. Prefer a direct as prop where it works, and check the API documentation for the exact behavior of your installed version before building a public polymorphic component API.
 
TypeScript polymorphic prop types can be more complex because valid attributes depend on the selected target element. Do not use broad any types just to suppress errors. Chapter 026 discusses safe typing and alternatives.
 
## Exercises
 
### Exercise 1: Choose a semantic target
 
A control sends a request to save an article. Should it render as a or button?
 
**Answer:** Button, because it performs an action. Use an anchor only if the user is navigating to a destination.
 
### Exercise 2: Repair the link
 
A component uses as="a" but receives type="button" and no href. What should be changed?
 
**Answer:** Remove the button-specific type and provide a meaningful href. If the behavior is an action rather than navigation, keep it as a button instead.
 
### Exercise 3: Should every primitive be polymorphic?
 
A custom date picker is complex and has keyboard interactions. Should it expose an arbitrary as prop by default?
 
**Answer:** Not necessarily. A complex interactive widget has behavior and accessibility requirements tied to its structure. A broad polymorphic API can permit invalid combinations. Expose only target choices that have been designed and tested.
 
### Exercise 4: Custom component target
 
You render a styled component as a custom Link component, but no styles appear. Name two checks.
 
**Answer:** Confirm Link accepts className and forwards it to its rendered DOM element. Confirm the chosen target's documented props include the destination and that the actual rendered element has the generated class.
 
## Challenge: One visual style, two correct semantics
 
Create a shared styled primitive that can render as either a button or a link. Show a valid action example and a valid navigation example. Explain why each element is appropriate.
 
**One possible solution:**
 
~~~jsx
const Control = styled.button`
  display: inline-flex;
  border: 1px solid #1d4ed8;
  border-radius: 0.5rem;
  padding: 0.6rem 0.9rem;
  background: #1d4ed8;
  color: white;
  font: inherit;
  text-decoration: none;
`;
 
function Examples() {
  return (
    <>
      <Control type="button" onClick={saveCurrentArticle}>
        Save article
      </Control>
      <Control as="a" href="/library">
        Open library
      </Control>
    </>
  );
}
~~~
 
The button performs an action; the anchor navigates. If this API becomes difficult to type or callers repeatedly use incorrect attributes, split it into purpose-specific components while sharing a CSS fragment.
 
## Key takeaways
 
- as changes the rendered element while reusing styles.
- The target element determines semantics and valid attributes.
- Links need destinations; buttons perform actions.
- A custom target must forward className.
- Keep polymorphic APIs narrow and typed when they are part of a design system.
 
## References
 
- [Styled Components: The as polymorphic prop](https://styled-components.com/docs/api#as-polymorphic-prop)
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [MDN: button element](https://developer.mozilla.org/docs/Web/HTML/Element/button)
- [MDN: anchor element](https://developer.mozilla.org/docs/Web/HTML/Element/a)