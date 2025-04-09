<h1>
  <span class="headline">CSS Responsive Design</span>
  <span class="subhead">Homework</span>
</h1>

##  Responsive Photo Gallery

## Setup

1. Create a new public GitHub repository named `unit-1-css-responsive-design-hw`.
2. Clone the repository to your local machine.
3. Use the main branch for your homework.

## Instructions

In this project, you will build a responsive photo gallery website that adapts to different screen sizes. Using HTML and CSS, you'll create a gallery that displays images in a visually appealing grid that reorganizes based on the device viewing it. Focus on implementing proper semantic HTML, responsive CSS techniques (Grid/Flexbox), and accessibility standards. Your finished project should include responsive layouts for mobile, tablet, and desktop views.

## Requirements

- The photo gallery should be responsive and work on mobile, tablet, and desktop views.
- Use semantic HTML5 tags where appropriate.
- Ensure accessibility standards are met (e.g., alt attributes for images).
- The gallery should have a header, a section for the images, and a footer.
- Utilize media queries to adapt the layout to different screen sizes.

## Step-by-Step Instructions

1. Create a header with centered text. The header should have a height of `80px` on mobile devices and `100px` on tablet and larger screens.
 
2. Create a main container that has 100% width on mobile devices in portrait orientation, and 80% width on mobile devices in landscape orientation, tablets, or larger screens.

3. Inside the main element, create a gallery with at least 12 images. Each image should be wrapped in a div and should have a nice border and box shadow.

4. For the image sources, use "https://picsum.photos/id/237/200/300" and create variations by changing the "237" number in the URL to get different images.

5. Set the main container as a flex container with wrap enabled.

6. Configure the image container divs to grow but not shrink and should have a base of 300px wide.
  
7. Create a footer containing copyright text that matches the header's background color. The footer should be 100px tall on mobile devices and 120px tall on tablet and larger screens.