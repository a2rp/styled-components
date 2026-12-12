# Chapter 036: Streaming Rendering and React Integration

Streaming server-side rendering sends HTML in chunks instead of waiting for the entire page to finish. React 18 introduced renderToPipeableStream for Node.js streams. styled-components documents integration with ServerStyleSheet for this approach in v6.2 and later.

Use a framework's own integration when it provides one. Streaming has response lifecycle, error, timeout, and cancellation requirements that a small example cannot fully replace.

## Basic Node stream shape

~~~tsx
import { renderToPipeableStream } from "react-dom/server";
import { ServerStyleSheet } from "styled-components";

function handleRequest(req, res) {
  const sheet = new ServerStyleSheet();
  let didError = false;

  const { pipe, abort } = renderToPipeableStream(
    sheet.collectStyles(<App />),
    {
      onShellReady() {
        res.statusCode = didError ? 500 : 200;
        res.setHeader("content-type", "text/html");
        pipe(res);
      },
      onShellError(error) {
        logRenderError(error);
        res.statusCode = 500;
        res.end("Unable to render this page.");
        sheet.seal();
      },
      onError(error) {
        didError = true;
        logRenderError(error);
      },
      onAllReady() {
        sheet.seal();
      },
    }
  );

  const timeout = setTimeout(() => abort(), 10_000);
  res.on("close", () => {
    clearTimeout(timeout);
    abort();
  });
}
~~~
 
This is a shape to study, not a drop-in server. Adapt error handling, headers, status codes, and cleanup to the framework. The official integration's lifecycle rules take precedence. Always create a sheet per request.
 
onShellReady means the initial shell can be sent. onAllReady means all content is ready. A page may choose to wait for all content for crawlers or send the shell earlier for a faster first response. This is an application decision.
 
## Send CSS with streamed markup
 
The styled-components integration collects style information while React renders. Follow the library's current streaming API and framework pattern so the styles needed for each chunk are included. Do not call getStyleTags before the render has produced the relevant styles and assume it includes future streamed content.
 
Legacy code using renderToNodeStream and interleaveWithNodeStream is a different API and is deprecated in React 18. For new React 18 Node streaming code, use renderToPipeableStream. Web-stream environments have different React server APIs and framework requirements.
 
## Hydrate on the client
 
The browser takes over a server-rendered tree with hydrateRoot:
 
~~~tsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(
  document.getElementById("root")!,
  <App />
);
~~~
 
The initial client tree should match the server output. Use the same version, compatible compiler setup, and initial theme and content. If the server renders a default theme and the browser changes it immediately from local storage, users may see a flash and React may report a mismatch.
 
## Errors, timeouts, and cancellation
 
A production streaming server should decide:
 
- Whether to send the shell when a nested boundary is still loading.
- How server errors affect HTTP status and logs.
- How to abort work when a client disconnects.
- What happens when a render does not complete before a deadline.
- When the style sheet is safe to seal for the selected API.
 
Do not reuse a sheet across requests. Do not leave timers or request listeners active after a response completes. Verify all cleanup paths with the framework's official examples.
 
## Exercises
 
### Exercise 1: Identify the stream callback
 
Which callback indicates that the shell can begin streaming?
 
**Answer:** onShellReady. onAllReady indicates the full render is ready.
 
### Exercise 2: Request isolation
 
Why does each handleRequest call create a fresh ServerStyleSheet?
 
**Answer:** Requests can run concurrently. A new local sheet prevents collected styles and lifecycle state from being shared between responses.
 
### Exercise 3: Handle a disconnect
 
What should the server consider when a client closes the connection during rendering?
 
**Answer:** Cancel or abort unnecessary render work, clear timers and listeners, and ensure request-scoped resources are cleaned up according to the API lifecycle.
 
### Exercise 4: Client theme mismatch
 
The server sends light theme markup, but the first browser render uses dark theme from localStorage. What risk does this create?
 
**Answer:** The user can see a flash and React can report a hydration mismatch. Make the initial server/client choice consistent or use a CSS-first strategy with a known selector.
 
## Challenge: Plan a streaming response
 
Write a checklist for adding streaming to an existing server-rendered styled-components page. Include headers, sheet lifecycle, cancellation, hydration, and testing.
 
**Sample solution:**
 
1. Use the framework's documented React streaming entry point and styled-components integration.
2. Create one sheet for the request and collect styles around the rendered tree.
3. Set the response content type and status at the correct shell callback.
4. Handle shell errors and log render errors without leaking sensitive information.
5. Abort work on disconnect or timeout and clean up timers and sheet resources.
6. Hydrate the same component tree on the client with the same initial state.
7. Test slow boundaries, errors, timeout, disconnect, CSS appearance, and hydration in a production-like build.
 
## Key takeaways
 
- React 18 Node streaming uses renderToPipeableStream.
- styled-components documents the ServerStyleSheet integration for v6.2+.
- Shell and all-ready callbacks represent different response choices.
- Handle errors, cancellation, timeouts, and per-request cleanup.
- Framework integrations should be followed instead of copying a generic snippet.
 
## References
 
- [Styled Components: Streaming rendering](https://styled-components.com/docs/advanced#streaming-rendering)
- [React: renderToPipeableStream](https://react.dev/reference/react-dom/server/renderToPipeableStream)
- [React: hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)