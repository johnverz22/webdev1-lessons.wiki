<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2><strong>What is Flexbox?</strong></h2>
<p>Flexbox (Flexible Box Layout) is a CSS layout model designed for <strong>aligning and distributing elements</strong> inside a container, even when their sizes are unknown.</p>
<h3><strong>Why Use Flexbox?</strong></h3>
<p>✅ Makes it easy to create responsive designs.<br>
✅ Aligns items <strong>horizontally</strong> and <strong>vertically</strong> without extra CSS tricks.<br>
✅ Reduces the need for floats and positioning.<br>
✅ Works well for <strong>navigation bars, cards, forms, and layouts</strong>.</p>
<hr>
<h2><strong>How Flexbox Works</strong></h2>
<p>Flexbox works with a <strong>parent container (flex container)</strong> and <strong>child items (flex items)</strong>.</p>

<h2>Basic Flexbox Properties</h2>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>display: flex;</code></td>
      <td>Enables flexbox on an element</td>
    </tr>
    <tr>
      <td><code>flex-direction</code></td>
      <td>Defines the main axis (<code>row</code>, <code>column</code>, <code>row-reverse</code>, <code>column-reverse</code>)</td>
    </tr>
    <tr>
      <td><code>justify-content</code></td>
      <td>Aligns items along the main axis (<code>flex-start</code>, <code>center</code>, <code>space-between</code>, etc.)</td>
    </tr>
    <tr>
      <td><code>align-items</code></td>
      <td>Aligns items along the cross-axis (<code>flex-start</code>, <code>center</code>, <code>stretch</code>, etc.)</td>
    </tr>
    <tr>
      <td><code>flex-wrap</code></td>
      <td>Allows items to wrap (<code>nowrap</code>, <code>wrap</code>, <code>wrap-reverse</code>)</td>
    </tr>
    <tr>
      <td><code>align-content</code></td>
      <td>Aligns wrapped flex lines (<code>flex-start</code>, <code>center</code>, <code>space-between</code>, etc.)</td>
    </tr>
    <tr>
      <td><code>gap</code></td>
      <td>Adds space between flex items</td>
    </tr>
  </tbody>
</table>


<h3><strong>Step 1: Create a Flex Container</strong></h3>
<p>To use Flexbox, set <code inline="">display: flex;</code> on the parent element.</p>
<pre><code class="language-css">.flex-container {
  display: flex;
  background: lightgray;
  padding: 10px;
}
</code></pre>
<pre><code class="language-html">&lt;div class="flex-container"&gt;
  &lt;div class="flex-item"&gt;1&lt;/div&gt;
  &lt;div class="flex-item"&gt;2&lt;/div&gt;
  &lt;div class="flex-item"&gt;3&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<p>✅ Now, the child elements (<code inline="">.flex-item</code>) automatically <strong>align in a row</strong>.</p>
<hr>
<h2><strong>Key Flexbox Properties</strong></h2>
<h3><strong>1. flex-direction (Row or Column?)</strong></h3>
<p>Controls whether items are placed in a <strong>row (default) or column</strong>.</p>
<pre><code class="language-css">.flex-container {
  display: flex;
  flex-direction: row;  /* default */
}

.flex-container-column {
  display: flex;
  flex-direction: column;
}
</code></pre>

Value | Effect
-- | --
row | Items placed left to right
row-reverse | Items placed right to left
column | Items placed top to bottom
column-reverse | Items placed bottom to top


<hr>
<h2><strong>Next Steps</strong></h2>
<p>✅ Practice with Flexbox playgrounds like <a href="https://flexboxfroggy.com/">Flexbox Froggy</a>.<br>
✅ Try building layouts using only <strong>Flexbox</strong>.<br>
✅ Experiment with combining <strong>Flexbox and Grid</strong> for complex designs.</p>
<p>Would you like interactive exercises for your students?</p></body></html><!--EndFragment-->
</body>
</html># **Beginner’s Guide to Flexbox in CSS**  

## **What is Flexbox?**  
Flexbox (Flexible Box Layout) is a CSS layout model designed for **aligning and distributing elements** inside a container, even when their sizes are unknown.  

### **Why Use Flexbox?**  
✅ Makes it easy to create responsive designs.  
✅ Aligns items **horizontally** and **vertically** without extra CSS tricks.  
✅ Reduces the need for floats and positioning.  
✅ Works well for **navigation bars, cards, forms, and layouts**.  

---

## **How Flexbox Works**  
Flexbox works with a **parent container (flex container)** and **child items (flex items)**.  

### **Step 1: Create a Flex Container**  
To use Flexbox, set `display: flex;` on the parent element.  

```css
.flex-container {
  display: flex;
  background: lightgray;
  padding: 10px;
}
```

```html
<div class="flex-container">
  <div class="flex-item">1</div>
  <div class="flex-item">2</div>
  <div class="flex-item">3</div>
</div>
```

✅ Now, the child elements (`.flex-item`) automatically **align in a row**.  

---

## **Key Flexbox Properties**  

### **1. flex-direction (Row or Column?)**  
Controls whether items are placed in a **row (default) or column**.  

```css
.flex-container {
  display: flex;
  flex-direction: row;  /* default */
}

.flex-container-column {
  display: flex;
  flex-direction: column;
}
```

| Value | Effect |
|-------|--------|
| `row` | Items placed **left to right** |
| `row-reverse` | Items placed **right to left** |
| `column` | Items placed **top to bottom** |
| `column-reverse` | Items placed **bottom to top** |

---

### **2. justify-content (Align Horizontally)**  
Controls how items **spread along the main axis**.  

```css
.flex-container {
  display: flex;
  justify-content: center;
}
```

| Value | Effect |
|-------|--------|
| `flex-start` | Items align **left (default)** |
| `flex-end` | Items align **right** |
| `center` | Items align **center** |
| `space-between` | Items spread **with space between** |
| `space-around` | Items spread **with equal space around** |
| `space-evenly` | Items spread **with equal space between and outside** |

#### **Example:**
```css
.flex-container {
  display: flex;
  justify-content: space-between;
}
```

---

### **3. align-items (Align Vertically)**  
Controls how items **align along the cross axis**.  

```css
.flex-container {
  display: flex;
  align-items: center;
  height: 200px;
  border: 1px solid black;
}
```

| Value | Effect |
|-------|--------|
| `stretch` | Items **stretch** to fill height (default) |
| `flex-start` | Items align at the **top** |
| `flex-end` | Items align at the **bottom** |
| `center` | Items align **centered** |
| `baseline` | Items align by their **text baseline** |

---

### **4. flex-wrap (Wrap Items to New Line)**  
By default, Flexbox keeps items on **one line**. Use `flex-wrap: wrap;` to **allow wrapping**.  

```css
.flex-container {
  display: flex;
  flex-wrap: wrap;
}
```

| Value | Effect |
|-------|--------|
| `nowrap` | Items stay on one line (default) |
| `wrap` | Items **wrap** to a new line if needed |
| `wrap-reverse` | Items wrap **in reverse order** |

---

### **5. gap (Spacing Between Items)**  
Instead of adding margins, use `gap:` to set space between items.  

```css
.flex-container {
  display: flex;
  gap: 20px;
}
```

✅ Works with `flex-wrap` and makes layouts **cleaner**.  

---

## **Controlling Individual Flex Items**  

### **1. flex-grow (Expand to Fill Space)**  
Controls how much an item **grows relative to others**.  

```css
.flex-item {
  flex-grow: 1;
}
```

| Value | Effect |
|-------|--------|
| `0` | Item **does not grow** (default) |
| `1+` | Item **grows relative** to others |

#### **Example:**  
```css
.item1 { flex-grow: 2; }
.item2 { flex-grow: 1; }
```
✅ `item1` will be **twice as wide** as `item2`.  

---

### **2. flex-shrink (Control Shrinking)**  
Defines how much an item **shrinks when space is limited**.  

```css
.flex-item {
  flex-shrink: 0;
}
```

| Value | Effect |
|-------|--------|
| `1` | Item shrinks **normally** (default) |
| `0` | Item **does not shrink** |

✅ Use when preventing items from becoming **too small**.  

---

### **3. flex-basis (Set Initial Size)**  
Defines the **default size** of an item **before it grows or shrinks**.  

```css
.flex-item {
  flex-basis: 200px;
}
```

| Value | Effect |
|-------|--------|
| `auto` | Uses the item’s width/height (default) |
| `px/%/rem` | Sets an exact size |

---

### **4. align-self (Override align-items for One Item)**  
Allows **one item** to have different vertical alignment.  

```css
.flex-item {
  align-self: flex-end;
}
```

✅ Useful for adjusting **specific items** in a row.  

---

## **Common Flexbox Layouts**  

### **1. Centering an Element**  
```css
.flex-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

---

### **2. Creating a Navigation Bar**  
```css
.navbar {
  display: flex;
  justify-content: space-between;
  background: #333;
  padding: 10px;
}

.navbar a {
  color: white;
  text-decoration: none;
  padding: 10px;
}
```

```html
<div class="navbar">
  <a href="#">Home</a>
  <a href="#">About</a>
  <a href="#">Contact</a>
</div>
```

---

### **3. Equal-Height Cards**  
```css
.card-container {
  display: flex;
  gap: 20px;
}

.card {
  flex: 1;
  background: lightgray;
  padding: 20px;
}
```

```html
<div class="card-container">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div>
</div>
```

---

## **Flexbox Cheat Sheet**  
| Property | Description |
|----------|------------|
| `display: flex;` | Enables Flexbox |
| `flex-direction` | Sets row/column layout |
| `justify-content` | Aligns items horizontally |
| `align-items` | Aligns items vertically |
| `flex-wrap` | Allows items to wrap |
| `gap` | Adds spacing between items |
| `flex-grow` | Controls item expansion |
| `flex-shrink` | Controls item shrinking |
| `flex-basis` | Sets default item size |
| `align-self` | Aligns one item differently |
