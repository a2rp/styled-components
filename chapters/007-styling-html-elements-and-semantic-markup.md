# Chapter 007: Styling HTML Elements and Semantic Markup

styled-components can style built-in HTML elements directly. The element you choose still determines browser behavior and accessibility semantics. A styled button remains a button; styling does not turn an anchor into a button or make a div interactive.

## Choose the correct element first

Use a button for an action, such as saving a reading item. Use an anchor for navigation to another page or location. Use a heading for a title and a label associated with every form field. Start with meaning, then style the element.

~~~jsx
const SaveButton = styled.button`
  border: 0;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  background: #1d4ed8;
  color: white;
  font: inherit;
  cursor: pointer;
`;

const ArticleLink = styled.a`
  color: #1d4ed8;
  text-decoration-thickness: 0.08em;
  text-underline-offset: 0.15em;
`;
~~~

Render them with their normal HTML attributes:
 
~~~jsx
<SaveButton type="button">Save article</SaveButton>
<ArticleLink href="/articles/css">Read the CSS lesson</ArticleLink>
~~~
 
A button inside a form defaults to submit behavior. If it performs an action that should not submit the form, specify type button. An anchor should have a meaningful href; do not use href="#" as a substitute for an action.
 
## Form controls need labels and state
 
Styling an input does not provide its accessible name. Connect a label with the input id:
 
~~~jsx
const SearchInput = styled.input`
  width: 100%;
  border: 1px solid #64748b;
  border-radius: 0.4rem;
  padding: 0.65rem 0.75rem;
  color: #0f172a;
  font: inherit;
`;
 
function SearchForm() {
  return (
    <form>
      <label htmlFor="article-search">Search articles</label>
      <SearchInput id="article-search" type="search" />
      <button type="submit">Search</button>
    </form>
  );
}
~~~
 
React uses htmlFor for the HTML label for attribute. The input keeps native search behavior because it is still an input with type search. Native validation attributes such as required and maxLength can remain useful.
 
For a disabled control, use the real disabled attribute. Do not merely make it look gray:
 
~~~jsx
<SaveButton type="button" disabled>
  Saving…
</SaveButton>
~~~
 
The disabled state changes browser interaction and can affect focus behavior. Later variants should distinguish disabled from merely muted appearance.
 
## Lists and document structure
 
If a collection is a list, use ul or ol and li elements:
 
~~~jsx
const ArticleList = styled.ul`
  display: grid;
  gap: 0.75rem;
  list-style: none;
  margin: 0;
  padding: 0;
`;
 
function SavedArticles({ articles }) {
  return (
    <ArticleList>
      {articles.map((article) => (
        <li key={article.id}>
          <ArticleLink href={article.href}>{article.title}</ArticleLink>
        </li>
      ))}
    </ArticleList>
  );
}
~~~
 
The key helps React track each list item. The semantic list communicates grouping even if bullets are removed visually.
 
## Attributes and custom behavior
 
Built-in styled elements accept normal HTML attributes and event handlers:
 
~~~jsx
<SaveButton
  type="button"
  aria-pressed={isSaved}
  onClick={toggleSaved}
>
  {isSaved ? "Saved" : "Save"}
</SaveButton>
~~~
 
Use aria-pressed for a toggle button whose pressed state is meaningful. For an ordinary one-time action, it may be unnecessary. State attributes should describe actual component state, not be added just to change CSS.
 
## Exercises
 
### Exercise 1: Action or navigation?
 
A control saves the current article without leaving the page. Which element is appropriate?
 
**Answer:** A button, because saving is an action. An anchor is for navigation.
 
### Exercise 2: Label an input
 
Why is a placeholder alone not a reliable replacement for a visible label?
 
**Answer:** A placeholder disappears as the user types, may have insufficient contrast, and is not consistently understood as the field's persistent name. Associate a label with the input.
 
### Exercise 3: Form button behavior
 
A button inside a form only opens a local help panel. What attribute should you set?
 
**Answer:** Set type button so it does not submit the form accidentally.
 
### Exercise 4: Semantic collection
 
A page shows five saved articles. Which elements represent the collection and each entry?
 
**Answer:** Use ul for the unordered collection and li for each entry, unless the ordering itself is meaningful, in which case ol may be appropriate.
 
## Challenge: Create a labeled search area
 
Build a search form with an accessible label, a styled search input, and a submit button. Keep the input native and make sure the button has explicit type.
 
**One possible solution:**
 
~~~jsx
const SearchField = styled.input`
  display: block;
  width: 100%;
  margin-top: 0.4rem;
  border: 1px solid #64748b;
  border-radius: 0.4rem;
  padding: 0.7rem;
  font: inherit;
`;
 
function ArticleSearch() {
  return (
    <form action="/search">
      <label htmlFor="q">Search saved lessons</label>
      <SearchField id="q" name="q" type="search" />
      <button type="submit">Search</button>
    </form>
  );
}
~~~
 
The form uses a label and native input semantics. The submit button submits the form; if the control instead performed an unrelated action, use type button.
 
## Key takeaways
 
- Choose HTML elements by purpose before styling.
- A styled button, anchor, or input retains its native semantics.
- Use labels, real disabled state, and appropriate button types.
- Lists remain lists even when their visual markers are removed.
- ARIA attributes should reflect real interaction state.
 
## References
 
- [Styled Components: Styling HTML elements](https://styled-components.com/docs/basics#getting-started)
- [MDN: button element](https://developer.mozilla.org/docs/Web/HTML/Element/button)
- [MDN: label element](https://developer.mozilla.org/docs/Web/HTML/Element/label)
- [WAI: Form labels](https://www.w3.org/WAI/tutorials/forms/labels/)