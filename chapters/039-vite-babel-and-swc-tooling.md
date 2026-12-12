# 039 — Vite, Babel, and SWC tooling

`styled-components` generates class names and style rules while your React components render. A build-time transform can add stable component identifiers, readable class names in development, and metadata that helps server rendering and debugging. This chapter explains where that transform fits when a project uses Vite, Babel, or SWC.

> **Keep the tools separate:** Vite is a development server and bundler. Babel and SWC are JavaScript transforms. A Vite project may use esbuild or another transform for much of its pipeline, and a Next.js project commonly uses the Next compiler (SWC). Do not add a second transform until you know which tool owns your build.

## 1. What the styled-components transform does

A build transform recognizes styled-components declarations and can attach information such as component identifiers, display names, and source metadata. This helps with readable development output, debugging, and consistent server/client rendering. It does not replace the styled-components runtime; components still use the library at runtime.

Basic source:

```tsx
import styled from 'styled-components';

export const PrimaryAction = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.75rem 1rem;
  background: #1d4ed8;
  color: white;
`;
```

Without a transform, this can still work. With appropriate compiler support, the generated code can contain more useful development identifiers and stable metadata. Exact output depends on the compiler, plugin, and version.

## 2. Babel projects

For a Babel pipeline, the official plugin is `babel-plugin-styled-components`. Install it as a development dependency with the package manager used by the project, then configure Babel:

```json
{
  "plugins": [
    ["babel-plugin-styled-components", {
      "displayName": true,
      "fileName": true,
      "ssr": true
    }]
  ]
}
```

Use the option names and supported defaults for your installed plugin version. In many Babel setups `ssr` and readable identifiers are already default behavior; explicit configuration documents intent. Avoid copying configuration fields from old tutorials without checking current plugin documentation.

A plugin should be configured in the Babel config that actually runs for your app. Monorepos often have root and package-level configs; confirm which one applies to the source files.

## 3. Vite projects

Vite projects usually do not use Babel automatically. The official `@vitejs/plugin-react` supports Babel configuration through its `babel` option. One common setup is:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [
          ['babel-plugin-styled-components', {
            displayName: true,
            ssr: true,
          }],
        ],
      },
    }),
  ],
});
```

Check the official Vite React plugin documentation for how Babel settings affect development and production transforms in the version you use. A project configured with the SWC-based React plugin has a different set of options. Do not combine `@vitejs/plugin-react` and `@vitejs/plugin-react-swc` for the same React application unless the tool docs explicitly require a specialized setup.

If your Vite application is client-only, server-rendering options may have little effect today, but they can matter if you add SSR or a framework layer later. The display-name transform can still help debugging.

## 4. Next.js and SWC

Next.js exposes a compiler option for styled-components. In a Next project, prefer the supported framework configuration over manually introducing Babel just to transform styled-components:

```js
// next.config.js
const nextConfig = {
  compiler: {
    styledComponents: true,
  },
};

module.exports = nextConfig;
```

For App Router server rendering, this compiler option complements the style registry covered in Chapter 037; it does not replace the registry. A transform handles source metadata, while the registry collects and inserts server-rendered CSS.

If a project already has a custom Babel configuration, Next.js may change which compiler pipeline is used. Read the current Next.js compiler documentation before adding Babel; custom configuration can disable or alter compiler behavior.

## 5. Choose one owner for the transform

A useful decision path:

1. Identify the build system (Next.js, Vite, or a custom bundler).
2. Identify the active source transform (Next compiler, Babel, SWC, or another tool).
3. Use the integration officially supported by that build system.
4. Add the styled-components transform in that one path.
5. Confirm development and production outputs rather than stacking multiple plugins.

Two transforms can create duplicate work, confusing source maps, or different server and client identifiers. More configuration is not automatically better.

## 6. Debugging transform issues

### Display names are missing

Check the active config file and whether the plugin runs on the component source. Inspect the built output or development class names. If using Vite, verify the selected React plugin supports the configured Babel options.

### Server and browser render different class names

Check that server and client use compatible styled-components versions and equivalent transform options. Make sure the bundler does not transform the same source twice with inconsistent settings. For SSR, confirm the framework integration too.

### Config change appears to do nothing

Restart the dev server after changing compiler configuration. Clear only the relevant build cache if the tool docs recommend it. Verify you edited the config file used by the active package, not an unused root config.

### Custom Babel config breaks the framework

Frameworks such as Next.js have compiler assumptions. Compare your config to the framework documentation and remove redundant Babel customizations before adding more plugins.

## 7. Exercises with answers

### Exercise 1: Choose the transform

A project uses `next.config.js`, Next.js, and no custom Babel config. Which path should you start with?

**Answer:** Enable the supported `compiler.styledComponents` option in the active Next.js config. Do not add Babel solely for this feature.

### Exercise 2: Find the active Vite transform

A Vite app uses `@vitejs/plugin-react-swc`. Where should you place Babel plugin settings?

**Answer:** Do not paste the Babel configuration from `@vitejs/plugin-react` blindly. Check the SWC plugin's current support for styled-components transforms; use its documented integration or switch plugins intentionally if Babel is required.

### Exercise 3: Diagnose duplicate output

Readable names appear in development, but production SSR class names differ. Name two checks.

**Answer:** Confirm server/client builds use compatible styled-components versions and matching transform options; inspect whether source is transformed twice or by different pipelines. Also verify the SSR registry/framework setup.

### Exercise 4: Separate responsibilities

Does enabling the Next.js compiler option collect CSS during App Router streaming?

**Answer:** No. The compiler transform adds build-time metadata. A style registry with `useServerInsertedHTML` handles collecting and inserting generated styles during server rendering.

## 8. Challenge: document the compiler path

For a small React app, write down the exact config file, framework/plugin, transformer, and styled-components transform used. Then make a production build and inspect one styled component's generated code or class name. Confirm no second styled-components transform is active.

**Example answer:** “Vite uses `@vitejs/plugin-react`; that plugin applies the Babel styled-components plugin from `vite.config.ts`. There is no separate Babel config and no SWC React plugin. `npm run build` succeeds, and the built component has a stable generated component identifier.” Your setup may differ; the key is that the path is explicit and tested.

## Key takeaways

- Build transforms add identifiers and metadata; runtime styling still comes from styled-components.
- Configure the transform in the pipeline that actually builds your source.
- Use framework-native integration when available, especially Next.js compiler support.
- Do not layer Babel and SWC plugins without a documented reason.
- Verify production and SSR behavior separately from a successful dev server.

## References

- [styled-components: Tooling](https://styled-components.com/docs/tooling)
- [Babel plugin for styled-components](https://styled-components.com/docs/tooling#babel-plugin)
- [Next.js compiler: styled-components](https://nextjs.org/docs/architecture/nextjs-compiler#styled-components)
- [Vite: React plugin](https://github.com/vitejs/vite-plugin-react)
- [Vite: React SWC plugin](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react-swc)
