<h1>
  <span class="headline">CSS Responsive Design</span>
  <span class="subhead">Flexbox</span>
</h1>

## Learning Objectives

- Understand the purpose of Flexbox in responsive design
- Learn how to use Flexbox to create responsive designs
- Understand the different types of Flexbox properties

## Introduction to Flexbox

Flexbox (short for Flexible Box Layout) is a one-dimensional layout model that provides an easy and clean way to arrange items in rows or columns.

###  Key Benefits:

- Responsiveness: Flexbox naturally adapts to varying screen sizes and content dimensions.
- Simplicity: Many common layout tasks, like centering elements or creating equal-height columns, are much simpler with Flexbox.
- Control: You have extensive control over the alignment, spacing, and order of items regardless of their original order in the HTML.

## Flexbox Container Properties

### display

The `display` property is used to create a flex container. An element with display: flex is known as the flex container. 

```css
.container {
  display: flex;
}
```
In the example above, the `container` element becomes a flex container and its direct children become **flex items**.

## The Main Axis and Cross Axis

The Flexbox layout model is bidirectional. 

#### Main Axis:
This is the primary axis along which flex items are laid out. It can be horizontal or vertical, depending on the value of flex-direction.

![Main Axis](./assets/row.png)

#### Cross Axis:
Perpendicular to the main axis; this axis is used for aligning items in the opposite direction.

![Cross Axis](./assets/col.png)

## Flexbox Properties

### flex-direction

To use all of Flexbox's properties, you need to set the display property for an element to flex. This turns the element into a flex container, and the children of that element become flex items.

Let us use this example to understand how flex-direction works:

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

```css
.box {
  width: 100px;
  height: 100px;
  background-color: #f0f0f0;
  border: 2px solid #000;
}

.names-container {
  display: flex;
  flex-direction: row;
}


```

In the example above, the `names-container` element becomes a flex container and its direct children become flex items. The flex items are laid out in a **row** (horizontal) by default.

Flex direction can be changed to **column** (vertical) by setting the flex-direction property to `column`.

```css
.names-container {
  display: flex;
  flex-direction: column;
}
```

The flex items are laid out in a **column** (vertical) by default. 

There are other values for flex-direction that you can use to change the direction of the flex items.

- **row (default):** Items laid out horizontally, left to right.
- **row-reverse:** Items laid out horizontally in reverse order.
- **column:** Items laid out vertically, top to bottom.
- **column-reverse:** Items laid out vertically in reverse order.


## Flex Wrap

The `flex-wrap` property is used to control how flex items wrap within a flex container.

Controls whether flex items should wrap onto multiple lines or not.

- **nowrap (default):** Items stay on a single line.
- **wrap:** Items wrap onto multiple lines if necessary.
- **wrap-reverse:** Items wrap onto multiple lines in reverse order.


## Justify Content

The `justify-content` property is used to align flex items along the main axis.

- **flex-start (default):** Items are packed toward the start of the container.
- **flex-end:** Items are packed toward the end.
- **center:** Items are centered along the main axis.
- **space-between:** Items are evenly distributed; the first item is at the start and the last one at the end.
- **space-around:** Items are evenly distributed with equal space around them.
- **space-evenly:** Items are evenly distributed with equal spacing between and around them.


## Align Items

The `align-items` property is used to align flex items along the cross axis.

- **stretch (default):** Items are stretched to fill the container.
- **flex-start:** Items are packed toward the start of the cross axis.
- **flex-end:** Items are packed toward the end of the cross axis.
- **center:** Items are centered along the cross axis.
- **baseline:** Items are aligned based on their baselines.

## Align Content

Works like justify-content but for the cross-axis. It only applies when there is extra space in multiple line layouts (i.e., when flex-wrap is used).

- **flex-start:** Items are packed toward the start of the cross axis.
- **flex-end:** Items are packed toward the end of the cross axis.
- **center:** Items are centered along the cross axis.
- **space-between:** Items are evenly distributed; the first item is at the start and the last one at the end.


## Essential Flex Item Properties

Flex items themselves can be controlled using a variety of properties to define their size, order, and flexibility.

### flex-grow

The `flex-grow` property is used to specify how much a flex item should grow relative to the rest of the flex items.

- **0 (default):** The item does not grow.
- **1:** The item grows to fill the available space.

Example: If all items have flex-grow: 1, the extra space is distributed equally.

```css
.box {
  flex-grow: 1;
}
```

### flex-shrink

The `flex-shrink` property is used to specify how much a flex item should shrink relative to the rest of the flex items.

- **0 (default):** The item does not shrink.
- **1:** The item shrinks to fit the container.

Example: If all items have flex-shrink: 1, the item with the least content will shrink first.

```css
.box {
  flex-shrink: 1;
}
```

### flex-basis

The `flex-basis` property is used to specify the initial size of a flex item.

- **auto (default):** The item's size is determined by its content.
- **length:** The item's size is specified in length units (e.g., px, em, rem).

Example: If all items have flex-basis: 100px, they will all be the same width.

```css
.box {
  flex-basis: 100px;
}
```

### The Shorthand flex

The `flex` property is a shorthand for `flex-grow`, `flex-shrink`, and `flex-basis`.

Example: If all items have flex: 1 1 100px, they will all be the same width and grow and shrink to fill the container.

```css
.box {
  flex: 1 1 100px;
}
```

### Order

The `order` property is used to specify the order of a flex item.

Controls the order in which flex items appear within the container, independent of their order in the HTML. Lower numbers appear first.

```css
.box-1 {
  order: 2;
}

.box-2 {
  order: 1;
}
```






