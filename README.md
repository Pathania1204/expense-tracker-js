# expense-tracker-js
# Smart Expense & Budget Tracker (HTML5, CSS3, JavaScript)

A responsive, zero-dependency personal finance and transaction management web application built using semantic **HTML5**, modern **CSS3**, and vanilla **ES6+ JavaScript**.

## Features
- **Real-Time Balance Calculation:** Dynamically computes Net Balance, Total Income, and Total Expenses using JavaScript array methods (`filter` and `reduce`).
- **Instant Search & Type Filtering:** Filter transaction history in real time by keyword or category (`All`, `Income`, `Expense`).
- **Client-Side Persistence:** Uses the browser `localStorage` API so user transactions persist across page reloads.
- **XSS-Safe DOM Rendering & Validation:** Sanitizes user-entered descriptions before rendering to the DOM and enforces HTML5 + JS numeric input validation.
- **Responsive Design:** Built with CSS Custom Properties, CSS Grid, Flexbox, and mobile breakpoints.

## Technologies Used
- **HTML5:** Semantic landmarks (`<main>`, `<header>`, `<section>`), accessible ARIA labels, and built-in form validation.
- **CSS3:** CSS Variables (`:root`), CSS Grid, Flexbox, and responsive media queries.
- **JavaScript (ES6+):** Event delegation/listeners, DOM manipulation, JSON serialization, and `localStorage`.

## How to Run
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (no build tools or server setup required).
