<h1>
  <span class="headline">CSS Responsive Design</span>
  <span class="subhead">Implementing CSS Media Queries</span>
</h1>

## Learning Objectives

- Understand the purpose of media queries in responsive design
- Learn how to use media queries to create responsive designs
- Understand the different types of media queries
- Learn how to use media queries to create responsive designs

## What are Media Queries?
CSS Media Queries are an essential tool for creating websites that look great on all devices—from large desktop screens to tiny smartphones. 

They let you apply CSS styles based on certain conditions, such as the screen width, height, orientation, and more. 

They allow you to “query” the device for certain features and then apply CSS rules only when those features match. 

This way, your site can adapt its layout and design to different devices without needing to create separate versions.

## Why Use Media Queries?

- **Responsive Design:** With media queries, you can have one set of HTML and change only the styling for different screen sizes.
- **Better User Experience:** They help ensure that your content is readable and looks well-organized on any device.
- **Future-Proofing:** Devices come in various shapes and sizes. Media queries help your site work well now and in the future.

## The Basic Syntax

Media queries are defined using the `@media` rule. Here's a basic example:

```css
@media (condition) {
  /* CSS rules go here */
}
```

- `@media` is the keyword that tells the browser you’re starting a media query.
- `(condition)` can be something like `(max-width: 600px)` or `(min-width: 800px)`. It defines when the rules inside should apply.
- The CSS inside the curly braces `{ }` will only be applied when the condition is met.

For example, if you want to change the background color of a page when the screen is **600 pixels wide or less**:

```css
@media (max-width: 600px) {
  body {
    background-color: lightblue;
  }
}
```

## Common Media Query Conditions

### 1. Screen Widths:

- `max-width`: Styles apply when the screen is **no wider than** the specified width.
- `min-width`: Styles apply when the screen is **at least** the specified width.

```css
/* For devices with screens 600px or smaller */
@media (max-width: 600px) {
  /* CSS rules for small devices */
}

/* For devices with screens 800px or larger */
@media (min-width: 800px) {
  /* CSS rules for large devices */
}

```

### 2. Screen Orientation:

- `orientation: landscape`: Styles apply when the screen is in landscape orientation.
- `orientation: portrait`: Styles apply when the screen is in portrait orientation.

```css
/* For landscape orientation */
@media (orientation: landscape) {
  /* CSS rules for landscape orientation */
}
```

## Building a Simple Responsive Layout

Let's say you want to create a simple responsive layout for a website. You can use media queries to change the layout based on the screen size.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Media Queries Example</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1>Welcome to My Website</h1>
  <p>This paragraph's font size changes according to the screen width.</p>
</body>
</html>
```

```css
/* styles.css */
/* Default styling for all devices */
h1 {
  font-family: Arial, sans-serif;
  font-size: 16px;
  padding: 20px;
  line-height: 1.5;
}

/* Adjust font size for screens 600px or less */
@media (min-width: 600px) {
  h1 {
    font-size: 24px;
  }
}

/* Adjust font size for screens 1200px or more */
@media (min-width: 1200px) {
  h1 {
    font-size: 36px;
  }
}
```

## Tips for Using Media Queries

1. Start with Mobile-First: Design your base styles for small screens first. 
2. Plan Your Breakpoints: Instead of setting arbitrary breakpoints, consider how your content looks on different devices.
3. Test Frequently: Use browser developer tools to test your media queries on different devices.


## Exercise

1. Add the following HTML to your `index.html` file:

```html
  <div class="names-container">  
    <p class="box" id="jill">1. JILL</p>  
    <p class="box" id="john">2. JOHN</p>  
    <p class="box" id="jane">3. JANE</p>  
    <p class="box" id="jack">4. JACK</p>  
    <p class="box" id="sara">5. SARA</p>  
    <p class="box" id="seth">6. SETH</p>  
    <p class="box" id="seal">7. SEAL</p>
  </div>
```

2. For each box, add a 1px solid black border and a 10px padding. Also, add a background color of #f0f0f0

3. For mobile devices (screens less than 768px wide), the width of each .box should be 100% width and a height of 50px. 

4. For tablet devices (screens 768px wide or larger), the width of each .box should be 40% and they should be displayed inline-block.

5. For desktop devices (screens 1024px wide or larger), the width of each .box should be 20% and they should be displayed inline-block.

6. Test your media queries on a mobile device, tablet device, and desktop device.
