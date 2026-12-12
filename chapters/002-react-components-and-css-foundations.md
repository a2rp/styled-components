# Chapter 002: React Components and CSS Foundations

styled-components creates React components that carry CSS rules. To understand what it adds, first separate the two things it connects: React decides what elements exist, while CSS describes how those elements look and respond to layout conditions.

## React components produce a tree

A React component is a function that returns a description of interface elements. JSX is the familiar syntax used to write that description:

~~~jsx
function Greeting() {
  return <h1>Hello, reader</h1>;
}
~~~

The browser ultimately receives HTML elements such as h1, button, and article. Components can nest other components:

~~~jsx
function ReadingCard() {
  return (
    <article>
      <h2>CSS Foundations</h2>
      <p>A short introduction to styling.</p>
      <button type="button">Save</button>
    </article>
  );
}
~~~

This component creates a semantic article with a heading, paragraph, and button. Semantic elements communicate purpose to browsers, assistive technology, and other developers. Use a button for an action and an anchor for navigation; visual similarity is not a reason to choose the wrong element.

### Props make a component reusable

Props are values a parent passes into a child component. A component can use them to show different content:

~~~jsx
function ReadingCard({ title, summary }) {
  return (
    <article>
      <h2>{title}</h2>
      <p>{summary}</p>
    </article>
  );
}

function Page() {
  return (
    <ReadingCard
      title="CSS Foundations"
      summary="Learn selectors, layout, and the cascade."
    />
  );
}
~~~

Props are inputs. They do not automatically become CSS. Later, styled-components lets a style rule read selected props to choose a color, spacing, or variant.

## How ordinary CSS reaches elements

CSS rules match elements through selectors. A class selector begins with a period:

~~~css
.reading-card {
  padding: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
}
~~~

Apply the class in JSX through the className attribute:

~~~jsx
<article className="reading-card">
  <h2>CSS Foundations</h2>
</article>
~~~

React uses className because class is a JavaScript keyword. The browser receives a regular class attribute. A reusable class can be used on several matching elements; a React component can instead wrap markup and behavior behind a named interface.

An element can have multiple classes:

~~~jsx
<button className="button button--primary" type="button">
  Save
</button>
~~~

Here, button can contain shared declarations and button--primary can add a variant. This is a simple pattern that works well in many projects. CSS-in-JS offers another organization model; it does not change how the browser interprets CSS.

## The cascade: why a declaration wins

More than one CSS rule can match the same element. The browser chooses the result using the cascade: origin and importance, cascade layers, specificity, and source order all matter. For a beginner, remember two practical rules:

1. A more specific selector can override a less specific selector.
2. When otherwise equal rules match, a later rule can win.

For example:

~~~css
button {
  color: black;
}

.button--primary {
  color: white;
}
~~~

The class selector has higher specificity than the element selector, so the primary button text is white. Avoid solving every conflict by making selectors longer or adding important flags. First find the competing declaration and decide which component should own the rule.

## Layout and box sizing

CSS properties affect the box the browser lays out. Padding is space inside a box; margin is space outside it; border sits between them. The default content-box sizing makes declared width apply to content only, which surprises beginners when padding is added.

A common baseline is:

~~~css
*, *::before, *::after {
  box-sizing: border-box;
}
~~~

With border-box, a declared width includes padding and border. This makes sizing easier to reason about, though a project should establish its own deliberate global baseline.

For a row of cards, modern layout tools are usually clearer than floats:

~~~css
.card-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
~~~

That rule lets the browser fit as many cards as the available width allows while keeping each card at least 16rem wide when possible.

## States and responsive conditions

Pseudo-classes select an element state. Use focus-visible so keyboard users can locate an interactive control:

~~~css
.button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
~~~

A media query can adapt the layout at a viewport width:

~~~css
@media (max-width: 40rem) {
  .card-list {
    grid-template-columns: 1fr;
  }
}
~~~

Later chapters put these same CSS rules inside styled component definitions. The selector behavior, cascade, media query, and browser layout stay familiar.

## Exercises

### Exercise 1: Pick a semantic element

You need an interface control that sends a form. Should it be an anchor, a div, or a button?

**Answer:** Use a button with type submit inside the form. It already supports keyboard activation and button semantics. An anchor navigates to a location; a div has no built-in action semantics.

### Exercise 2: Explain className

Why does JSX use className instead of class?

**Answer:** JSX attributes are represented in JavaScript, where class is a language keyword. React uses className and renders it as the HTML class attribute.

### Exercise 3: Predict cascade behavior

The browser matches button { color: black } and .warning { color: darkred } against a button with class warning. Which color wins?

**Answer:** darkred wins because the class selector has greater specificity than the element selector, assuming no competing important declarations or cascade-layer rules change the result.

### Exercise 4: Diagnose box width

A box is set to width 200px and padding 20px on both sides under the default content-box model. Approximately how wide is its border-box before adding borders?

**Answer:** 240px: 200px of content plus 20px on each side. With border-box, the total declared width would be 200px.

## Challenge: Build a semantic card list

Create a component that renders three reading cards in a responsive grid. Each card needs a heading, short summary, and a save button. Use a class for the grid and a class for each card. Make the button keyboard focus visible.

**One possible solution:**

~~~jsx
const articles = [
  { id: "css", title: "CSS Foundations", summary: "Selectors and layout." },
  { id: "react", title: "React Components", summary: "Reusable interface pieces." },
  { id: "themes", title: "Color Themes", summary: "Tokens and contrast." },
];

function ReadingList() {
  return (
    <div className="card-list">
      {articles.map((article) => (
        <article className="reading-card" key={article.id}>
          <h2>{article.title}</h2>
          <p>{article.summary}</p>
          <button type="button" className="save-button">
            Save {article.title}
          </button>
        </article>
      ))}
    </div>
  );
}
~~~

~~~css
.card-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}

.reading-card {
  padding: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
}

.save-button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
~~~

The key on each mapped card gives React a stable identity for list updates. The article and button elements express their actual purposes, and the CSS is independent of the content values.

## Key takeaways

- React describes the element tree; CSS styles the rendered elements.
- Props pass data into components and can later drive selected visual variants.
- className maps to the HTML class attribute.
- Specificity and source order explain many unexpected style results.
- Semantic HTML, layout, focus states, and responsive rules still matter when CSS is written inside JavaScript.

## References

- [React: Your First Component](https://react.dev/learn/your-first-component)
- [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [MDN: CSS selectors](https://developer.mozilla.org/docs/Web/CSS/CSS_selectors)
- [MDN: Introduction to the CSS cascade](https://developer.mozilla.org/docs/Web/CSS/Cascade)
- [Styled Components: The Basics](https://styled-components.com/docs/basics)
