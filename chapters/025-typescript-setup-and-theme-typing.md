# Chapter 025: TypeScript Setup and Theme Typing

styled-components v6 includes its own TypeScript definitions. For a new v6 project, you normally do not need the community @types/styled-components package. Older major versions may use different type setup, so always check the installed version first.

This chapter extends the library's DefaultTheme interface so TypeScript knows which values are available on props.theme.

## Define the theme contract

Create a declaration file included by the TypeScript project, for example src/styled.d.ts:
 
~~~ts
import "styled-components";

declare module "styled-components" {
  export interface DefaultTheme {
    colors: {
      page: string;
      surface: string;
      text: string;
      border: string;
      action: string;
    };
    space: {
      small: string;
      medium: string;
      large: string;
    };
  }
}
~~~
 
Module augmentation extends the package's existing interface. It does not create a runtime object. The file must be included by tsconfig, usually because it is inside the source tree included by the project. If TypeScript does not see the declaration, check tsconfig include settings and editor diagnostics.
 
## Type the actual theme object
 
~~~ts
import type { DefaultTheme } from "styled-components";

export const lightTheme = {
  colors: {
    page: "#f8fafc",
    surface: "#ffffff",
    text: "#0f172a",
    border: "#cbd5e1",
    action: "#1d4ed8",
  },
  space: {
    small: "0.5rem",
    medium: "1rem",
    large: "1.5rem",
  },
} satisfies DefaultTheme;
~~~
 
The satisfies operator checks that the object follows DefaultTheme while preserving useful inferred literal types. It requires a TypeScript version that supports satisfies. If the project uses an older compiler, use an explicit annotation and understand that it may widen literal values.
 
Now a styled interpolation can access a known token:
 
~~~tsx
const Card = styled.article`
  padding: ${(props) => props.theme.space.medium};
  color: ${(props) => props.theme.colors.text};
  background: ${(props) => props.theme.colors.surface};
`;
~~~
 
If you mistype colors.surfaec, TypeScript can report that the property does not exist. This catches a class of errors before the component runs.
 
## Keep types and runtime data aligned
 
A declaration file describes what exists at runtime; it does not create those values. If DefaultTheme says colors.action exists but the object omits it, a separately typed object may fail compilation, but loose casts can hide the mismatch. Avoid casting unknown objects to DefaultTheme without validation.
 
If multiple themes are supported, give them a shared contract:
 
~~~ts
export const darkTheme = {
  colors: {
    page: "#0b1220",
    surface: "#111c2e",
    text: "#f8fafc",
    border: "#334155",
    action: "#93c5fd",
  },
  space: {
    small: "0.5rem",
    medium: "1rem",
    large: "1.5rem",
  },
} satisfies DefaultTheme;
~~~
 
The same shape lets components work under either theme. A missing field in one theme is a compile-time error.
 
## Version-specific type advice
 
v6 ships type declarations in the package. Do not install @types/styled-components by habit in a v6 project; duplicate declarations can cause confusing errors. If you are maintaining v5, follow its version-specific migration guidance. Also avoid copying API types from v7 alpha examples into stable v6 code without checking compatibility.
 
## Exercises
 
### Exercise 1: Declaration or runtime?
 
Does the DefaultTheme interface create the theme object?
 
**Answer:** No. It tells TypeScript the expected shape. The JavaScript or TypeScript theme object supplies runtime values.
 
### Exercise 2: Missing token
 
The component reads props.theme.colors.accent, but DefaultTheme has no accent key. What should you do?
 
**Answer:** Decide whether accent is part of the design contract. Add it consistently to the interface and all theme objects, or change the component to use an existing token.
 
### Exercise 3: Type package
 
A v6 project has both bundled declarations and an old @types package. What should you investigate?
 
**Answer:** Confirm the versions and remove the redundant or incompatible community package if appropriate, following the v6 migration documentation. Do not solve type conflicts by stacking declarations blindly.
 
### Exercise 4: Theme interface mismatch
 
Why is a type assertion such as object as DefaultTheme risky?
 
**Answer:** It tells TypeScript to trust the shape without checking it. Missing runtime values can still cause undefined styles.
 
## Challenge: Add a typed success token
 
Extend DefaultTheme with a success color, update both light and dark theme objects, and create a styled success message that uses the token.
 
**One possible solution:**
 
In the declaration:
 
~~~ts
success: string;
~~~
 
Add a suitable success value to each theme's colors object, then define:
 
~~~tsx
const SuccessMessage = styled.p`
  color: ${(props) => props.theme.colors.success};
`;
~~~
 
If one theme forgets the token, TypeScript reports that its object does not satisfy DefaultTheme. Choose each theme's success color and background together and verify contrast.
 
## Key takeaways
 
- v6 provides its TypeScript declarations directly.
- Augment DefaultTheme to describe the runtime theme contract.
- The declaration file must be included by the TypeScript project.
- Type every theme object against the same contract.
- Avoid unsafe casts that hide missing runtime values.
 
## References
 
- [Styled Components: TypeScript](https://styled-components.com/docs/api#typescript)
- [Styled Components: v6 migration](https://styled-components.com/docs/faqs#what-do-i-need-to-do-to-migrate-to-v6)
- [TypeScript: Declaration merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html)
- [TypeScript: satisfies operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html)