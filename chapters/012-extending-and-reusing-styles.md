# Chapter 012: Extending and Reusing Styles

Sometimes two components share a visual base but need a small, intentional difference. styled-components can extend an existing styled component. The new component keeps the original styles and adds or overrides declarations. This avoids copying a long rule set, but deep chains of extensions can hide where a style comes from.

## Extend a base component

~~~jsx
const Button = styled.button`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  font: inherit;
  cursor: pointer;
  background: #e2e8f0;
  color: #0f172a;
`;
 
const PrimaryButton = styled(Button)`
  background: #1d4ed8;
  color: white;
`;
 
const DangerButton = styled(Button)`
  background: #b91c1c;
  color: white;
`;
~~~
 
PrimaryButton and DangerButton retain the shared layout, border, radius, and typography. Their later declarations change the background and foreground. Each component has a clear name and can be used directly:
 
~~~jsx
<PrimaryButton type="button">Save</PrimaryButton>
<DangerButton type="button">Delete</DangerButton>
~~~
 
When rules conflict, the generated CSS and cascade determine the final value. Inspect the element's computed style if an override does not behave as expected. Do not assume that JavaScript declaration order alone explains every cascade interaction.
 
## Share a CSS fragment
 
A reusable fragment is useful when several components need the same declarations but should remain separate elements or have distinct APIs:
 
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
 
const ActionButton = styled.button`
  border: 0;
  &:focus-visible {
    ${focusStyle}
  }
`;
~~~
 
The css helper keeps the fragment composable. It is not necessary for every repeated declaration; use it when the shared block has a meaningful name and its reuse makes changes safer.
 
## Choose extension, composition, or a prop
 
Use extension when one component is a genuine visual specialization of another and should retain its base behavior. Use a shared fragment when the CSS is reusable but the components should not inherit each other's full styling contract. Use a prop variant when one component has several controlled states that callers choose.
 
For example:
 
- PrimaryButton can extend Button if it is a fixed specialized component.
- A shared focus ring can be a CSS fragment because inputs and buttons both need it.
- A Button with primary, secondary, and danger variants may use a typed variant prop if callers benefit from one consistent component API.
 
Avoid building a long chain such as BaseButton → CompactButton → PrimaryCompactButton → DestructivePrimaryCompactButton. A deep chain makes it difficult to find the source of a declaration. Flatten the design into a small shared base plus a finite variant map.
 
## Keep behavior and styles aligned
 
An extended component inherits the base component's props and behavior. Do not accidentally create a destructive-looking button that still has confusing text or wrong form behavior. A danger style should communicate intent, not perform deletion by itself. The caller still provides a label and event handler.
 
When extending a custom React component, className must be forwarded through that component to the correct DOM element, as explained in Chapter 008.
 
## Exercises
 
### Exercise 1: Find the repeated declarations
 
Two buttons share border radius, font, and padding, but have different colors. What can you share?
 
**Answer:** Put the common declarations in a base Button component and extend it for fixed specializations, or use one Button with a finite variant map. Choose the API that is clearest to callers.
 
### Exercise 2: Choose a fragment
 
An input and a link both need the same visible keyboard focus outline. Should one extend the other?
 
**Answer:** No. They are different semantic controls. A named CSS fragment or shared theme token is more appropriate than making one inherit all styles from the other.
 
### Exercise 3: Identify an over-abstraction
 
A codebase has six levels of styled component extension. What is the maintenance risk?
 
**Answer:** A declaration's source and precedence become difficult to trace. Prefer a shallow base and clear variants or reusable fragments.
 
### Exercise 4: Separate appearance from action
 
Does extending Button to use a danger color make its click handler delete an item?
 
**Answer:** No. Styles affect appearance, not business behavior. The caller must provide an explicit handler and accessible label.
 
## Challenge: Build two call-to-action buttons
 
Create a shared Button base, then extend it into PrimaryButton and QuietButton. The primary version should be filled; the quiet version should be transparent with a border.
 
**One possible solution:**
 
~~~jsx
const Button = styled.button`
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  font: inherit;
  font-weight: 600;
`;
 
const PrimaryButton = styled(Button)`
  border: 1px solid #1d4ed8;
  background: #1d4ed8;
  color: white;
`;
 
const QuietButton = styled(Button)`
  border: 1px solid #64748b;
  background: transparent;
  color: #1e293b;
`;
 
function Actions() {
  return (
    <div>
      <PrimaryButton type="button">Save changes</PrimaryButton>
      <QuietButton type="button">Cancel</QuietButton>
    </div>
  );
}
~~~
 
Both controls retain the shared typography and spacing. In a full component, add hover, focus-visible, active, and disabled styles and verify contrast in every state.
 
## Key takeaways
 
- styled(ExistingComponent) can extend an existing styled component.
- CSS fragments can share a focused group of declarations across different elements.
- Use variants for controlled states and extensions for clear specializations.
- Keep extension chains shallow so style ownership remains understandable.
- Visual styling does not supply behavior or accessible text.
 
## References
 
- [Styled Components: Extending styles](https://styled-components.com/docs/basics#extending-styles)
- [Styled Components: The css helper](https://styled-components.com/docs/api#css)
- [Styled Components: Adapting based on props](https://styled-components.com/docs/basics#adapting-based-on-props)