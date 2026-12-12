# 047 — Troubleshooting hydration and style flicker

A page can look correct after client-side navigation but flash unstyled on a hard reload. It can also render one class on the server and another in the browser, producing hydration warnings. These problems are easier to fix when you distinguish missing CSS, late CSS, and genuinely different markup.

## 1. What hydration is comparing

With server rendering, the framework sends HTML and CSS before React runs in the browser. React then hydrates that markup, attaching client behavior and reconciling the initial render. For the first render, server and client must agree on the component tree and the values that affect its markup and styles.

Common symptom categories:

- **FOUC (flash of unstyled content):** HTML appears before its CSS is present or applied.
- **Hydration mismatch:** server HTML differs from the browser's initial render.
- **Class mismatch:** the generated styled component class differs between server and browser.
- **Late style insertion:** CSS is added after the first paint, often due to a missing registry or boundary.
- **Duplicate style rules:** more than one runtime or transform injects overlapping CSS.

Identify which one you have before changing configuration.

## 2. Reproduce with the right test

Do not test only by clicking from a page that is already running. Use a hard refresh on the affected route and inspect the initial document:

1. Open the route directly in a new tab.
2. Use View Source or the Network panel to inspect the returned HTML and style tags.
3. Watch the page before and after JavaScript hydration.
4. Check the console for React hydration warnings and styled-components warnings.
5. Repeat against the production build, since dev and production transforms can differ.

If the initial HTML contains the content but no relevant styles, investigate SSR style collection. If the server HTML and client DOM differ, investigate nondeterministic rendering and build configuration.

## 3. Verify the framework integration

For Next.js App Router, check that the styled-components registry pattern matches the installed Next.js and styled-components versions. Ensure the registry wraps all relevant routes and that the compiler option is configured if the framework recommends it. Chapter 037 covers the App Router pattern.

For other frameworks or custom SSR, use the integration documented for that framework. A `ServerStyleSheet` must be scoped to a render/request and its style elements must be inserted into the response. Do not reuse one mutable sheet across requests.

Also check runtime and package duplication. If the server and browser load different styled-components copies, each may own separate style state. Chapter 048 covers this.

## 4. Make initial rendering deterministic

The first server and browser render should not depend on values that differ by environment or time. Common hazards:

```tsx
// Avoid generating a random style choice during initial render.
const color = Math.random() > 0.5 ? 'tomato' : 'royalblue';

// Avoid making server markup depend on a browser-only API.
const dark = window.matchMedia('(prefers-color-scheme: dark)').matches;
```

Use stable props, data, and CSS media queries when possible. Read browser-only preferences in an effect after hydration if they cannot be expressed in CSS. For generated IDs, use the framework/React mechanism designed to remain stable, rather than `Math.random()` in render.

The initial style should be the same on server and client. If a theme choice is persisted in `localStorage`, remember that the server cannot read it. A carefully designed CSS-first theme or framework-supported pre-hydration strategy may avoid a visible theme flash.

## 5. Check compiler transforms

Verify the styled-components transform is configured in the same way for server and browser builds. For Next.js, use the supported Next compiler setting. For a custom Babel or Vite app, make sure the plugin runs for the relevant source and not twice with inconsistent settings.

Inspect the lockfile and dependency tree to make sure the server and browser bundles resolve compatible versions. If a library bundles styled-components privately, class IDs and runtime state can diverge.

## 6. A structured debugging decision tree

**A. No styles in initial HTML?**

- Check the registry/provider boundary.
- Confirm style extraction/insertion executes after render and before/while HTML is sent.
- Confirm the styled component is rendered under the registry.
- Check whether a server component version needs a registry.

**B. Styles exist, but the first paint is wrong?**

- Inspect CSS specificity and load order.
- Check global styles and CSS variables.
- Look for a flash from client-only theme state.
- Verify font and asset loading separately from component CSS.

**C. Hydration warning or class changes?**

- Find dynamic values used during the initial render.
- Compare server/client transforms and package versions.
- Search for component definitions inside render functions.
- Check conditional trees based on `window`, time, random values, or locale.

**D. Styles duplicate or appear twice?**

- Check multiple styled-components instances.
- Check overlapping style registries or duplicate providers.
- Check if an app embeds the same runtime twice through a microfrontend or linked package.

## 7. Exercises with answers

### Exercise 1: Client navigation hides the bug

A route looks fine after clicking a link but flashes unstyled after direct URL entry. Where do you focus?

**Answer:** Server rendering and style insertion. Inspect the direct response and verify the route is under the framework's styled-components registry.

### Exercise 2: Local storage theme mismatch

The server renders a light page; the browser's first render reads a dark choice from localStorage and renders dark markup. Why can this mismatch?

**Answer:** The server cannot read localStorage, so the first server and client outputs differ. Use CSS-driven theme selection or a deliberate pre-hydration strategy that ensures the first DOM and styles agree.

### Exercise 3: Find the first diagnostic

The screen has a flash, but you have not looked at the HTML. What is the first useful inspection?

**Answer:** Inspect the server response and its style tags on a hard refresh. This separates absent server CSS from late client changes or ordinary specificity issues.

### Exercise 4: Stream-safe stylesheet

Why should a stylesheet not be stored in a global module variable in a concurrent server?

**Answer:** Concurrent requests could share and mutate the same stylesheet, leaking rules across users or clearing styles at the wrong time. Scope it to the request/registry instance.

## 8. Challenge: write a regression test plan

For a route that has flickered in production, create a test plan covering direct load, server HTML, hydration console output, CSS presence, production build, and a second simultaneous request. Record the expected observation for each step before changing code.

**Example acceptance checks:** “The response contains the card's generated style tag; a hard refresh shows no unstyled frame; hydration produces no mismatch warning; two requests have isolated markup; and the production bundle uses the configured transform.” Add an automated browser test for the visible route and keep the server-output inspection as a targeted SSR test.

## Key takeaways

- Separate missing server CSS, late CSS, hydration differences, and duplicate runtime state.
- Reproduce with a direct hard refresh and production build.
- Keep the first server and browser renders deterministic.
- Scope SSR stylesheet state to each request or registry instance.
- Verify framework integration and package resolution before tweaking CSS.

## References

- [styled-components FAQ: SSR flicker](https://styled-components.com/docs/faqs#how-do-i-fix-flickering-text-after-server-side-rendering)
- [styled-components: Server-side rendering](https://styled-components.com/docs/advanced#server-side-rendering)
- [Next.js: CSS-in-JS integration](https://nextjs.org/docs/app/guides/css-in-js)
- [React: Hydration errors](https://react.dev/reference/react-dom/client/hydrateRoot#caveats)
