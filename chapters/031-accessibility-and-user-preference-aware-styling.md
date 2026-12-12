# Chapter 031: Accessibility and User-Preference-Aware Styling

Accessibility is part of component behavior, not a decorative layer added at the end. styled-components can express focus, contrast, responsive, and preference-aware CSS, but it cannot choose correct semantics or accessible names automatically.

## Keep native semantics
 
Use a button for an action, a link for navigation, a label for an input, and a heading for a section title. A styled div does not gain keyboard behavior merely because it looks clickable. Native elements provide behavior that would otherwise require extra code and testing.
 
## Make focus visible
 
~~~jsx
const Button = styled.button`
  border: 1px solid #1d4ed8;
  padding: 0.65rem 1rem;

  &:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 3px;
  }
`;
~~~
 
Do not remove the browser outline unless a visible replacement is present. Test with the keyboard: press Tab and Shift+Tab, activate with the expected key, and make sure focus is not hidden behind sticky UI.
 
## Check contrast and state
 
Check text against its actual background, including hover and disabled states. Check borders and icons when they communicate control boundaries or meaning. Do not rely only on color to convey status; pair color with text or an icon and accessible name. Choose the actual foreground/background pair as a unit and verify it with a contrast checker.
 
## Honor motion preferences
 
Animations and transitions should be nonessential. Use prefers-reduced-motion to remove or shorten movement where practical. Also avoid flashing content and make sure important text remains visible if animation is disabled.
 
~~~css
@media (prefers-reduced-motion: reduce) {
  .animated-control {
    transition: none;
    animation: none;
  }
}
~~~
 
## Support zoom, text size, and high-contrast modes
 
Prefer relative units for text and spacing where appropriate. Avoid fixed heights that clip enlarged text. Test browser zoom, larger default font settings, and operating-system contrast settings. Use currentColor and clear borders where useful so controls remain visible in different color schemes.
 
## Accessible forms
 
A styled input still needs an associated label. Error text should be programmatically related to the field when appropriate, and the error state should not be communicated only by a red border. Keep validation messages understandable and visible, and move focus appropriately when the form submission fails.
 
## Test with real interaction
 
Use keyboard navigation and at least one screen-reader/browser combination for critical flows. Automated accessibility tools find some problems but cannot determine whether labels, announcements, and interaction order make sense. Check every theme and responsive mode too.
 
## Exercises
 
### Exercise 1: Color-only state
 
An error field turns red but has no error text. What is missing?
 
**Answer:** The user needs an explicit error message and an accessible relationship between the field and its error where appropriate. Color alone is insufficient.
 
### Exercise 2: Focus outline
 
Why is outline: none unsafe as a general rule?
 
**Answer:** It removes the visual focus indicator, making keyboard navigation difficult. Provide a visible focus replacement if the default is changed.
 
### Exercise 3: Reduced motion
 
Should a success message disappear when reduced motion is enabled?
 
**Answer:** No. The message is essential content. Disable or reduce its animation, but keep it visible and understandable.
 
### Exercise 4: Disabled appearance
 
A button looks gray but still submits. What is the problem?
 
**Answer:** Styling only changed appearance. Use the actual disabled attribute if the control is disabled, and ensure the application behavior matches.
 
## Challenge: Review an accessible button
 
Create a styled button with a visible focus indicator, clear disabled state, inherited font, and a reduced-motion-safe transition. Explain what remains the caller's responsibility.
 
**One possible solution:**
 
~~~jsx
const ActionButton = styled.button`
  border: 1px solid #1d4ed8;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: #1d4ed8;
  color: white;
  font: inherit;
  transition: background-color 120ms ease;

  &:hover:not(:disabled) {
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

  @media (prefers-reduced-motion: reduce) {
    transition: none;
  }
`;
~~~
 
The caller still provides meaningful button text, correct type, and real disabled state, and wires the intended action. The team should verify foreground/background contrast, including focus and disabled states.
 
## Key takeaways
 
- CSS styling cannot replace semantic HTML or accessible names.
- Keep visible keyboard focus and test actual keyboard interaction.
- Do not communicate state by color alone.
- Respect reduced-motion preferences and keep essential content visible.
- Test zoom, contrast, forms, and every theme.
 
## References
 
- [Styled Components: Accessibility](https://styled-components.com/docs/advanced#accessibility)
- [WAI: Keyboard accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
- [WAI: Focus visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
- [WAI: Contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/docs/Web/CSS/@media/prefers-reduced-motion)