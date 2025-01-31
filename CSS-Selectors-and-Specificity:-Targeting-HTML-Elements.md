Now that you’ve got a basic understanding of CSS and how it works with HTML5, let’s dive deeper into **CSS Selectors** and **Specificity**. These are the tools that allow you to target specific HTML elements and apply styles to them. Understanding selectors and specificity is key to writing efficient and effective CSS.

---

## What Are CSS Selectors?

CSS selectors are patterns used to select the HTML elements you want to style. They allow you to target elements based on their tag name, class, ID, attributes, and more. Here are some of the most common types of selectors:

---

### 1. **Element Selector**
This targets all instances of a specific HTML element. For example:
```css
p {
    color: red;
}
```
This rule will apply red text color to all `<p>` elements on the page.

---

### 2. **Class Selector**
Classes are reusable and can be applied to multiple elements. To target elements with a specific class, use a dot (`.`) followed by the class name. For example:
```css
.highlight {
    background-color: yellow;
}
```
In your HTML:
```html
<p class="highlight">This text is highlighted!</p>
<div class="highlight">This div is also highlighted.</div>
```

---

### 3. **ID Selector**
IDs are unique and should only be used for one element per page. To target an element with a specific ID, use a hash (`#`) followed by the ID name. For example:
```css
#header {
    font-size: 32px;
}
```
In your HTML:
```html
<h1 id="header">Welcome to My Website</h1>
```

---

### 4. **Attribute Selector**
This targets elements based on their attributes or attribute values. For example:
```css
a[target="_blank"] {
    color: purple;
}
```
This rule will style all `<a>` tags with the `target="_blank"` attribute.

---

### 5. **Pseudo-Class Selector**
Pseudo-classes target elements in a specific state. For example:
```css
a:hover {
    color: orange;
}
```
This rule changes the color of a link when you hover over it.

---

### 6. **Combining Selectors**
You can combine selectors to target elements more precisely. For example:
- **Descendant Selector**: Targets elements inside another element.
  ```css
  div p {
      font-style: italic;
  }
  ```
  This styles all `<p>` elements inside a `<div>`.

- **Child Selector**: Targets direct children of an element.
  ```css
  ul > li {
      list-style-type: square;
  }
  ```
  This styles only the `<li>` elements that are direct children of a `<ul>`.

---

## What is Specificity?

Specificity determines which CSS rule is applied when multiple rules target the same element. It’s like a scoring system—the selector with the highest score “wins” and its styles are applied.

### Specificity Hierarchy:
1. **Inline Styles** (e.g., `style="color: red;"`) have the highest specificity.
2. **ID Selectors** (e.g., `#header`) come next.
3. **Class Selectors** (e.g., `.highlight`) and **Attribute Selectors** (e.g., `[type="text"]`) have medium specificity.
4. **Element Selectors** (e.g., `p`, `h1`) have the lowest specificity.

### Example:
```css
p { color: black; }        /* Specificity: 0,0,1 */
.highlight { color: blue; } /* Specificity: 0,1,0 */
#header { color: green; }   /* Specificity: 1,0,0 */
```
In this case, the `#header` rule wins because it has the highest specificity.

---

## Tips for Managing Specificity
1. **Keep It Simple**: Avoid using overly specific selectors unless necessary.
2. **Use Classes**: Classes are reusable and have moderate specificity.
3. **Avoid Inline Styles**: They are hard to override and maintain.
4. **Use `!important` Sparingly**: The `!important` flag overrides all other rules, but it can make your CSS harder to manage.

---

## Practice Time!

Let’s put your knowledge into action. Try writing CSS rules using different selectors and see how they affect your HTML5 elements. Here’s a quick challenge:

1. Create a paragraph with a class of `intro` and style it with a larger font size.
2. Add an ID of `main-heading` to an `<h1>` element and give it a unique color.
3. Use a pseudo-class to change the background color of a button when hovered.