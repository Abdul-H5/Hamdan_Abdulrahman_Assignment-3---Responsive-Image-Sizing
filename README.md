# Responsive Images Assignment: Fast Food Menu 🍔🍟🍗

## Project Overview
This project is a web development assignment demonstrating three different methods for implementing responsive images on a web page. The theme of the page is a "Fast Food Menu," featuring images of french fries, fried chicken, and hamburgers. 

As the screen size changes (from mobile to tablet to desktop), the browser downloads and displays perfectly sized images to optimize performance and layout. The layout is structured using a custom CSS Grid system.

## Learning Goals & Assignment Requirements
This project fulfills the following assignment criteria:
- **Proper Folder Setup & Naming:** Organized into `css`, `images`, and root directories.
- **GitHub Best Practices:** Proper commits, meaningful repository name, and a detailed README.
- **Valid HTML and CSS:** Code is cleanly written, semantic, and passes W3C validation.
- **Properly Implemented Responsive Images:** Three distinct methods were used to swap images at mobile, tablet, and desktop breakpoints.

## Features & Methods Used

To demonstrate a complete understanding of responsive images, I used three completely different techniques in my `index.html` and `main.css` files:

### 1. The `<img>` tag with `srcset` and `sizes` (French Fries)
- **How it works:** I provided a list of images (400w, 800w, 1200w) and a list of screen sizes. 
- **Why use it:** This method gives the browser the "power of choice." The browser looks at the screen width and the device's pixel density, then automatically mathematically chooses the best image to download. It is highly efficient for performance.

### 2. The `<picture>` element with `<source>` tags (Fried Chicken)
- **How it works:** I used the `<picture>` wrapper with multiple `<source media="...">` tags, followed by a standard fallback `<img>` tag for mobile.
- **Why use it:** This is known as "Art Direction." Unlike `srcset`, this method *forces* the browser to load exactly the image I specify at specific breakpoints (768px for tablet, 1200px for desktop). 

### 3. CSS Background Images with Media Queries (Hamburgers)
- **How it works:** I created an empty `<div>` in the HTML and applied a `background-image` using CSS. 
- **Why use it:** Using CSS `@media` queries, I overwrite the `background-image` URL as the screen gets wider. This method is perfect when images are purely decorative or when text needs to sit on top of the image.

## Typography
This project utilizes [Google Fonts](https://fonts.google.com/).
* **Headings:** `Paytone One` (A thick, bold, fun font perfect for a fast-food theme).
* **Paragraphs:** `Arial` (Used for standard text to maintain beginner-friendly readability).

## Folder & File Structure

project-folder/
│
├── css/
│   ├── grid.css           # Provided grid layout system
│   └── main.css           # Custom styles, typography, and CSS background media queries
│
├── images/
│   ├── burger-desktop.jpg
│   ├── burger-mobile.jpg
│   ├── burger-tablet.jpg
│   ├── chicken-desktop.jpg
│   ├── chicken-mobile.jpg
│   ├── chicken-tablet.jpg
│   ├── fries-desktop.jpg
│   ├── fries-mobile.jpg
│   └── fries-tablet.jpg

├── js/
│   ├── main.js
│
├── index.html             # Main HTML file containing the responsive image markup
└── README.md              # Project documentation

## How to View the Project
Download or clone this repository to your local machine.
Ensure you have the images folder populated with the 9 specific images listed in the folder structure.
Open index.html in any modern web browser (Google Chrome, Firefox, Safari).
To test the responsiveness: Right-click the page, click "Inspect", and drag the browser window to make it smaller/larger. You will see the images swap out seamlessly as you cross the 768px and 1200px breakpoints!

## Author
Created for a Web Development / HTML & CSS Course Assignment.