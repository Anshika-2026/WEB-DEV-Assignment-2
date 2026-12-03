# My Portfolio - Styled Personal Portfolio Website (Anshika Tyagi)

A single-page styled personal portfolio website built with HTML5 and external CSS3, featuring a clean blue-and-white card-based UI theme (`#2563eb` primary accent on a `#f4f4f4` light background) with Google Fonts (`Poppins`).

## Sections Implemented

* **Header & Sticky Navigation Bar:** Features the main title ("My Portfolio") and a sticky top navigation menu (`position: sticky`) with smooth scrolling links to **About**, **Skills**, **Projects**, and **Contact**.
* **About Me Section:** Displays a circular profile photo (`border-radius: 50%`) with a blue border alongside a short personal introduction.
* **My Skills Section:** A styled data table listing technical skills (HTML, CSS, JavaScript) and proficiency levels with alternating row colors and hover effects.
* **My Projects Section:** Showcases mini web development projects inside distinct project cards with left accent borders and subtle hover transitions.
* **Contact Me Section:** An interactive contact form with inputs for Name, Email, Message, and a styled Submit button.
* **Floating Back-to-Top Button & Footer:** Includes a fixed bottom-right `⬆ Back to Top` button (`position: fixed`) for quick navigation and a styled footer bar.

## Layout Techniques & Responsiveness Used

* **Main Layout Techniques:**
  * **Card-Based Box Model Layout:** Content sections are wrapped in centered `.card` containers (`max-width: 1000px`, `margin: 35px auto`) with padding, rounded corners (`border-radius: 10px`), and soft drop shadows (`box-shadow`).
  * **CSS Positioning:** Uses `position: sticky` for the top navigation bar, `position: fixed` for the floating "Back to Top" button, and `scroll-behavior: smooth` for seamless anchor navigation.
  * **Typography & Styling:** Imports the `Poppins` font family from Google Fonts and applies CSS pseudo-classes (`:hover`, `:nth-child(even)`) for interactive table rows and project cards.
* **Breakpoints & Fluid Sizing:**
  * Uses fluid container sizing (`max-width: 1000px` and `width: 100%` on tables) so content adapts naturally across desktop and smaller viewports without explicit `@media` breakpoints.

## How to Open Locally

1. Download or clone this repository to your computer.
2. Ensure both `index.html` and `style.css` are in the same folder.
3. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox), or open the folder in VS Code and run it with **Live Server**.

## Links

* **Live Website:** [View Live Website] https://anshika-2026.github.io/WEB-DEV-Assignment-2/Assignment%202/

