# Chapter 027: Refs, Forwarding, and Component Interoperability

A ref gives React code access to a DOM node or a value that persists between renders. Refs are useful for focusing an input, measuring an element, or integrating with a library that needs a DOM node. A styled native element supports the normal ref flow, but a custom component must expose and forward a ref deliberately.

## Focus a styled input

~~~tsx
import { useRef } from "react";

const SearchInput = styled.input`
  border: 1px solid #64748b;
  border-radius: 0.4rem;
  padding: 0.65rem;
`;

function SearchPanel() {
  const inputRef = useRef<HTMLInputElement>(null);

  function focusSearch() {
    inputRef.current?.focus();
  }

  return (
    <section>
      <label htmlFor="search">Search articles</label>
      <SearchInput id="search" ref={inputRef} type="search" />
      <button type="button" onClick={focusSearch}>
        Focus search
      </button>
    </section>
  );
}
~~~
 
The ref points to the underlying input element, so calling focus() focuses the actual control. The null check is necessary because the input is not mounted or may have been removed when the function runs.
 
## Custom components need a ref contract
 
If you wrap a custom React component with styled, a ref may point to that component or reach the underlying DOM node depending on how the component is implemented and which React version is used. Decide and document what the ref means.
 
In React 18 and earlier, custom function components commonly use forwardRef:
 
~~~tsx
const TextInput = React.forwardRef<HTMLInputElement, TextInputProps>(
  function TextInput(props, ref) {
    return <input {...props} ref={ref} />;
  }
);

const StyledTextInput = styled(TextInput)`
  border: 1px solid #64748b;
`;
~~~
 
React 19 changes ref handling so function components can receive ref as a prop; the recommended pattern depends on the React version and library contract. Follow the current React documentation and do not copy forwardRef or ref-as-prop patterns without checking the project's target version.
 
## Do not use refs for ordinary data flow
 
A ref is not a replacement for state. If changing a value should update the interface, use React state. If a value is only needed for an imperative action and should not itself trigger rendering, a ref may be appropriate.
 
For example, a “focus search” button is an imperative action, so a ref makes sense. The current search query is visible data, so it should generally be controlled with state or form handling rather than stored only in a ref.
 
## Forwarding className and ref are separate
 
Custom components styled by styled-components need to forward className for styles. A ref is another independent contract. A component can forward className correctly and still drop ref, or forward ref and drop className. Test each behavior that the component promises.
 
When integrating a third-party widget, check whether its ref points to a DOM node, a controller object, or nothing. Some components expose an imperative handle rather than the raw node. Do not assume every ref has focus(), measure(), or DOM properties.
 
## Exercises
 
### Exercise 1: State or ref?
 
You need to display a search query as the user types. Should the query live only in a ref?
 
**Answer:** No. The visible query should participate in React rendering, so use state or another controlled form approach. A ref is suitable for imperative access such as focusing the input.
 
### Exercise 2: Why optional chaining?
 
Why does the focus example use inputRef.current?.focus()?
 
**Answer:** The current value can be null if the input is not mounted or the ref has not been assigned. Optional chaining avoids calling a method on null.
 
### Exercise 3: Two independent contracts
 
A styled custom input applies styles but does not respond to a ref. What should you inspect?
 
**Answer:** Inspect whether the component forwards className and ref separately, confirm its declared prop types, and check the React version's ref pattern.
 
### Exercise 4: Third-party ref meaning
 
A chart component exposes a ref object with an exportImage method. Should your code assume it is an HTML canvas?
 
**Answer:** No. Follow the chart library's documented imperative handle. A ref can point to a component API rather than a DOM node.
 
## Challenge: Add an imperative focus action
 
Build a component with a styled input and a button that focuses it. Keep the input label and type, and explain why a ref is suitable.
 
**One possible solution:**
 
~~~tsx
function QuickSearch() {
  const fieldRef = React.useRef<HTMLInputElement>(null);

  return (
    <div>
      <label htmlFor="quick-search">Search</label>
      <SearchInput
        id="quick-search"
        ref={fieldRef}
        type="search"
      />
      <button
        type="button"
        onClick={() => fieldRef.current?.focus()}
      >
        Focus search
      </button>
    </div>
  );
}
~~~
 
The ref is used for one imperative browser action. The query itself should still be handled as form data or React state. In a custom input wrapper, implement the ref-forwarding pattern supported by your React version.
 
## Key takeaways
 
- A styled native input can receive a normal ref.
- Custom components must explicitly define ref behavior.
- className forwarding and ref forwarding are separate concerns.
- Use state for rendered data and refs for imperative access.
- Follow React-version-specific guidance for custom function component refs.
 
## References
 
- [Styled Components: Refs](https://styled-components.com/docs/advanced#refs)
- [React: useRef](https://react.dev/reference/react/useRef)
- [React: forwardRef](https://react.dev/reference/react/forwardRef)
- [React: Manipulating the DOM with refs](https://react.dev/learn/manipulating-the-dom-with-refs)