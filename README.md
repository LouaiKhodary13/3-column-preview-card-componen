# 3-Column Preview Card Component

A Frontend Mentor challenge solution — a responsive 3-column layout built with **HTML5** and **CSS3**, featuring clean structure, custom properties, and flexible responsiveness.  
This README documents the project structure, styling decisions, component behavior, and how to get started.

---

## 🧭 Table of Contents

- [Overview](#-overview)
- [Project Contents](#-project-contents)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

---

## 📌 Overview

This project is a solution to the **3-Column Preview Card Component** challenge on Frontend Mentor.  
It showcases a simple, responsive layout composed of three cards — **Sedans**, **SUVs**, and **Luxury** — each with its own color theme, icon, description, and CTA button.

The layout adapts smoothly from desktop horizontal alignment to mobile stacked view.

---

## 📂 Project Contents

Root-level structure:
3-column-preview-card-component/
├── index.html # Main HTML structure
├── style.css # Main CSS file (custom properties + layout)
├── README.md # Project documentation (this file)
├── images/ # Icons and design assets
└── design/ # Optional: design reference images from FEM

---

This project uses **clean, modular CSS** with:

- CSS Custom Properties (variables)
- A consistent reset and box-sizing approach
- Flexbox for alignment
- Responsive adjustments using media queries

### Key CSS Decisions

#### 1. **Color Variables (CSS Custom Properties)**

Defined in `:root` for easy theme management:

```css
:root {
  --prim-orange: hsl(31, 77%, 52%);
  --prim-cyan: hsl(184, 100%, 22%);
  --prim-dark-cyan: hsl(179, 100%, 13%);
  --neu-white: hsla(0, 0%, 100%, 0.75);
  --neu-gray: hsl(0, 0%, 95%);
}
```

These are used to color each card and ensure consistent styling across the project.

2. Typography

Google Fonts used:

Big Shoulders Display — headings

Lexend Deca — body text

Both imported at the top of style.css.

3. Layout

Flexbox is used for the 3-column structure:

main {
display: flex;
justify-content: center;
align-items: center;
flex-wrap: wrap;
}

4. Button Styling

CTA buttons change behavior on hover:
button:hover {
background-color: transparent;
color: var(--neu-gray);
}
Each card has its own button color for contrast.

5. Responsiveness

At screen widths under 844px, the design stacks:

@media only screen and (max-width: 844px) {
main {
flex-direction: column;
}
}
Card border-radius also adjusts for clean corners in mobile.

## Author

Louai Khodary
🔗 GitHub: [Profile](https://github.com/LouaiKhodary13)

🔗 Frontend Mentor: [Profile](https://www.frontendmentor.io/profile/LouaiKhodary13)

🔗 LinkedIn: [profile](https://www.linkedin.com/in/louai-khodary-b29347302/)

## Acknowledgments

Designs provided by Frontend Mentor.
