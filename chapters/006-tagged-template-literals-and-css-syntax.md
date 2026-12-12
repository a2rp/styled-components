# Chapter 006: Tagged Template Literals and CSS Syntax

styled-components uses a JavaScript feature called a tagged template literal. A normal template turns text into a string. A tagged template calls a function with the literal text and each inserted JavaScript expression as separate values. In this library, the styled tag uses those parts to create a React component and its CSS.

## Write ordinary CSS in a template

~~~jsx
const SectionTitle = styled.h2`
  color: #1f2937;
  margin-block: 0 0.75rem;
`;
~~~

styled.h2 is the JavaScript tag. The text between the delimiters is CSS. Use CSS spelling: property names are kebab-case, declarations use colons, and semicolons separate declarations. For example, use font-size rather than fontSize. camelCase belongs to JavaScript style objects, covered later in Chapter 028.

A longer example:

~~~jsx
const Summary = styled.p`
  font-size: 1rem;
  line-height: 1.6;
  max-width: 65ch;
  color: #475569;
`;
~~~

You can also write CSS comments inside the template:
 
~~~jsx
const Panel = styled.section`
  /* Keep the text away from the border. */
  padding: 1rem;
  border: 1px solid #cbd5e1;
`;
~~~
 
Invalid CSS values or misspelled properties may be ignored by the browser. If a rule is not taking effect, inspect the generated stylesheet and the computed styles in browser developer tools.
 
## Insert JavaScript values
 
A template can include expressions. A function interpolation receives component props and returns a value that contributes to the style:
 
~~~jsx
const StatusText = styled.p`
  color: ${(props) =>
    props.$status === "error" ? "#b91c1c" : "#166534"};
`;
 
<StatusText $status="error">Could not save the article.</StatusText>
<StatusText $status="success">Article saved.</StatusText>
~~~
 
The expression is JavaScript; the surrounding declarations are CSS. The example selects one of two known colors. The dollar-prefixed prop is a styling-only prop convention; Chapter 010 explains transient props and HTML forwarding.
 
Dynamic styles should be constrained. Do not accept arbitrary text from an input and use it as a CSS value. A small set of named variants is easier to test, safer to review, and consistent with a design system:
 
~~~jsx
const tones = {
  error: "#b91c1c",
  success: "#166534",
  pending: "#92400e",
};
 
const StatusLabel = styled.span`
  color: ${(props) => tones[props.$status] ?? tones.pending};
`;
~~~
 
In TypeScript, define the allowed values as a union. In JavaScript, validate at the component boundary and provide a safe default. Avoid generating a unique rule for every arbitrary value; Chapter 034 explains this performance concern.
 
## Compose reusable CSS
 
The css helper creates a reusable interpolation, useful when a shared style includes nested selectors or functions:
 
~~~jsx
const focusRing = css`
  outline: 3px solid #2563eb;
  outline-offset: 2px;
`;
 
const TextField = styled.input`
  border: 1px solid #94a3b8;
  padding: 0.5rem 0.75rem;
  &:focus-visible {
    ${focusRing}
  }
`;
~~~
 
For one simple declaration, a helper may add needless indirection. Use it when a named fragment improves reuse or readability.
 
## Exercises
 
### Exercise 1: Identify the parts
 
In the SectionTitle example, identify the JavaScript tag and the CSS text.
 
**Answer:** styled.h2 is the tag. The declarations inside the template delimiters are CSS text.
 
### Exercise 2: Correct the property
 
A learner writes fontSize: 20px in a CSS template. What is the correction?
 
**Answer:** Write font-size: 20px. The template uses CSS syntax, not a JavaScript object.
 
### Exercise 3: Limit dynamic values
 
A component accepts any user-provided color. Give a safer design.
 
**Answer:** Offer a finite set of named tones such as error, success, and pending, map each tone to a reviewed token, and use a safe fallback for invalid values.
 
### Exercise 4: Explain interpolation
 
What does the function passed into the color declaration receive?
 
**Answer:** It receives the styled component's props. It can inspect a styling prop and return a CSS value.
 
## Challenge: Make a three-state message
 
Create a Message component with info, success, and error variants. Each variant should choose known foreground and background colors; unknown values should fall back to info.
 
**One possible solution:**
 
~~~jsx
const messageColors = {
  info: { text: "#1d4ed8", background: "#eff6ff" },
  success: { text: "#166534", background: "#f0fdf4" },
  error: { text: "#b91c1c", background: "#fef2f2" },
};
 
const Message = styled.div`
  color: ${(props) =>
    (messageColors[props.$tone] ?? messageColors.info).text};
  background: ${(props) =>
    (messageColors[props.$tone] ?? messageColors.info).background};
  border-radius: 0.5rem;
  padding: 0.75rem 1rem;
`;
~~~
 
In a real TypeScript component, type tone as the exact set of permitted strings and test every color pair for readable contrast.
 
## Key takeaways
 
- The styled tag receives CSS text and interpolated JavaScript values.
- Templates use normal CSS syntax, including kebab-case property names.
- Function interpolations can read component props.
- Keep variants finite and validated; do not insert arbitrary user text into CSS.
- Use css for reusable fragments when it makes composition clearer.
 
## References
 
- [Styled Components: Tagged Template Literals](https://styled-components.com/docs/advanced#tagged-template-literals)
- [Styled Components: The css helper](https://styled-components.com/docs/api#css)
- [Styled Components: Adapting based on props](https://styled-components.com/docs/basics#adapting-based-on-props)
- [MDN: Template literals](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Template_literals)