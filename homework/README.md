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

7. On landscape orientation and tablet and larger screens, the main container should have a dark background color like #222.

9. On hover, the image should scale up to 1.1 times its original size. 
  
8. Create a footer containing copyright text that matches the header's background color. The footer should be 100px tall on mobile devices and 120px tall on tablet and larger screens.

## Sample

![Portrait](./assets/portrait.png)
![Landscape](./assets/landscape.png)

## Submission

- Push your code to the `main` branch.
- Submit the URL of your GitHub repository to the course portal.


## Plagiarism and use of AI

We will be checking your code for plagiarism and use of AI. Please do not share your code with anyone else or use AI to write your code.
