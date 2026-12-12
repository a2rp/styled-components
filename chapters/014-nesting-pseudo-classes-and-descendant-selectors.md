# Chapter 014: Nesting, Pseudo-Classes, and Descendant Selectors

A styled component can use the same selectors and states you know from CSS. Nesting with the ampersand refers to the current component selector. Use it for states and related child rules, while keeping selectors short enough to understand.

## Pseudo-classes for interaction states

~~~jsx
const Button = styled.button`
  border: 1px solid #1d4ed8;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: #1d4ed8;
  color: white;
  cursor: pointer;

  &:hover {
    background: #1e40af;
  }

  &:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 2px;
  }

  &:disabled {
    cursor: not-allowed;
    opacity: 0.6;
  }
`;
~~~
 
The ampersand means “this component.” &:hover targets this button while it is hovered. &:focus-visible gives a visible keyboard focus treatment. &:disabled matches a button with its real disabled attribute. A hover style alone is not enough because keyboard and touch users need other ways to understand interaction.
 
## Selectors for children
 
A component may style a known child element:
 
~~~jsx
const ArticleCard = styled.article`
  padding: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;

  & > h2 {
    margin-top: 0;
    font-size: 1.25rem;
  }

  & p {
    color: #475569;
    line-height: 1.6;
  }
`;
~~~
 
The child combinator > targets a direct child. A space targets a descendant at any depth. Use these selectors only when the component owns or documents the expected child structure. If a selector silently depends on arbitrary markup, a dedicated child component may be clearer.
 
## Pseudo-elements
 
Pseudo-elements style a part of an element or add a decorative box:
 
~~~jsx
const RequiredLabel = styled.label`
  &::after {
    content: " (required)";
    color: #b91c1c;
    font-size: 0.875em;
  }
`;
~~~
 
Do not use generated content for essential information that must be available to assistive technology, copied, or translated. In this example, the actual input should still have the required attribute and form validation; the decoration is supplementary. A visible textual required cue may be preferable depending on the form.
 
## Avoid selector sprawl
 
A selector such as a card targeting a deeply nested span inside an arbitrary child is tightly coupled to implementation details. Prefer:
 
- A child styled component with an explicit role.
- A small, documented class or data attribute for a stable state.
- A CSS custom property when a parent provides a design token.
- A component prop when state changes both visuals and behavior.
 
Avoid excessive nesting and specificity. Specificity conflicts become harder to diagnose when many parents reach into their descendants.
 
## Exercises
 
### Exercise 1: Read the ampersand
 
What does &:hover target inside a styled button?
 
**Answer:** It targets the current styled button when the browser reports the hover state.
 
### Exercise 2: Keyboard focus
 
Why should an interactive control use focus-visible styling?
 
**Answer:** Keyboard users need to see which control is focused. Focus-visible can show the indicator in keyboard navigation contexts while avoiding an unnecessary indicator for some pointer interactions. Never remove all focus indication without an accessible replacement.
 
### Exercise 3: Child or descendant
 
A selector uses & > h2. Does it match a nested h2 inside a div, or only a direct child h2?
 
**Answer:** Only a direct child h2. A descendant selector with a space can match deeper nested elements.
 
### Exercise 4: Decorative content
 
Should a CSS pseudo-element contain the only label for a required field?
 
**Answer:** No. Essential instructions should be real text associated with the field. Generated content can be missed by some assistive technology and may not be copied or translated reliably.
 
## Challenge: Add robust card interaction styles
 
Create a clickable card action that has default, hover, focus-visible, and disabled states. Keep the real control a button and avoid relying on hover alone.
 
**One possible solution:**
 
~~~jsx
const CardAction = styled.button`
  display: block;
  width: 100%;
  text-align: left;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  padding: 1rem;
  background: white;
  color: #0f172a;

  &:hover:not(:disabled) {
    border-color: #1d4ed8;
    background: #eff6ff;
  }

  &:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
  }

  &:disabled {
    cursor: not-allowed;
    opacity: 0.55;
  }
`;
~~~
 
The control remains a button for an action. It has keyboard focus styling, and disabled is represented by the native attribute rather than a color alone.
 
## Key takeaways
 
- Use ampersand nesting for current-element states and owned child rules.
- Hover, focus-visible, active, and disabled are different interaction states.
- Keep selectors short and tied to a documented component structure.
- Pseudo-elements should not carry essential content by themselves.
- Prefer explicit child components when deep selectors become hard to follow.
 
## References
 
- [Styled Components: Coming from CSS](https://styled-components.com/docs/basics#coming-from-css)
- [Styled Components: CSS nesting and selectors](https://styled-components.com/docs/advanced)
- [MDN: Pseudo-classes](https://developer.mozilla.org/docs/Web/CSS/Pseudo-classes)
- [MDN: CSS selectors](https://developer.mozilla.org/docs/Web/CSS/CSS_selectors)
- [WAI: Keyboard accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)