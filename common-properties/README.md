<h1>
  <span class="headline">Intro to CSS</span>
  <span class="subhead">Common Properties</span>
</h1>

**Learning objective:** By the end of this lesson, students will learn how to apply and manipulate common CSS properties, including font attributes and color, to control the appearance and layout of HTML elements.

CSS properties are used to control the appearance and behavior of HTML elements. There are many different CSS properties, but some of the most common ones are font properties, color, and background.

## Font properties

[Font](https://developer.mozilla.org/en-US/docs/Web/CSS/font) properties let us control the appearance of text on a web page. Some of the most common are:

- `font-family`: Specifies the font family of the text. When multiple fonts are specified, the first available font is used.
- `font-size`: Specifies the size of the text.
- `font-weight`: Specifies the weight of the text (for example, light, normal, or bold).
- `font-style`: Specifies the style of text (for example, italic or normal).
- `text-align`: Specifies the alignment of the text (for example, left, center, right, or justified)

Let's try styling our `<h2>` elements:

```css
h2 {
  font-family: Arial, sans-serif;
  font-size: 28px;
  font-weight: bold;
  font-style: italic;
  text-align: center;
}
```

## `color`

We've already seen how the [`color`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value) property allows us to specify the color of fonts.

There are three common ways to specify color values in CSS:

- [hexadecimal](https://www.freecodecamp.org/news/how-hex-code-colors-work-how-to-choose-colors-without-a-color-picker/) values: `#FF0000`
- RGB values: `rgb(255, 0, 0)`
- Color name: `red`

All three of the example values above will give us the same color!

Any of the three methods is acceptable for declaring a color value, but there are advantages to using RGB or hex codes, namely precision and range.

Hex codes and RGB values give us variety and precision that color names can't. One of the reasons for this is that once you deviate from basic colors like red, green, blue, and so on, color names can be subjective. There are only [140 predefined color keywords](http://web.simmons.edu/~grovesd/comm244/notes/week3/css3-color-names) in CSS, but over 16 million possible hex/RGB color combinations exist.

## Box Model Properties

The [box model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model) is fundamental to CSS layout. Every element is treated as a box with these properties:

- `width`: Sets the width of an element
- `height`: Sets the height of an element
- `padding`: Space between the content and the border
- `margin`: Space outside the border
- `border`: The border around an element

Let's style the comments section:

```css
div {
  width: 300px;
  height: auto;
  padding: 20px;
  margin: 10px;
  border: 2px solid black;
}
```

## Background

The [`background`](https://developer.mozilla.org/en-US/docs/Web/CSS/background) property lets us control the background of elements:

- `background-color`: Sets the background color
- `background-image`: Sets an image as the background
- `background-size`: Controls how the background image is sized
- `background-position`: Controls the position of the background image

Here's an example using our footer and button:

```css
footer {
  background-color: #f0f0f0;
  padding: 20px;
  margin-top: 15px;
}

button {
  background-color: #333;
  color: white;
  padding: 10px 20px;
}
```

## Display

The [`display`](https://developer.mozilla.org/en-US/docs/Web/CSS/display) property determines how an element is displayed on the page. Every HTML element has a default display value depending on what type of element it is. The most common values are:

- `block`: The element takes up the full width available and starts on a new line. Examples of elements with default block display are `<div>`, `<p>`, and heading elements.
- `inline`: The element only takes up as much width as necessary and doesn't force new lines. Examples include `<span>`, `<a>`, and `<img>`.
- `inline-block`: Similar to inline, but allows setting width and height properties. 
- `none`: The element is completely removed from the page layout.

Here's how you can change the display behavior of elements:

```css
/* Change a paragraph to display inline */
p {
  display: inline;
}

/* Change a span to display as a block */
span {
  display: block;
}

/* Hide an element */
div {
  display: none;
}
```

This property is essential for controlling layout and is frequently used in responsive design to show or hide elements based on screen size.

