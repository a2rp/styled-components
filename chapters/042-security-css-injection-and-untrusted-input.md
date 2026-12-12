# 042 — Security: CSS injection and untrusted input

CSS is executable presentation logic interpreted by the browser. Dynamic CSS values often come from props, user preferences, API data, or a content management system. Treat those values as data that must be validated, not as trusted CSS source.

This chapter focuses on practical safety in styled-components: constrain values, prefer finite variants, distinguish HTML escaping from CSS validation, and avoid embedding untrusted text into raw CSS.

## 1. Safe-looking interpolation can still be risky

A styled interpolation inserts a value into a CSS declaration:

```tsx
const UserColorText = styled.span<{ $color: string }>`
  color: ${props => props.$color};
`;
```

If `$color` is completely controlled by your application and validated, this may be fine. If it contains arbitrary external input, the value could be malformed, unexpected, or abused in ways that depend on CSS parsing and browser behavior. A style attribute or CSS rule is not automatically made safe just because React escaped HTML text elsewhere.

Do not pass user-supplied strings as CSS fragments:

```tsx
// Dangerous design: untrusted input is treated as complete CSS source.
const Unsafe = styled.div<{ $rules: string }>`
  ${props => props.$rules}
`;
```

Instead, write the CSS structure yourself and accept only narrow, validated values.

## 2. Prefer finite variants

If a control can be one of three known tones, model exactly those values:

```tsx
type Tone = 'info' | 'success' | 'warning';

const Notice = styled.aside`
  border-inline-start: 4px solid #2563eb;
  background: #eff6ff;
  &[data-tone='success'] { border-color: #15803d; background: #f0fdf4; }
  &[data-tone='warning'] { border-color: #b45309; background: #fffbeb; }
`;

function SafeNotice({ tone, children }: {
  tone: Tone;
  children: React.ReactNode;
}) {
  return <Notice data-tone={tone}>{children}</Notice>;
}
```

TypeScript checks code that compiles in your project, but values can still arrive from JSON, JavaScript, or a network response. Validate at runtime too:

```ts
const allowedTones = new Set<Tone>(['info', 'success', 'warning']);

function parseTone(value: unknown): Tone {
  return typeof value === 'string' && allowedTones.has(value as Tone)
    ? value as Tone
    : 'info';
}
```

Finite variants keep CSS predictable and prevent uncontrolled style combinations.

## 3. Validate numeric values and use CSS custom properties

For a user-controlled progress value, parse and clamp it before it reaches CSS:

```tsx
function parsePercent(value: unknown): number {
  const number = typeof value === 'number' ? value : Number(value);
  if (!Number.isFinite(number)) return 0;
  return Math.max(0, Math.min(number, 100));
}

const ProgressBar = styled.div`
  width: var(--progress, 0%);
  height: 0.5rem;
  background: #2563eb;
`;

function Progress({ value }: { value: unknown }) {
  const percent = parsePercent(value);
  return <ProgressBar style={{ '--progress': `${percent}%` } as React.CSSProperties} />;
}
```

The CSS structure is fixed, and the validated number controls only one numeric percentage. Do not accept a string such as `"40%; background-image: ..."` as a ready-to-use CSS declaration.

For colors, use a strict parser or allowlist. A simple product UI might accept only known tokens:

```ts
const colorTokens = {
  blue: '#2563eb',
  green: '#15803d',
  amber: '#b45309',
} as const;

type ColorToken = keyof typeof colorTokens;

function parseColorToken(value: unknown): ColorToken {
  return typeof value === 'string' && value in colorTokens
    ? value as ColorToken
    : 'blue';
}
```

Then choose a finite variant or CSS custom property using the trusted map value.

## 4. Keep content as text, not CSS

When displaying user-provided words, render them as ordinary React text:

```tsx
function UserLabel({ label }: { label: string }) {
  return <span>{label}</span>;
}
```

React escapes text in normal rendering. Do not move that text into a `content` CSS property, raw HTML, a selector, or a full CSS string. Each destination has different parsing rules and security properties.

Avoid using `dangerouslySetInnerHTML` with user content. If a product must accept authored HTML, use a well-maintained HTML sanitizer appropriate to that context and still avoid treating it as CSS.

## 5. URLs and images

Do not create `background-image: url(${input})` from arbitrary input. A URL can reference unexpected schemes, internal resources, or tracking endpoints. Prefer an `<img>` or framework image component with a URL policy. If CSS backgrounds are necessary, parse the URL, require an expected protocol and host, and encode or validate it with a purpose-built allowlist.

```ts
function safeImageUrl(value: string): string | undefined {
  try {
    const url = new URL(value);
    if (url.protocol !== 'https:') return undefined;
    if (!['images.example.com', 'cdn.example.com'].includes(url.hostname)) return undefined;
    return url.toString();
  } catch {
    return undefined;
  }
}
```

A host allowlist should match your product's actual requirements. This example is not a universal URL sanitizer.

## 6. Transient props and DOM output

A styling-only prop should not accidentally become an HTML attribute. Prefix internal style props with `$`:

```tsx
const Pill = styled.span<{ $muted?: boolean }>`
  opacity: ${props => props.$muted ? 0.65 : 1};
`;
```

Transient props help keep output clean. They do not validate the value itself. Security still depends on how interpolations use the data.

## 7. Content Security Policy and style injection

styled-components injects style tags at runtime. A strict Content Security Policy may require a nonce on generated tags. Follow the library and framework's documented nonce support for your exact version and SSR integration. Do not disable CSP or broadly allow unsafe inline styles as a shortcut without a security review.

Also avoid interpolating secrets into generated CSS: CSS can be visible in the DOM, source maps, cached responses, and browser developer tools. Styles are public output.

## 8. Exercises with answers

### Exercise 1: Spot the dangerous input

An API returns a string called `css`, and the application inserts it directly inside a template literal. What is the core problem?

**Answer:** External text is being treated as CSS source. Keep CSS structure in code and convert external data to validated, narrowly-scoped values.

### Exercise 2: Validate a variant

A server response may say `"success"`, `"warning"`, or something unexpected. Is a TypeScript union enough?

**Answer:** No. Type declarations are not runtime validation. Parse the incoming value against an allowlist and use a safe default for unknown data.

### Exercise 3: Clamp a number

A progress control receives `135`. What should be rendered?

**Answer:** Clamp it to 100 before adding the percentage to the CSS custom property. Also handle `NaN`, infinity, and nonnumeric values with a safe default.

### Exercise 4: Text versus style

A user enters `"Hello"`. Where should it go?

**Answer:** Render it as normal React text. Do not place arbitrary text into a CSS rule or raw HTML.

## 9. Challenge: review a dynamic-theme feature

Review a feature that accepts a custom color, image URL, and progress value. For each input, document its source, allowed format, runtime validation, fallback, and output location. Replace arbitrary CSS strings with finite tokens or validated CSS variables.

**Example solution:** Use a token allowlist for color, an HTTPS host allowlist for images, and a finite numeric progress value clamped from 0 to 100. Render the label as React text. Add tests for invalid values such as an unknown color, `javascript:` URL, malformed URL, negative progress, and an infinite number.

## Key takeaways

- Keep CSS structure trusted and validate data before interpolation.
- Prefer finite variants and allowlists for user-selectable styling.
- Clamp numeric CSS values and validate URL schemes/hosts.
- React text escaping is not a general CSS or HTML sanitizer.
- Generated styles are visible output; never place secrets in them.

## References

- [styled-components: Security](https://styled-components.com/docs/advanced#security)
- [React: `dangerouslySetInnerHTML`](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
- [OWASP: Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
