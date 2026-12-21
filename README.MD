Amazon Homepage UI Clone

A responsive front-end clone of the Amazon homepage built using pure HTML, Tailwind CSS, and vanilla JavaScript. This project focuses on recreating the layout, visual design, and core interactive components like the hero carousel and product pagination.

Features

Responsive Navbar: Search bar, delivery location indicator, account links, and shopping cart icon styled with Tailwind CSS.

Hero Carousel: Interactive image slider implemented with vanilla JavaScript for navigating featured banners.

Product Grid & Pagination: Organized product cards with JavaScript-powered pagination controls to cycle through items.

Footer Section: Multi-column footer mirroring Amazon's link categories and back-to-top navigation.

Lightweight & Fast: No heavy frameworks—just clean HTML, utility-first Tailwind CSS, and minimal JS.

Tech Stack

HTML5 – Semantic page structure

Tailwind CSS – Utility-first styling and responsive layout

JavaScript (ES6+) – Carousel sliding and pagination logic

Project Structure

├── index.html          # Main homepage markup
├── script.js           # JavaScript for carousel and pagination
├── assets/             # Product and banner images
└── README.md           # Project documentation


Getting Started

Clone the repository:

git clone https://github.com/your-username/amazon-ui-clone.git


Open the project folder:

cd amazon-ui-clone


Run locally:

Open index.html directly in your browser, or

Use a live server (such as Live Server or Five Server) for automatic browser reloading when you make edits.

Tailwind CSS Setup

If you are using the Tailwind Play CDN, no build step is required—just open index.html.

If you are using a local Tailwind CLI build, run the watch command while developing:

npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch


Future Improvements

Add functional search filtering and category dropdowns

Implement a working shopping cart drawer using localStorage

Enhance mobile menu responsiveness and touch-swipe support for the carousel

Disclaimer

This project is created purely for educational and portfolio purposes. It is not affiliated with, endorsed by, or connected to Amazon.com, Inc.