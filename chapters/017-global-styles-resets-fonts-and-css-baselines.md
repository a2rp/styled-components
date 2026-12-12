# Chapter 017: Global Styles, Resets, Fonts, and CSS Baselines

Most styled-components are local to one component. Some rules intentionally apply across the whole document: box sizing, body margin, font defaults, and global focus or page background rules. createGlobalStyle is designed for these document-wide styles.

## Create a global baseline

~~~jsx
import { createGlobalStyle } from "styled-components";

const GlobalStyle = createGlobalStyle`
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }

  html {
    color-scheme: light;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
  }

  body {
    margin: 0;
    min-width: 320px;
    background: #f8fafc;
    color: #0f172a;
  }

  button,
  input,
  textarea,
  select {
    font: inherit;
  }
`;
~~~
 
Render the global style once near the root of the application:
 
~~~jsx
function App() {
  return (
    <>
      <GlobalStyle />
      <ReadingPage />
    </>
  );
}
~~~
 
It renders no wrapper element; it injects global rules. Place it in the application tree where it is mounted consistently. Do not render several competing resets in different page components.
 
## Keep global rules small
 
Global styles are powerful because they affect every matching element. Keep the baseline predictable and limited:
 
- Normalize a small set of browser defaults if the application needs it.
- Define document typography and page colors.
- Establish box sizing.
- Set default font inheritance on form controls.
- Keep component-specific layout and variants inside their owning components.
 
A global rule that targets every button can unintentionally alter buttons from third-party packages. Scope broad rules to an app root or prefer component styles where practical. Global styles do not create complete isolation from the rest of the page.
 
## Fonts and font loading
 
Choose a system font stack for a fast fallback or load a project font using the site's existing asset pipeline. If using @font-face, provide the correct URL, format, and font-weight range, and ensure the license permits the use. Avoid putting a network @import inside createGlobalStyle; load stylesheets through the application or document in the supported way for your framework.
 
~~~css
@font-face {
  font-family: "Reading Sans";
  src: url("/fonts/reading-sans.woff2") format("woff2");
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
}
~~~
 
A font fallback should be available if the custom font fails to load. font-display swap allows fallback text to appear while the custom font is loading, though exact font loading strategy depends on the project and assets.
 
## Reset versus normalize
 
A reset removes or standardizes browser defaults. A normalize stylesheet aims to make defaults more consistent. Neither is required in every app. Understand what a reset changes before adding it: removing list markers or button defaults without restoring the needed affordance can reduce usability.
 
The box-sizing rule in the example is a common baseline because it makes width calculations easier. It does not remove semantic styles or solve every cross-browser difference.
 
## Exercises
 
### Exercise 1: Global or local?
 
Should the app-wide body margin reset go in a per-card component?
 
**Answer:** No. It applies to the document body and belongs in a global baseline or existing global stylesheet.
 
### Exercise 2: Avoid duplicate injection
 
Why should GlobalStyle usually be rendered once near the app root?
 
**Answer:** Global rules affect the whole document. Repeated or conditional copies can add confusion, duplicate rule injection, or conflicting baselines.
 
### Exercise 3: Third-party button issue
 
A global button selector changes a vendor dialog's button unexpectedly. Suggest a safer direction.
 
**Answer:** Reduce the global rule's scope, target an app root, or move the style into the app's own button component. Do not assume global CSS is isolated by styled-components.
 
### Exercise 4: Font fallback
 
Why should the font-family declaration list fallback fonts?
 
**Answer:** The custom font may not load because of a network, URL, or format problem. A fallback keeps the text readable and the layout usable.
 
## Challenge: Make a minimal application baseline
 
Create a GlobalStyle with box sizing, zero body margin, a readable system font, a page background, and inherited fonts for form controls. Render it once at the app root.
 
**One possible solution:**
 
~~~jsx
const GlobalStyle = createGlobalStyle`
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
    background: #f8fafc;
    color: #0f172a;
  }

  button,
  input,
  textarea,
  select {
    font: inherit;
  }
`;

function App() {
  return (
    <>
      <GlobalStyle />
      <MainContent />
    </>
  );
}
~~~
 
Review the baseline with the actual app and its third-party components. Add only rules the application needs.
 
## Key takeaways
 
- Use createGlobalStyle for intentional document-level rules.
- Render a global baseline once near the application root.
- Keep broad selectors small and consider third-party components.
- Choose reset behavior deliberately; browser defaults can be useful.
- Load fonts through the app's supported asset pipeline and provide fallbacks.
 
## References
 
- [Styled Components: createGlobalStyle](https://styled-components.com/docs/api#createglobalstyle)
- [Styled Components: Existing CSS](https://styled-components.com/docs/advanced#existing-css)
- [MDN: @font-face](https://developer.mozilla.org/docs/Web/CSS/@font-face)
- [MDN: box-sizing](https://developer.mozilla.org/docs/Web/CSS/box-sizing)