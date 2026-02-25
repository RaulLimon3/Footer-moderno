# Responsive Footer - Level 2

A responsive footer built using a **Mobile First** approach, combining **CSS Grid, Flexbox, and CSS Custom Properties** to maintain a clean and scalable architecture.

This project is part of my Level 2 frontend practice focused on improving layout systems, responsive design, and code organization.

---

## 🚀 Technologies Used

- HTML5 (Semantic markup)
- CSS3
- CSS Grid
- Flexbox
- CSS Custom Properties (Variables)
- Mobile First methodology
- Media Queries

---

## 🧠 Development Approach

This project follows modern frontend best practices:

- 📱 Mobile First structure
- 📐 CSS Grid for the main column layout
- ↔️ Flexbox for horizontal alignment
- 🎨 Global design tokens (spacing, colors, typography)
- 📂 Modular CSS architecture:
  - `global.css`
  - `footer.css`

---

## 📂 Project Structure

```
10-footer-moderno/
│
├── index.html
│
├── assets/
│   └── img/
│
├── css/
│   ├── main.css
│   ├── base/
│   │   ├── resets.css
│   │   ├── variables.css
│   │   └── globals.css
│   │
│   └── layout/
│       └── gallery.css
│
└── README.md
```

---

## 🏗 Layout Architecture

### 🔹 Footer Structure

- `.footer-container` → Main wrapper
- `.footer__heading` → Logo / Title section
- `.footer__information` → Grid-based columns
- `.footer__addtion-information` → Copyright + social icons

### 🔹 Layout Systems Used

- **CSS Grid** → Column distribution
- **Flexbox** → Alignment and spacing control

---

## 📱 Responsive Behavior

### Mobile (default)
- Single column layout
- Centered content

### Tablet (≥ 768px)
- 3-column grid
- Bottom section aligned horizontally

### Desktop (≥ 1024px)
- 6-column grid
- Structured professional layout

---

## 🎯 Project Goals

- Practice layout architecture
- Improve Grid + Flexbox combination
- Apply real-world responsive design
- Maintain clean and scalable CSS structure

---

## 📸 Preview

![Mobil preview 1](./assets/img/mobil1-preview.png)
![Mobil preview 2](./assets/img/mobil2-preview.png)
![Tablet preview](./assets/img/tablet-preview.png)
![Desktop preview](./assets/img/desktop-preview.png)

---

## 📈 Key Learnings

- When to use Grid vs Flexbox
- How to structure a reusable component
- Scaling layouts with a Mobile First approach
- The importance of CSS variables
- Modular stylesheet organization

---

## 🔮 Future Improvements

- Accessibility improvements (`:focus-visible`)
- Smoother transitions and hover effects
- Typography refinement
- Converting into a reusable UI component

---

## 🧪 Versioning

This project follows a simple versioning system:

| Version | Description |
|--------|-------------|
| v1.0 | Initial stable version with full responsive layout |
| v2.0 *(planned)* | CSS refactor using `clamp()`, CSS variables, fluid units and reduced media queries |

---

## 👨‍💻 Author

Developed by **Raúl Limón**  
Frontend Developer in progress 🚀

- GitHub: [RaulLimon3](https://github.com/RaulLimon3)  
- LinkedIn: https://www.linkedin.com/in/raul-limon-garcia/

---

### ⭐ Part of My CSS Mastery Roadmap
This project is one of several mini-projects focused on mastering layout and responsive design.

---

## 🧩 Development Stages

The v1.0 release was built in three internal stages:

- v1: Base HTML structure
- v2: Visual styling and UI design
- v3: Responsive layout