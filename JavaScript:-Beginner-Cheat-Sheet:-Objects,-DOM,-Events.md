<html>
<body>
<!--StartFragment--><html><head></head><body>

<h3>🔹 <strong>1. JavaScript Objects</strong></h3>
<pre><code class="language-js">// Create Object
let person = {
  name: "Alex",
  age: 25,
  greet: function() {
    console.log("Hello!");
  }
};

// Access Properties
console.log(person.name);      // dot notation
console.log(person["age"]);    // bracket notation

// Add Property
person.email = "alex@example.com";

// Delete Property
delete person.age;
</code></pre>
<hr>
<h3>🔹 <strong>2. DOM (Document Object Model)</strong></h3>
<h4>✅ <strong>Selecting Elements</strong></h4>
<pre><code class="language-js">document.getElementById("id");
document.getElementsByClassName("class");   // returns HTMLCollection
document.getElementsByTagName("div");       // returns HTMLCollection
document.querySelector(".class");           // returns first match
document.querySelectorAll("div");           // returns NodeList
</code></pre>
<h4>✅ <strong>Reading &amp; Changing Content</strong></h4>
<pre><code class="language-js">element.textContent = "Text";        // Plain text
element.innerHTML = "&lt;b&gt;Bold&lt;/b&gt;";   // HTML content
element.value                       // For input values
</code></pre>
<h4>✅ <strong>Modifying Styles</strong></h4>
<pre><code class="language-js">element.style.color = "blue";
element.style.backgroundColor = "yellow";
</code></pre>
<h4>✅ <strong>Attributes</strong></h4>
<pre><code class="language-js">element.setAttribute("class", "highlight");
element.getAttribute("id");
element.removeAttribute("style");
</code></pre>
<h4>✅ <strong>Creating and Inserting Elements</strong></h4>
<pre><code class="language-js">let newDiv = document.createElement("div");
newDiv.textContent = "I'm new!";
document.body.appendChild(newDiv);
</code></pre>
<h4>✅ <strong>Removing Elements</strong></h4>
<pre><code class="language-js">element.remove();
</code></pre>
<hr>
<h3>🔹 <strong>3. Events</strong></h3>
<h4>✅ <strong>Add Event Listener</strong></h4>
<pre><code class="language-js">element.addEventListener("click", function() {
  alert("Clicked!");
});
</code></pre>
<h4>✅ <strong>Common Events</strong></h4>

Event Type | Trigger Example
-- | --
click | Clicking a button or element
mouseover | Hovering over an element
keydown | Pressing a key
submit | Submitting a form
change | Input value change
load | Page finishes loading


</body></html><!--EndFragment-->
</body>
</html>