# Chapter 011: Attrs, Defaults, and Component Configuration

The attrs helper attaches HTML attributes or props to a styled component. It is useful when a component should always have a particular input type, autocomplete mode, or accessible default. It can also calculate an attribute from the component's props. Keep the distinction clear: attrs configures rendered props; the CSS template controls styles.

## Add stable defaults

~~~jsx
const SearchField = styled.input.attrs({
  type: "search",
  autoComplete: "off",
})`
  width: 100%;
  border: 1px solid #94a3b8;
  border-radius: 0.5rem;
  padding: 0.65rem 0.75rem;
  font: inherit;
`;

<SearchField name="q" aria-label="Search articles" />
~~~
 
The component consistently renders a search input and supplies an autocomplete value. It remains an input, so it supports regular input attributes such as name, value, required, disabled, and aria-label. A visual style does not provide an accessible label, so provide one with a visible label or a suitable accessible name.
 
Use defaults that fit every use of the component. If one caller needs a different input type or behavior, decide whether the component should accept that variation or whether it should be a separate component with a clearer name.
 
## Compute attributes from props
 
attrs can receive a function when an attribute depends on props:
 
~~~jsx
const TextField = styled.input.attrs((props) => ({
  type: props.$search ? "search" : "text",
  autoComplete: props.$search ? "off" : "on",
}))`
  border: 1px solid #64748b;
  border-radius: 0.4rem;
  padding: 0.65rem;
`;
~~~
 
The function runs with props and returns attributes for the underlying element. The styling prop is transient and used to decide the type. The resulting native input receives type and autoComplete. Do not pass arbitrary user text into attribute names or CSS. Validate values at the component boundary.
 
Prefer separate, purpose-named components if the behaviors differ substantially. SearchField and TextField can be clearer than one generic component with many boolean switches.
 
## Defaults do not replace semantics
 
An attrs default can add a type or a data attribute, but it does not automatically make the component accessible. A button still needs an accessible name. A form input still needs a label. A toggle needs an appropriate state description. An anchor still needs a meaningful destination.
 
~~~jsx
const IconButton = styled.button.attrs({
  type: "button",
})`
  min-width: 2.75rem;
  min-height: 2.75rem;
  border-radius: 0.5rem;
`;
 
<IconButton aria-label="Close dialog">×</IconButton>
~~~
 
This example gives the button an explicit non-submit type and an accessible label. In a real application, use a consistent icon implementation and verify the focus state and hit target.
 
## Configuration and prop flow
 
styled-components offers configuration APIs for changing how a styled wrapper handles props. Use the simplest API that solves the problem. Transient props are usually clearer for styling-only values. A custom component can destructure internal props and forward only the props it supports. A filtering configuration is useful when building a wrapper around a component with a known prop contract, but should not be used as a broad way to hide arbitrary props.
 
If an attribute appears unexpectedly:
 
1. Inspect the actual rendered element.
2. Check whether the value came from attrs, a caller, or a wrapper component.
3. Decide if it is a valid native attribute, an aria/data attribute, or an internal prop.
4. Make the source explicit and add a test for important behavior.
 
## Exercises
 
### Exercise 1: Pick a default
 
A search field should always render as a search input. Which helper can attach type search to the styled input?
 
**Answer:** Use attrs with a type value of search. Keep the field label and other context in the rendered form.
 
### Exercise 2: Identify an accessibility gap
 
An IconButton has type button but no text. What else must it receive?
 
**Answer:** It needs an accessible name, such as aria-label or visually hidden text. A type attribute only defines form behavior.
 
### Exercise 3: Choose between one component and two
 
A field can be either a search box or a password input, with different autocomplete, reveal, and validation behavior. Should one component necessarily handle both?
 
**Answer:** No. Separate purpose-specific components may make the API and security expectations clearer. Share a lower-level style primitive if the visual rules are genuinely common.
 
### Exercise 4: Trace an unexpected attribute
 
A property exists in the rendered HTML but should only affect padding. What should you check?
 
**Answer:** Check whether a caller passed it through a wrapper, whether attrs added it, and whether the prop is transient. Consume styling-only props and verify the resulting DOM.
 
## Challenge: Build a labeled search field
 
Create a styled search input with a default input type and autocomplete setting. Render it with a connected visible label and a name attribute.
 
**One possible solution:**
 
~~~jsx
const SearchInput = styled.input.attrs({
  type: "search",
  autoComplete: "off",
})`
  display: block;
  width: 100%;
  margin-top: 0.35rem;
  border: 1px solid #64748b;
  border-radius: 0.4rem;
  padding: 0.7rem;
  font: inherit;
`;
 
function SearchForm() {
  return (
    <form action="/search">
      <label htmlFor="article-query">Search saved articles</label>
      <SearchInput id="article-query" name="q" />
      <button type="submit">Search</button>
    </form>
  );
}
~~~
 
The attrs call provides defaults. The form still supplies its own label, id, and name. Verify the generated input has type search and that keyboard users can reach every control.
 
## Key takeaways
 
- attrs adds stable or prop-derived attributes to a styled component.
- Keep styling decisions separate from native element semantics.
- Defaults do not replace labels, accessible names, or state behavior.
- Use transient props or explicit prop handling for internal values.
- Inspect rendered HTML when attributes behave unexpectedly.
 
## References
 
- [Styled Components: attrs API](https://styled-components.com/docs/api#attrs)
- [Styled Components: Passed props](https://styled-components.com/docs/basics#passed-props)
- [MDN: input element](https://developer.mozilla.org/docs/Web/HTML/Element/input)
- [WAI: Form labels](https://www.w3.org/WAI/tutorials/forms/labels/)