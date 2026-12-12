# Chapter 028: Style Objects and the css Helper

Most styled-components examples use tagged template literals, but the library also supports JavaScript style objects. Object styles can help when a project already stores styles as objects or when a team prefers JavaScript syntax. The CSS helper is useful for reusable fragments that contain styled interpolations.

## Define a static style object

~~~jsx
const Card = styled.article({
  padding: "1rem",
  border: "1px solid #cbd5e1",
  borderRadius: "0.75rem",
  background: "white",
  color: "#0f172a",
});
~~~
 
Object property names use camelCase, unlike CSS text. Values are strings in this example. Some CSS properties are unitless when expressed as numbers; when unsure, use a CSS string with an explicit unit.
 
A prop-based object can be returned from a function:
 
~~~jsx
const ColorBox = styled.div((props) => ({
  background: props.$background ?? "#e2e8f0",
  minHeight: "4rem",
  borderRadius: "0.5rem",
}));
~~~
 
Keep dynamic values finite and validated. A JavaScript object does not make arbitrary style input safer or more performant by itself.
 
## Nested selectors and media queries in objects
 
Nested rules can be expressed with selector keys:
 
~~~jsx
const InteractiveCard = styled.article({
  padding: "1rem",
  "&:hover": {
    borderColor: "#1d4ed8",
  },
  "&:focus-within": {
    outline: "3px solid #93c5fd",
  },
  "@media (min-width: 48rem)": {
    padding: "1.5rem",
  },
});
~~~
 
Object syntax can become harder to read when deeply nested. Use whichever form is clearer for the selectors and CSS being expressed. Do not mix syntaxes just to prove they are both available.
 
## Reusable fragments with css
 
The css helper is for composing a tagged CSS fragment, especially when it contains functions:
 
~~~jsx
const focusStyle = css`
  outline: 3px solid #2563eb;
  outline-offset: 2px;
`;
 
const TextInput = styled.input`
  border: 1px solid #64748b;
  &:focus-visible {
    ${focusStyle}
  }
`;
~~~
 
A helper can also receive props in an interpolation:
 
~~~jsx
const toneStyle = css`
  color: ${(props) => props.$danger ? "#b91c1c" : "#0f172a"};
`;
~~~
 
Use the helper when the fragment has a clear purpose and is reused. For a static string interpolation, a helper is often unnecessary. The official API explains when a returned template containing functions needs css for correct composition.
 
## Choose one notation consistently
 
Template literals resemble CSS and make browser examples easy to compare with a stylesheet. Style objects work well when values are already represented as JavaScript data. Teams should choose the convention that makes code easiest to review and maintain.
 
Do not confuse styled object styles with React's inline style prop. An inline style object is passed to a rendered element through style and is limited to declarations; styled object styles participate in styled-components composition and can express nested selectors and media queries.
 
## Exercises
 
### Exercise 1: Convert a property name
 
How is border-radius written in a JavaScript style object?
 
**Answer:** borderRadius, using camelCase.
 
### Exercise 2: Choose an object or template
 
A component has nested CSS selectors and the team writes regular CSS in all examples. Which format will likely be easier to read?
 
**Answer:** A tagged template is probably clearer because it preserves familiar CSS syntax and matches the team's convention.
 
### Exercise 3: Understand the helper
 
Why use css for a shared fragment that contains a function interpolation?
 
**Answer:** It preserves the fragment as a composable styled CSS template so its nested function interpolation is evaluated correctly in the composed style.
 
### Exercise 4: Distinguish the objects
 
Does passing style={{ marginTop: 8 }} to an element mean it is using styled-components object styles?
 
**Answer:** No. That is React's inline style prop. styled-components object styles are supplied to the styled factory and can include nested selectors and at-rules.
 
## Challenge: Convert a card style
 
Create a Card with object styles for padding, background, border, hover border color, and a medium-width padding change.
 
**One possible solution:**
 
~~~jsx
const Card = styled.article({
  padding: "1rem",
  background: "white",
  border: "1px solid #cbd5e1",
  borderRadius: "0.75rem",
  "&:hover": {
    borderColor: "#1d4ed8",
  },
  "@media (min-width: 48rem)": {
    padding: "1.5rem",
  },
});
~~~
 
Inspect the rendered styles and verify that the media query and hover state work in the target browsers. If your team prefers CSS templates, write the same rule there instead.
 
## Key takeaways
 
- styled-components supports static and prop-based JavaScript style objects.
- Object properties use camelCase.
- Object styles can represent nested selectors and media queries.
- css helps compose tagged fragments, especially those with function interpolations.
- Choose one style notation for clarity and distinguish it from React inline styles.
 
## References
 
- [Styled Components: Style Objects](https://styled-components.com/docs/advanced#style-objects)
- [Styled Components: css helper](https://styled-components.com/docs/api#css)
- [React: style prop](https://react.dev/reference/react-dom/components/common#applying-css-styles)