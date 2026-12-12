# Chapter 030: Cascade, Specificity, and Debugging Styles

When a styled component does not look right, the cause is usually in the browser's CSS cascade, not in React. Several rules can match the same element. The browser considers cascade origin, importance, layers, specificity, and order to determine the final value.

## Read the winning declaration
 
Suppose the application has:
 
~~~css
body.page button {
  padding: 1.5rem;
}
~~~
 
And the component declares:
 
~~~jsx
const Button = styled.button`
  padding: 0.65rem 1rem;
`;
~~~
 
The global selector has an element plus class plus element, while the generated styled selector is typically class-based. The global rule may be more specific and win. The generated name does not make a rule more powerful than every selector.
 
## Use browser developer tools
 
Inspect the element, then:
 
1. Find the property that looks wrong in the Styles panel.
2. See which declarations are crossed out and which one wins.
3. Open the source location of the winning declaration.
4. Compare selector specificity and cascade layer.
5. Check computed styles to see the final value after variables and inheritance.
6. Fix the rule at the correct ownership boundary.
 
This is faster and safer than repeatedly adding selectors until the page looks right.
 
## Make style ownership clear
 
If the page shell owns button spacing, decide whether a global rule is appropriate. If each Button component owns its own padding, remove the page-wide override or make it specific to a layout that intentionally modifies buttons. Avoid having multiple files compete to define the same component property.
 
Cascade layers can organize large stylesheets, but layers add another precedence dimension. If the project uses them, understand layer order and how injected styles participate. Do not assume later source order always wins when specificity or layers differ.
 
## Specificity helpers are a last resort
 
styled-components supports patterns that increase a component selector's specificity, such as repeating the component selector with &&. This can help when integrating with a known host stylesheet, but it makes the rule more difficult to override later. Prefer reducing the conflicting global selector or using a documented namespace boundary when feasible.
 
Avoid scattering important declarations. An important flag can prevent normal declarations from overriding a property and often shifts the problem elsewhere. Use it only when integrating with a system that explicitly requires it and document why.
 
## Inheritance and custom properties
 
A child may receive a value through inheritance even when no local rule sets it. Text color and font properties commonly inherit. CSS custom properties also cascade from ancestors. If a component unexpectedly has a value, inspect inherited styles and variable definitions, not only its own class.
 
## Exercises
 
### Exercise 1: Why did the global rule win?
 
A selector body.page button overrides a styled button's padding. What is a likely reason?
 
**Answer:** The global selector has higher specificity than the generated class selector, assuming no cascade-layer or importance rule changes the order.
 
### Exercise 2: Find the source
 
What should you inspect before adding a more specific selector?
 
**Answer:** Inspect the matched rules and computed styles in browser developer tools, identify the winning rule, and decide which component or stylesheet should own the property.
 
### Exercise 3: Important flag
 
Why is adding !important to every styled rule a poor fix?
 
**Answer:** It makes intentional overrides harder and spreads precedence problems. The original ownership or specificity conflict remains unresolved.
 
### Exercise 4: Inherited value
 
A text component is blue but has no color declaration in its own style. What should you check?
 
**Answer:** Check inherited color from ancestors, matching global rules, and custom properties used by those rules.
 
## Challenge: Debug a conflicting button
 
A site-wide rule sets every button's padding to 24px, while your design-system Button expects 10px. Describe the steps to fix it and one acceptable temporary workaround.
 
**Sample solution:**
 
First inspect the element and identify the global selector as the winner. Remove or scope the global rule if it was not intended for design-system buttons. If the rule belongs to a host page that cannot be changed, a narrowly scoped specificity increase or documented namespace may be a temporary integration workaround. Do not add a global important flag to every button.
 
## Key takeaways
 
- CSS cascade rules still apply to styled-components.
- Generated class names do not guarantee higher specificity.
- Use developer tools to identify the actual winning rule.
- Fix the source of a conflict and keep style ownership clear.
- Avoid unnecessary specificity escalation and important declarations.
 
## References
 
- [MDN: CSS cascade](https://developer.mozilla.org/docs/Web/CSS/Cascade)
- [MDN: Specificity](https://developer.mozilla.org/docs/Web/CSS/Specificity)
- [Styled Components: Existing CSS](https://styled-components.com/docs/advanced#existing-css)
- [Chrome DevTools: Inspect CSS](https://developer.chrome.com/docs/devtools/css/)