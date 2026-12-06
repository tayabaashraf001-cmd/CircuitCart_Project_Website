# CircuitCart - ICT E-Commerce Website (HTML & CSS)

A static, responsive four-page e-commerce demo for an imaginary maker-electronics store.

## Project Members
- Tayyaba Ashraf — 26F-0625
- Tayyaba Shakeel — 26F-0601
- Sania Khurram — 26F-0592

## Pages
- `index.html` - Home / landing page with UNO R3 featured product
- `products.html` - Product catalog with eight product cards
- `about.html` - Store story, mission, vision, and reasons to choose the store
- `contact.html` - Demo contact details, front-end form layout, and FAQs

## Stylesheets
Each page has its own CSS file as required:
- `css/home.css`
- `css/products.css`
- `css/about.css`
- `css/contact.css`

## Assets
- `assets/images/` contains original SVG illustrations used by the pages.
- `assets/CircuitCart_Assets_Preview.pdf` is a printable visual catalog of those illustrations.

**Important:** The SVG files are the actual images referenced by the website. A PDF is a preview/catalog and cannot be used as an ordinary `<img>` source in the HTML. Keep the `assets` folder in its current location.

## Run in VS Code
1. Extract the ZIP folder.
2. Open the `CircuitCart_Project` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the Live Server extension if it is available.
4. Use the navigation menu to open the other three pages.

## Project limitations (HTML + CSS only)
- The website is static and does not have a database or backend.
- The enquiry form is a visual front-end demonstration. Its button is intentionally non-submitting because the project uses HTML and CSS only; it does not send or store messages.
- There is no real cart, checkout, payment, login, or order processing.
- Sample prices and contact details are fictional demonstration content.
- Product names describe common development-board families; this demo store is fictional and is not presented as an official manufacturer store.

## Suggested viva explanation
The website uses semantic HTML for page structure and separate CSS files for page-specific styling. CSS Grid and Flexbox create layouts, media queries make the pages responsive, and SVG images provide scalable product illustrations. No JavaScript is used, in line with the HTML/CSS-only requirement.
