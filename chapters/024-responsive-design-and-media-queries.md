# Chapter 024: Responsive Design and Media Queries

Responsive design adapts an interface to available space and user needs. styled-components templates accept ordinary CSS media queries. Begin with a layout that works in a narrow viewport, then add changes when the content has more room.

## Mobile-first grid

~~~jsx
const CardGrid = styled.div`
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;

  @media (min-width: 42rem) {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  @media (min-width: 68rem) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
`;
~~~
 
The narrow layout is the default. Wider rules add columns only when space is available. minmax(0, 1fr) helps grid children shrink rather than overflow because of long unbreakable content.
 
## Adapt typography and spacing
 
A component can change its padding at a breakpoint:
 
~~~jsx
const PageShell = styled.main`
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
  padding-block: 1.25rem;

  @media (min-width: 48rem) {
    padding-block: 2.5rem;
  }
`;
~~~
 
Do not choose breakpoints based only on popular device names. Add a breakpoint when the content needs it. Test the interface at widths where buttons wrap, navigation changes, or cards stop fitting comfortably.
 
## Prefer fluid layout where possible
 
CSS functions such as min(), max(), and clamp() can create fluid dimensions without many breakpoints:
 
~~~css
.page-title {
  font-size: clamp(1.8rem, 4vw, 3rem);
}
~~~
 
A width can use a maximum measure and flexible gutters. Grid and flexbox can wrap naturally. Use media queries for a meaningful layout change; use fluid values for gradual scaling.
 
## Responsive behavior and component boundaries
 
A component may need to know its container width rather than the viewport. Container queries can be a better fit for reusable cards that appear in different page layouts. They are ordinary CSS features, but verify browser support for the audience and installed tooling. Define a containment context on an ancestor and query that container.
 
Avoid scattering unrelated breakpoints through every component. Reuse a small documented scale when it makes the design consistent. If a breakpoint is not meaningful across the product, a local media query can still be correct.
 
## Test more than width
 
Check:
 
- Narrow and wide viewports.
- Zoom and larger text settings.
- Long words, translations, and user-generated content.
- Keyboard focus after responsive navigation changes.
- Reduced motion, if layout transitions are animated.
- Touch targets and controls that move or disappear.
 
Responsive behavior is not only “fits on mobile.” Content and interaction should remain usable.
 
## Exercises
 
### Exercise 1: Pick a breakpoint from content
 
A grid of three 18rem cards becomes cramped at 700px. Should you keep three columns because the design file says “tablet”?
 
**Answer:** No. Use the breakpoint where the content fits comfortably. The design's label is less important than the actual available space and usability.
 
### Exercise 2: Narrow-first logic
 
Why is a one-column default often a good mobile-first starting point?
 
**Answer:** It provides a simple usable layout for narrow screens. Wider breakpoints can progressively add columns when enough room exists.
 
### Exercise 3: Breakpoint or clamp
 
A heading should grow smoothly between 1.8rem and 3rem. Which CSS function can express that?
 
**Answer:** clamp() can define a preferred fluid value with a minimum and maximum.
 
### Exercise 4: Content test
 
Name one responsive test beyond changing viewport width.
 
**Answer:** Increase browser text size, test a long translated label, use keyboard navigation, or check zoom. These reveal issues that a simple width check can miss.
 
## Challenge: Make a responsive reading grid
 
Create a grid that is one column on narrow screens, two columns on medium screens, and three columns on wide screens. Keep equal gaps and prevent cards from forcing overflow.
 
**One possible solution:**
 
~~~jsx
const ReadingGrid = styled.div`
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1rem;

  @media (min-width: 42rem) {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  @media (min-width: 68rem) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
`;
~~~
 
Render article cards as children and test with both short titles and long content. If a card has a minimum width requirement, use an auto-fit or auto-fill grid only after verifying how it behaves at the smallest viewport.
 
## Key takeaways
 
- Use ordinary CSS media queries inside styled templates.
- Start with a narrow layout and add breakpoints for content needs.
- Use fluid functions for gradual scaling and breakpoints for structural changes.
- Consider container queries for components whose layout depends on their parent.
- Test text, zoom, touch, keyboard, and translated content.
 
## References
 
- [Styled Components: Coming from CSS](https://styled-components.com/docs/basics#coming-from-css)
- [MDN: Responsive design](https://developer.mozilla.org/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN: clamp()](https://developer.mozilla.org/docs/Web/CSS/clamp)
- [MDN: CSS container queries](https://developer.mozilla.org/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)