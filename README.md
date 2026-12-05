# CampusCart: University Student Marketplace

**Tagline:** Your Campus. Your Marketplace.

## 1. Project Overview
CampusCart is a four-page marketplace website where university students buy and sell
academic books, second-hand laptops, hostel essentials, stationery and accessories.
It is built with **HTML5 and CSS3 only. No JavaScript is used anywhere in the project.**

## 2. Problem Statement
Students spend heavily on textbooks, electronics and hostel items that are used for a
single semester. General marketplaces are crowded and not student-focused, so affordable
reuse of products within a campus community is difficult.

## 3. Project Objectives
- Design a professional, responsive e-commerce style interface using only HTML5 and CSS3.
- Provide clear product discovery through categories and CSS-only filtering.
- Offer forms for listing items, sending order inquiries and contacting support.
- Apply a consistent orange-to-purple visual identity with reusable CSS.
- Keep the whole project within a 1,000-line collective limit.

## 4. Target Audience
University students (buyers and sellers), hostel residents, and student societies.

## 5. Technologies Used
| Technology | Use |
|---|---|
| HTML5 | Semantic structure, forms, validation attributes, `details` accordions |
| CSS3 | Grid, Flexbox, variables, transitions, keyframes, pseudo-elements, media queries |
| SVG | Locally stored product illustrations |

No frameworks, libraries, Bootstrap, Tailwind, jQuery, PHP or any script file.

## 6. Website Features
- Orange-to-purple gradient hero with floating statistics cards and decorative shapes.
- Product cards with image zoom, elevation on hover, condition and category badges.
- CSS-only dropdown menu, animated nav underline and responsive hamburger menu (checkbox).
- CSS-only category filter on the marketplace (radio buttons and sibling selectors).
- CSS-only FAQ accordion using `details` and `summary`.
- HTML validation: required fields, email and phone patterns, minimum lengths, number limits.
- Smooth scrolling, visible focus states, reduced-motion support.

## 7. Page Descriptions
**index.html (Home):** navigation, hero, six popular products, five category cards,
"Why Choose CampusCart?", promotional banner and footer.

**marketplace.html:** search-style field (visual only), category filter tabs and 20
product cards grouped into five categories. Category links such as
`marketplace.html#books` jump straight to a section.

**sell.html:** a Sell Your Item form, a Purchase / Order Inquiry form and a static
order-summary guide (Item Total = Price x Quantity, Grand Total = Item Total + Charges).

**contact.html:** contact form, support details, social links and five FAQs.

## 8. Project Folder Structure
```
CampusCart/
├── index.html
├── marketplace.html
├── sell.html
├── contact.html
├── css/
│   └── style.css
├── images/
│   ├── hero/         campus-stall.svg
│   ├── books/        data-structures, calculus, programming, notes
│   ├── electronics/  laptop, keyboard, mouse, headphones
│   ├── hostel/       lamp, kettle, study-table, bedsheets
│   ├── stationery/   notebooks, calculator, pens, drawing-set
│   └── accessories/  backpack, water-bottle, watch, desk-organizer
└── README.md
```

## 9. Installation Instructions
1. Download or extract `CampusCart.zip`.
2. Keep the folder structure unchanged so relative paths keep working.
3. No installation, server, database or internet connection is required.

## 10. How to Run the Project
Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari) by double-clicking
it. Use the navigation bar to visit the other pages.

## 11. Image Sources and Credits
Photo websites (Unsplash and Pexels) could not be reached while the project was built, so
**no third-party photographs are used.** All 21 images are original flat-style SVG
illustrations created for this project and stored locally in `images/`. They need no
attribution. To use real photographs, save them in the matching folder and change the
`src` in the HTML; if Unsplash or Pexels photos are added, list the photographer
and link here, as their licenses request.

## 12. Technical Limitations
- **No real search:** the search field is visual only. Text search needs a script or backend.
- **CSS-only filtering** works for the five fixed categories, not for free text or price.
- **Forms** use `mailto:` and open the user's email app. Nothing is saved on a server, and
  an image file cannot be uploaded, so an image URL field is provided.
- **No accounts:** Sign In / Join opens an email to the placeholder address.
- **Static prices:** totals cannot be calculated automatically. The order summary is a
  fixed example and the seller confirms the final amount.
- Product names, sellers, prices, statistics, emails and phone numbers are sample data.
- The `:user-invalid` field styling needs a recent browser, but validation works without it.

## 13. Future Improvements
- Add a backend for accounts, listings and real search.
- Add a script-driven cart with automatic totals and secure online payment.
- Add university-email verification, seller ratings and in-app messaging.

## 14. Academic Project Information
- Project: CampusCart, University Student Marketplace
- Course / Instructor: Sir Zohaib
- Student name and ID: Sarem Iftikhar(26F-0024),Sudaifah Asif(26F-0030),Syed Fahad Ahmed Bokhari(26F-0008)
- Submission date: 06/12/2026
