# Chapter 026: Typing Component Props and Polymorphic Usage

TypeScript can describe which props a styled component accepts and which values are valid. This improves editor help and catches misspelled variants. Use precise types rather than any, which disables most of the protection.

## Type a finite style prop

~~~tsx
type ButtonVariant = "primary" | "secondary" | "danger";

type ButtonProps = {
  $variant?: ButtonVariant;
};

const Button = styled.button<ButtonProps>`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: ${(props) =>
    props.$variant === "primary"
      ? "#1d4ed8"
      : props.$variant === "danger"
        ? "#b91c1c"
        : "#e2e8f0"};
  color: ${(props) =>
    props.$variant === "secondary" ? "#0f172a" : "white"};
`;
~~~
 
Allowed values are explicit. A typo such as primray is a TypeScript error. The optional marker means callers may omit the prop, in which case the CSS uses the secondary default.
 
~~~tsx
<Button $variant="primary" type="button">Save</Button>
<Button $variant="danger" type="button">Delete</Button>
<Button type="button">More</Button>
~~~
 
Because $variant is transient, it is for styling and is filtered from the native button. type remains a native button attribute.
 
## Extend native props carefully
 
A styled native element already accepts the appropriate HTML attributes through its base type. Add only your custom props:
 
~~~tsx
type BadgeProps = {
  $tone: "neutral" | "success" | "warning";
};

const Badge = styled.span<BadgeProps>`
  border-radius: 999px;
  padding: 0.2rem 0.55rem;
`;
~~~
 
You do not need to rewrite every span attribute. If you create a custom React component, define its public props, including className if it will be styled, and forward the relevant values to the DOM.
 
## Polymorphic targets and as
 
The as prop changes the target element. TypeScript can infer some target attributes in supported styled-components versions, but polymorphic public APIs are easy to overcomplicate. Prefer a constrained set of component choices where possible:
 
~~~tsx
<Button as="a" href="/saved">View saved items</Button>
<Button as="button" type="button">Save</Button>
~~~
 
The link needs href; the button uses button attributes. Check the exact type behavior for the installed package major version and framework. Do not silence type errors with any if the chosen element and supplied attributes do not agree.
 
For a reusable design-system primitive, separate LinkButton from ActionButton when their semantics and supported props differ. Both can share a CSS fragment, while each exports a simpler and safer API.
 
## Type custom component props
 
~~~tsx
type LabelProps = {
  className?: string;
  children: React.ReactNode;
};

function Label({ className, children }: LabelProps) {
  return <span className={className}>{children}</span>;
}

const StyledLabel = styled(Label)`
  font-weight: 700;
`;
~~~
 
className is important: styled-components passes its generated class through it. If the custom component omits or drops this prop, the CSS does not attach. For a custom component with a ref or other native attributes, define the actual public contract rather than claiming it accepts every possible property.
 
## Common type errors
 
- **Theme property missing:** augment DefaultTheme and ensure the runtime object has the value.
- **Variant string too wide:** use a string union rather than plain string.
- **Styling prop reaches the DOM:** use a transient prop or deliberate prop filtering.
- **Custom component styles do not apply:** include and forward className.
- **Ref type is unexpected:** inspect whether the target is a DOM element or custom component and check current React typing guidance.
 
Do not add casts until you understand the mismatch. A cast can make the error disappear while leaving a broken runtime prop flow.
 
## Exercises
 
### Exercise 1: Restrict the variant
 
Why is ButtonVariant better than string?
 
**Answer:** The union limits callers to known choices and lets the compiler catch misspellings.
 
### Exercise 2: Native or styling prop
 
Classify $tone, disabled, and aria-label.
 
**Answer:** $tone is a styling-only prop; disabled is a native interaction attribute; aria-label is an accessibility attribute.
 
### Exercise 3: Fix custom component styling
 
A custom component's props do not include className. What should you change?
 
**Answer:** Add className to the component's props and apply it to the DOM element that should receive the generated CSS class.
 
### Exercise 4: Polymorphic API design
 
A component is commonly rendered as a button and a link, but their props often get mixed up. What is a maintainable alternative?
 
**Answer:** Export separate ActionButton and NavigationLink components with correct semantics and props, sharing a CSS fragment or base styles.
 
## Challenge: Type a status badge
 
Create a Badge with required tone values neutral, success, and warning. Make its style use a lookup map and ensure unsupported strings fail type checking.
 
**One possible solution:**
 
~~~tsx
type Tone = "neutral" | "success" | "warning";

const toneStyles: Record<Tone, { background: string; color: string }> = {
  neutral: { background: "#e2e8f0", color: "#334155" },
  success: { background: "#dcfce7", color: "#166534" },
  warning: { background: "#fef3c7", color: "#92400e" },
};

const Badge = styled.span<{ $tone: Tone }>`
  background: ${(props) => toneStyles[props.$tone].background};
  color: ${(props) => toneStyles[props.$tone].color};
  border-radius: 999px;
  padding: 0.2rem 0.55rem;
`;

<Badge $tone="success">Saved</Badge>
~~~
 
Record enforces that every Tone has a style object. A value such as danger is rejected until it is intentionally added to the union and map.
 
## Key takeaways
 
- Type styling props with unions and explicit defaults.
- Native styled elements already have native element props.
- Custom components must accept and forward className.
- Polymorphic types depend on the target and library version.
- Separate components can be safer than a broad any-element primitive.
 
## References
 
- [Styled Components: TypeScript](https://styled-components.com/docs/api#typescript)
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [TypeScript: Union types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)
- [React: TypeScript guide](https://react.dev/learn/typescript)