# Chapter 029: Integrating Existing CSS and Third-Party Components

Many applications already use global CSS, CSS Modules, a component library, or a utility framework. styled-components can coexist with them, but generated class names do not create a separate browser cascade. All CSS that matches an element participates in the same cascade.

## Import existing CSS deliberately
 
A project might keep a small global stylesheet:
 
~~~css
/* app.css */
html {
  box-sizing: border-box;
}

*, *::before, *::after {
  box-sizing: inherit;
}

.app-shell {
  min-height: 100vh;
}
~~~
 
Import it from the application entry point or another framework-supported location. Use styled-components for components that benefit from local component APIs. Avoid maintaining the same rule in both app.css and a styled template.
 
## Understand source order and specificity
 
styled-components injects style elements into the document. Existing stylesheet load order, specificity, cascade layers, and important declarations affect which style wins. When a component does not look as expected:
 
1. Inspect the target element and every matching declaration.
2. Compare selector specificity and cascade layers.
3. Confirm when each stylesheet is loaded.
4. Remove duplicate ownership or deliberately define the intended override.
5. Test in production as well as development if framework injection differs.
 
Do not automatically add important or a more complex selector. First identify why two systems both own the same property.
 
## CSS Modules and class composition
 
CSS Modules can coexist with a styled component. A custom React component may combine a module class with the received className:
 
~~~jsx
function LegacyBadge({ className, children }) {
  return (
    <span className={[styles.badge, className].filter(Boolean).join(" ")}>
      {children}
    </span>
  );
}

const StyledLegacyBadge = styled(LegacyBadge)`
  font-weight: 700;
`;
~~~
 
The custom component preserves the existing module class and adds the generated class. Be cautious about array joining and undefined values; the example filters empty values first. If the component is from a library, use its supported className, slot, or theme API.
 
## Utility classes and design systems
 
A utility framework can remain useful for layout while styled-components owns a reusable widget's state and theme. Establish a boundary: for example, page layout uses utilities and Button owns its visual variants. If every component has both a long utility string and an overriding CSS template, the team may be maintaining two sources of truth.
 
## Third-party widgets
 
Before styling a third-party component:
 
- Read its documented styling interface.
- Check if it forwards className or exposes slots.
- Confirm whether it renders into a portal.
- Check if its content is inside a Shadow DOM boundary.
- Verify whether its generated DOM structure is considered stable.
 
A selector that reaches through undocumented internal markup may break on a dependency update. Prefer a public API such as a slot class or theme token.
 
## Shadow DOM and separate style roots
 
A Shadow DOM isolates styles from the page's normal cascade. A style injected into document.head may not style content inside a shadow root. styled-components has documented StyleSheetManager target support for a target node; see Chapter 041 and verify exact version support. Do not solve a style-root problem by adding increasingly broad global selectors.
 
## Exercises
 
### Exercise 1: Generated name assumption
 
Does a generated class make a component immune to global button rules?
 
**Answer:** No. Global rules still match the button element and can win based on specificity, order, layers, or importance.
 
### Exercise 2: CSS Module class missing
 
A legacy component receives className but only renders styles.badge. What is needed to style it with styled-components?
 
**Answer:** Combine or forward the incoming className to the DOM element along with the module class.
 
### Exercise 3: Portal diagnosis
 
A dialog's styles do not apply to content rendered in a portal. What should you inspect?
 
**Answer:** Inspect where the portal mounts, which stylesheet target receives the generated styles, and whether the styling API supports that root. Also inspect the actual DOM and computed CSS.
 
### Exercise 4: Two sources of truth
 
A component's background is set by a utility class and by its styled template. What is the risk?
 
**Answer:** The final value depends on cascade details and becomes hard to maintain. Give the property one clear owner or document the intentional override.
 
## Challenge: Wrap a legacy component safely
 
A legacy Badge already uses a CSS Module class. Update it to accept and combine className, then add one styled rule. Preserve its text.
 
**One possible solution:**
 
~~~jsx
function LegacyBadge({ className, children }) {
  const classes = [styles.badge, className].filter(Boolean).join(" ");
  return <span className={classes}>{children}</span>;
}

const EmphasizedBadge = styled(LegacyBadge)`
  font-weight: 700;
`;
~~~
 
Test the rendered span to confirm both classes appear. If the CSS Module has a more specific rule, inspect computed styles instead of assuming the styled declaration wins.
 
## Key takeaways
 
- styled-components and existing CSS share the browser cascade.
- Generated class names reduce naming collisions but do not isolate styles.
- Custom components must preserve className when wrapped.
- Use public styling APIs for third-party components.
- Shadow DOM and portals can require a different stylesheet target.
 
## References
 
- [Styled Components: Existing CSS](https://styled-components.com/docs/advanced#existing-css)
- [Styled Components: Styling any component](https://styled-components.com/docs/basics#styling-any-component)
- [Styled Components: StyleSheetManager](https://styled-components.com/docs/api#stylesheetmanager)
- [MDN: CSS cascade](https://developer.mozilla.org/docs/Web/CSS/Cascade)