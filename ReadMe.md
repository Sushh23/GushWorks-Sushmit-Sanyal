Mangalam HDPE Pipes – Built to Last. Engineered to Perform.
A modern, responsive website for Mangalam’s HDPE Pipes & Solutions: featuring product galleries, dynamic carousels, pop-up forms, and a fully themed, modular CSS architecture.

🚀 Features
Sticky Navigation Bar: Persistent navigation as users scroll.

Product Gallery with Thumbnails & Zoom

Fully Responsive Design — mobile-first layouts.

Applications Carousel: Horizontal scroll with button arrows.

Downloadable Resources & Technical Specs

FAQ Accordion

Modal Pop-Up Requests (Catalogue & Quote forms with blurred background/close/ESC)

Contact Form

Reusable, BEM-friendly SCSS/CSS

All interactivity in script.js

📂 Folder Structure
text
/project-root/
│
├── index.html
├── new-style.css
├── script.js
├── /assets/
│     ├── (product images, logos, icons, etc.)
│
└── README.md   <-- (This file)

🛠️ Getting Started
1. Clone or Download This Project
bash
# Via git
git clone <your-repo-url>
# or download and extract .zip
2. File Structure
index.html – Main HTML page containing all major sections.

new-style.css – All core site styling, mobile and desktop, custom modal, and carousel layouts.

script.js – Carousel logic, modal pop-ups, FAQ toggles, and interaction enhancements.

/assets/ – Images (products, logos, icons, background textures).

No build tools required. All code is vanilla HTML, CSS, JS.

⚡ Usage
Simply open index.html in your web browser.

All assets are local for development/testing.
If using remote hosting, ensure asset URLs are correct or update as needed.

✨ Key Sections and Features
Header Navigation:
Sticky + main header with right-aligned menu.
Edit menu in <ul class="nav-menu">.

Product Showcase:
Carousel with previous/next arrows and clickable thumbnails.

Add product images in /assets/ and reference them in HTML.

Applications Carousel:
Move applications with arrow buttons.
Carousel is controlled by JS for sliding horizontally.

Versatile Modal Pop-ups:
Clicking “Request a Quote” or “Request Catalogue” shows a modal form (blurred dark background, closes with X or ESC).

Edit modal fields in the HTML (#catalogueModal).

All modal CSS and JS included—no dependencies.

Testimonials & Solutions:
Static and sliding testimonial cards.
Solution cards in the portfolio section can be edited or expanded as needed.

FAQ:
Accordion logic enabled in JS. Add more <div class="faq-item"> for new questions.

Contact/Resource Sections:
All forms and download buttons are presentational.
(Add backend endpoints as needed.)

💡 Editing & Extending
To add a new image or icon:
Place the image in /assets/ and reference it in your HTML/CSS.

To add more applications:
Copy an .application-card block inside the carousel in index.html.

To change contact info/text:
Edit the corresponding <section class="contact"> area.

Pop-Up Modal behavior:
Fully configured in script.js. You can add new triggers by:

Adding buttons with Request a Quote (JS picks them up automatically).

Styling:
Majority of colors, border-radius, shadows, etc., are in new-style.css.
Responsive breakpoints are included; modify as needed.

🪄 Customization
Fonts: Urbanist and Inter via Google Fonts.

Brand colors: Set in CSS variables and class definitions.

Animations: All CSS animations and transitions are at the end of the stylesheet.

📝 Attributions
Project developed for Mangalam HDPE Pipes.

Images belong to their respective copyright holders.

Google Fonts for typefaces.