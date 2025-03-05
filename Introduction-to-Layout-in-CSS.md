<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2><strong>What is CSS Layout?</strong></h2>
<p>CSS layout controls how elements are arranged on a webpage. It helps structure content, making it readable and visually appealing.</p>
<h3><strong>Why is Layout Important?</strong></h3>
<ul>
<li>Organizes content for better user experience.</li>
<li>Ensures responsiveness on different screen sizes.</li>
<li>Helps create structured and professional designs.</li>
</ul>
<hr>
<h2><strong>Basic CSS Layout Techniques</strong></h2>
<h3><strong>1. Block vs. Inline Elements</strong></h3>
<ul>
<li><strong>Block elements</strong> (<code inline="">div</code>, <code inline="">p</code>, <code inline="">h1</code>, etc.) take up the full width.</li>
<li><strong>Inline elements</strong> (<code inline="">span</code>, <code inline="">a</code>, <code inline="">strong</code>, etc.) only take up as much space as their content.</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-css">.block {
  display: block;
  background: lightblue;
  padding: 10px;
}

.inline {
  display: inline;
  background: yellow;
  padding: 5px;
}
</code></pre>
<pre><code class="language-html">&lt;div class="block"&gt;I am a block element&lt;/div&gt;
&lt;span class="inline"&gt;I am inline&lt;/span&gt;
</code></pre>
<hr>
<h3><strong>2. The Box Model</strong></h3>
<p>Every HTML element is a box with:</p>
<ul>
<li><strong>Content</strong> (text or image inside)</li>
<li><strong>Padding</strong> (space inside the border)</li>
<li><strong>Border</strong> (outline around the box)</li>
<li><strong>Margin</strong> (space outside the border)</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-css">.box {
  width: 200px;
  padding: 10px;
  border: 2px solid black;
  margin: 20px;
  background: lightgray;
}
</code></pre>
<hr>
<h3><strong>3. Positioning Elements</strong></h3>
<p>There are different ways to position elements:</p>
<ul>
<li><strong>Static</strong> (default, follows normal flow)</li>
<li><strong>Relative</strong> (moves relative to its normal position)</li>
<li><strong>Absolute</strong> (positioned relative to its nearest positioned ancestor)</li>
<li><strong>Fixed</strong> (stays in place even when scrolling)</li>
<li><strong>Sticky</strong> (sticks at a certain position when scrolling)</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-css">.relative {
  position: relative;
  top: 20px;
  left: 10px;
  background: lightgreen;
  padding: 10px;
}
</code></pre>
<pre><code class="language-html">&lt;div class="relative"&gt;I am positioned relative&lt;/div&gt;
</code></pre>
<hr>
<h3><strong>4. Flexbox (One-Dimensional Layout)</strong></h3>
<p>Best for <strong>aligning items in a row or column</strong>.</p>
<p><strong>Key Properties:</strong></p>
<ul>
<li><code inline="">display: flex;</code></li>
<li><code inline="">justify-content:</code> (align items horizontally)</li>
<li><code inline="">align-items:</code> (align items vertically)</li>
<li><code inline="">flex-wrap:</code> (wrap items on small screens)</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-css">.flex-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: lightblue;
  padding: 10px;
}

.flex-item {
  background: white;
  padding: 20px;
  border: 1px solid black;
}
</code></pre>
<pre><code class="language-html">&lt;div class="flex-container"&gt;
  &lt;div class="flex-item"&gt;Item 1&lt;/div&gt;
  &lt;div class="flex-item"&gt;Item 2&lt;/div&gt;
  &lt;div class="flex-item"&gt;Item 3&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h3><strong>5. Grid (Two-Dimensional Layout)</strong></h3>
<p>Best for <strong>complex layouts with rows and columns</strong>.</p>
<p><strong>Key Properties:</strong></p>
<ul>
<li><code inline="">display: grid;</code></li>
<li><code inline="">grid-template-columns:</code> (define column sizes)</li>
<li><code inline="">grid-template-rows:</code> (define row sizes)</li>
<li><code inline="">gap:</code> (spacing between grid items)</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-css">.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  background: lightgray;
  padding: 10px;
}

.grid-item {
  background: white;
  padding: 20px;
  border: 1px solid black;
}
</code></pre>
<pre><code class="language-html">&lt;div class="grid-container"&gt;
  &lt;div class="grid-item"&gt;Item 1&lt;/div&gt;
  &lt;div class="grid-item"&gt;Item 2&lt;/div&gt;
  &lt;div class="grid-item"&gt;Item 3&lt;/div&gt;
  &lt;div class="grid-item"&gt;Item 4&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h2><strong>Which Layout to Use?</strong></h2>

Use Case | Best Choice
-- | --
Simple alignment | Flexbox
Navigation bars | Flexbox
Card layouts | Grid
Full-page layout | Grid
Centering content | Flexbox

</body></html><!--EndFragment-->
</body>
</html>