<h1>
  <span class="headline">Intro to CSS</span>
  <span class="subhead">Selectors</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to target specific HTML elements with CSS element, id, class, and combinator selectors, to style HTML elements with greater specificity.

## What selectors do

We've already used element selectors like `p` and `h2` to target specific HTML elements on a web page. This allowed us to style those elements in any way we wanted. ID and class selectors let us narrow down the elements we want to select. For example, instead of selecting every `<div>` in our HTML, we can select only the `<div>` elements that have specific `id` or `class` attributes.

## Class selector

We use the class selector to grab one of the values within the `class` attribute. A single element can belong to multiple classes because the `class` attribute accepts multiple space-separated values! The same class can be used for multiple elements; for example, multiple elements have both the `important` and `super-cool` classes in our starter code.

Add a `.` period followed by the class name to use a class selector.

```css
.important {
  color: red;
  font-weight: bold;
}
```

The class selector has a greater specificity than the element selector. If there are conflicts between the rule of an element selector and a class selector, the class selector will be used.

## 🎓 You Do

Target the elements with the class name `super-cool`, and give them a border that is solid, 2px wide, and pink in color.

Note how the styling from both the `.important` and the `.super-cool` rules are applied to the div with both class names! What happens when you use conflicting declarations, like adding a `color: blue;` to the `.super-cool` rule?

Play around with the order of these rules in your CSS document, and try switching the order of the class names to `"super-cool important"` in the `div` element's `class` attribute. When is order important? When is it not? Explore these mechanics a bit on your own.

## ID selector

ID selectors are the most specific type of selector. They target elements with a specific `id` attribute.

Add the `#` symbol followed by the `id` value to use an `id` selector.

Let's change our `<p>` tag with the `id` of `about`:

```css
#about {
  font-style: italic;
  color: hotpink;
}
```

The ID selector is more specific than the class and element selector. If there are conflicts between a rule using either of those selectors and the ID selector, the ID selector will be used.

> 🚨 An element's ID should always be unique. An element should only ever have a single ID.

## Combinators

Combinators provide a powerful way to select elements based on their relationship to other elements.

The most common combinator is the descendant selector, but there are many more.

We use the descendant selector to target elements nested within another element, ***regardless of the depth of the nesting***.

A descendant selector is defined by using a space character between two other selectors:

```css
/* This will match all <p> tags nested anywhere within an <div> tag */
div p { ... }
```

Note that this rule does not target `<div>` elements, only `<p>` elements. The last item in the combinator receives the styling.

## CSS Specificity: Which Styles Win?

Specificity is like a contest that decides which CSS rule gets applied when multiple rules target the same element. Let's understand this with a simple example.

### A Visual Example

Imagine we have a simple box in our HTML:

```html
<div id="my-box" class="box red-box">
  This is a box
</div>
```

Now, let's try to style this box with different CSS selectors:

```css
/* Rule 1: Element selector */
div {
  background-color: yellow;
  width: 200px;
  height: 100px;
  padding: 20px;
  border: 1px solid black;
}

/* Rule 2: Class selector */
.box {
  background-color: blue;
  color: white;
}

/* Rule 3: Another class selector */
.red-box {
  background-color: red;
}

/* Rule 4: ID selector */
#my-box {
  background-color: green;
  border: 5px dashed purple;
}
```

### What color will the box be?

The box will be **green with a purple dashed border** because the ID selector (`#my-box`) has the highest specificity among these rules.

### Understanding Specificity Levels (from weakest to strongest):

1. **Element selectors** like `div`, `p`, `h1`
   - These have the lowest power

2. **Class selectors** like `.box`, `.red-box`
   - These have more power than element selectors

3. **ID selectors** like `#my-box`
   - These have very high power and usually win

4. **Inline styles** added directly to HTML elements
   - Example: `<div style="background-color: orange;">`
   - These override all the styles in your stylesheet

5. **!important** flag
   - Example: `background-color: pink !important;`
   - This is like a super-power that overrides everything else

### When Rules Have Equal Power

If two selectors have equal specificity (like two class selectors), then the rule that appears last in your CSS file wins:

```css
.box {
  background-color: blue;
}

.box {
  background-color: red; /* This wins because it comes last */
}
```

### Simple Way to Remember Specificity:

Think of specificity as a scoring system:
- ID selectors (`#my-box`): 100 points each
- Class selectors (`.box`), attribute selectors (`[type="text"]`): 10 points each
- Element selectors (`div`, `p`): 1 point each

The rule with the highest score wins!

### Practical Tips:

1. Start with low-specificity selectors (elements, classes)
2. Only use ID selectors when you need to override other styles
3. Avoid using `!important` unless absolutely necessary
4. When your styles aren't working as expected, check if another rule with higher specificity is overriding them

Understanding specificity helps you predict which styles will be applied to your elements, making CSS much less frustrating!
