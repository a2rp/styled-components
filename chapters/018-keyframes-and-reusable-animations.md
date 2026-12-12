# Chapter 018: Keyframes and Reusable Animations

CSS animations can make state changes easier to notice, but motion should serve a purpose. styled-components exports keyframes for creating a reusable animation definition. You can then include it in a component's animation declaration.

## Define and use keyframes

~~~jsx
import styled, { keyframes } from "styled-components";

const fadeIn = keyframes`
  from {
    opacity: 0;
    transform: translateY(0.25rem);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
`;

const SavedNotice = styled.div`
  animation: ${fadeIn} 180ms ease-out both;
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  background: #dcfce7;
  color: #166534;
`;
~~~
 
keyframes returns a reusable animation reference that can be interpolated into a styled rule. The example fades and moves the notice a short distance. The both fill mode keeps the final animation styles applied after completion.
 
Use durations and distances that do not make simple tasks feel slow. Avoid animating large areas or constantly moving elements without a user need. Motion can help orient attention, but it can also distract or cause discomfort.
 
## Respect reduced-motion preferences
 
Browsers expose the prefers-reduced-motion media feature. Use it to reduce or remove nonessential movement:
 
~~~jsx
const AnimatedNotice = styled.div`
  animation: ${fadeIn} 180ms ease-out both;

  @media (prefers-reduced-motion: reduce) {
    animation: none;
  }
`;
~~~
 
For a subtle opacity transition, the same preference can reduce duration:
 
~~~css
@media (prefers-reduced-motion: reduce) {
  .moving-element {
    transition-duration: 0.01ms;
  }
}
~~~
 
Check reduced-motion behavior in the browser's accessibility settings or developer tools. Do not rely on the user to find a hidden app toggle before honoring the system preference.
 
## Animation versus transition
 
A transition interpolates a property when its value changes, such as a button background on hover. A keyframes animation defines named stages, such as a short entrance or loading pulse. Use the simplest mechanism that communicates the state. Neither should be the only indicator that something happened.
 
## Avoid animation for essential content
 
Do not hide important content until an animation finishes. A user may have reduced motion, a slower device, or an interrupted render. The content should remain understandable even if the animation is disabled. Avoid flashing content and rapid repeated movement.
 
## Exercises
 
### Exercise 1: Identify the reusable definition
 
Which helper creates the fade animation in the example?
 
**Answer:** keyframes creates the animation reference, which is inserted into the component's animation declaration.
 
### Exercise 2: Honor reduced motion
 
What should the notice do when the user requests reduced motion?
 
**Answer:** Remove or substantially reduce the nonessential entrance movement while keeping the notice visible and understandable.
 
### Exercise 3: Choose a transition or keyframes
 
A button background changes while the pointer moves over it. Which mechanism is usually simpler?
 
**Answer:** A CSS transition on the background or color property is usually simpler because the change occurs between two states.
 
### Exercise 4: Content safety
 
Should an important success message be invisible until its fade animation reaches the end?
 
**Answer:** No. The message should be present and readable even if animation is disabled or interrupted. Motion is decorative feedback, not a requirement for understanding.
 
## Challenge: Animate a toast responsibly
 
Create a short toast entrance animation that fades in and rises slightly. Disable it for reduced-motion users and make sure the toast text is visible without animation.
 
**One possible solution:**
 
~~~jsx
const enter = keyframes`
  from {
    opacity: 0;
    transform: translateY(0.25rem);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
`;

const Toast = styled.div`
  animation: ${enter} 160ms ease-out both;
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  background: #0f172a;
  color: white;

  @media (prefers-reduced-motion: reduce) {
    animation: none;
  }
`;

<Toast role="status">Your changes were saved.</Toast>
~~~
 
The status message remains in the DOM regardless of motion preference. If toast announcements disappear automatically, also consider whether users have enough time to read them and whether dismissal controls are needed.
 
## Key takeaways
 
- keyframes defines a reusable CSS animation.
- Use animation for a clear communication purpose and keep it brief.
- Respect prefers-reduced-motion for nonessential motion.
- Keep essential information visible even when animation is disabled.
- Use transitions for simple changes between states.
 
## References
 
- [Styled Components: Animations](https://styled-components.com/docs/basics#animations)
- [MDN: @keyframes](https://developer.mozilla.org/docs/Web/CSS/@keyframes)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/docs/Web/CSS/@media/prefers-reduced-motion)
- [WAI: Animation from interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html)