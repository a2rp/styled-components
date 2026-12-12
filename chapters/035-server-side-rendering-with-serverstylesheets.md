# Chapter 035: Server-Side Rendering with ServerStyleSheet

Server-side rendering (SSR) creates HTML on the server before sending it to the browser. styled-components must collect the CSS used by that render and include it with the HTML. Otherwise, users may see unstyled content before hydration or the browser may report style mismatches.

This chapter shows the general non-streaming React pattern. Frameworks often provide their own registry or integration; use that framework's current guide instead of adding this pattern blindly.

## Collect styles for one render

~~~tsx
import { renderToString } from "react-dom/server";
import { ServerStyleSheet } from "styled-components";
import App from "./App";

export function renderPage() {
  const sheet = new ServerStyleSheet();

  try {
    const html = renderToString(
      sheet.collectStyles(<App />)
    );
    const styleTags = sheet.getStyleTags();

    return { html, styleTags };
  } finally {
    sheet.seal();
  }
}
~~~
 
collectStyles wraps the React tree so the sheet can collect styled rules. getStyleTags returns style markup for the render. The server's HTML template must insert the returned styles in the document head and the html in the body. The exact template is owned by your server or framework.
 
Always create a new ServerStyleSheet for each request. A module-level singleton can mix styles between users or requests and is not safe for concurrent rendering. seal releases sheet resources after collection, including when rendering throws.
 
## Keep server and browser output consistent
 
Hydration attaches React behavior to existing server-rendered markup. The server and browser need compatible component identifiers and output. Use the documented Babel or SWC tooling for your build when required by the framework and library version. Keep source component definitions and build transforms consistent in server and client bundles.
 
If the browser's class output differs, inspect:
 
- Whether server and client used the same component tree and package version.
- Whether build plugins are configured for the relevant compiler.
- Whether code branches on window or other client-only state during the initial render.
- Whether theme values differ between server and browser.
- Whether multiple styled-components instances exist.
 
Do not silence a hydration warning before identifying why the markup differs.
 
## Handle render errors safely
 
If renderToString throws, the finally block still seals the sheet. Decide how the server handles the error response and ensure style collection state is not reused. Never serialize secrets or private data into the HTML just because it is being rendered on the server.
 
getStyleElement is an alternative that returns React elements rather than a string. Which method to use depends on how the framework constructs its document. Avoid inserting the same collected styles twice.
 
## SSR is different from streaming
 
renderToString completes the whole render before returning. Streaming APIs send parts of the HTML as they become available and have different lifecycle requirements. Chapter 036 covers streaming. Next.js, Remix-like frameworks, and other full-stack tools often manage some of this work for you.
 
## Exercises
 
### Exercise 1: Why collect styles?
 
What does ServerStyleSheet.collectStyles do?
 
**Answer:** It wraps the React tree so styled-components can collect the CSS rules used during that server render.
 
### Exercise 2: One sheet per request
 
Why not keep one ServerStyleSheet singleton for the entire server process?
 
**Answer:** Concurrent requests could share collection state or leak style results across renders. Create a new sheet for each request and seal it after use.
 
### Exercise 3: Hydration mismatch
 
The server and browser render different generated class names. Name two likely checks.
 
**Answer:** Check consistent compiler plugin configuration and package versions, then check whether server and client render different component trees or themes on the initial pass.
 
### Exercise 4: Finally cleanup
 
Why seal the sheet in finally rather than only after successful HTML generation?
 
**Answer:** finally runs whether rendering succeeds or throws, so sheet resources are cleaned up on both paths.
 
## Challenge: Design an SSR response function
 
Write pseudocode or TypeScript for one request that collects styles, renders HTML, returns both, and always seals the sheet. State how concurrent requests remain isolated.
 
**One possible solution:**
 
~~~tsx
function renderRequest() {
  const sheet = new ServerStyleSheet();

  try {
    const html = renderToString(sheet.collectStyles(<App />));
    const styles = sheet.getStyleTags();
    return makeDocument({ html, styles });
  } finally {
    sheet.seal();
  }
}
~~~
 
Each call creates a separate local sheet, so concurrent requests do not share collection state. The document template places style tags in the head and rendered app markup in the body. In a real framework, use its documented integration point and test the actual server response.
 
## Key takeaways
 
- SSR must collect and include styled-components CSS with the HTML.
- Use a new ServerStyleSheet for each render/request.
- Always seal the sheet in finally.
- Match server and client build configuration to avoid hydration differences.
- Framework integrations and streaming require their own documented setup.
 
## References
 
- [Styled Components: Server-side rendering](https://styled-components.com/docs/advanced#server-side-rendering)
- [Styled Components: Tooling and SSR](https://styled-components.com/docs/tooling)
- [React: renderToString](https://react.dev/reference/react-dom/server/renderToString)
- [React: hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)