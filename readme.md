# Expo – Predictable Pricing Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A modern, responsive SaaS pricing page UI inspired by Expo, built with semantic HTML5, custom CSS3 variables, CSS Grid/Flexbox, and vanilla JavaScript.

🔗 **Live Demo:** [View Live Site](https://your-username.github.io/your-repo-name/) *(Update this link after enabling GitHub Pages)*

---

## 📋 Overview

This single-file web application (`index.html`) showcases a sleek dark-mode pricing interface featuring four distinct subscription tiers (**Free**, **Starter**, **Production**, and **Enterprise**). It includes interactive UI elements such as expandable feature accordions and a live promotional countdown timer.

## ✨ Key Features

* **Dark Mode UI & CSS Variables:** Uses a clean `:root` color palette (`--bg`, `--card-bg`, `--sale-green`, etc.) for consistent theming and easy customization.
* **Sticky Navigation Bar:** Includes a brand SVG logo, navigation links, GitHub star badge, notification icon, and user avatar.
* **Responsive 4-Column Pricing Grid:**
  * **Desktop (`> 960px`):** 4 equal-height columns using CSS Grid (`repeat(4, 1fr)`).
  * **Tablet (`≤ 960px`):** 2-column grid layout.
  * **Mobile (`≤ 560px`):** Single-column stacked layout with simplified navigation.
* **Promotional Sale Card (Production Tier):**
  * Highlighted with a subtle green accent border and top gradient glow.
  * Displays original strikethrough pricing (`$899`), discounted pricing (`$199`), and a `67% OFF` badge.
  * **Live Countdown Timer:** Dynamically calculates the remaining hours, minutes, and seconds until local midnight, updating every second with a subtle flash animation.
* **Interactive Feature Accordions:** Each pricing card displays 4 core features by default with a **"Show more / Show less"** toggle button that smoothly expands additional tier benefits.

## 🛠️ Technologies Used

* **HTML5:** Semantic structure and inline SVG icons.
* **CSS3:** Custom properties, Flexbox, CSS Grid, keyframe animations, and responsive media queries.
* **Google Fonts:** `Inter` typeface (weights 400–900).
* **Vanilla JavaScript:** DOM manipulation for accordion toggles (`toggleFeatures`) and real-time countdown logic.

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Run Locally
Because this project is completely self-contained with zero build steps or external dependencies (aside from Google Fonts), you can open `index.html` directly in your browser or run a local server:

```bash
# Using Python
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

### 3. Deploy to GitHub Pages
1. Go to your repository **Settings** > **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder, then click **Save**.

## 📂 Project Structure

```text
├── index.html   # Complete HTML, CSS, and JavaScript implementation
└── README.md    # Project documentation
```

## 🔍 Customization & Notes

* **Theme Colors:** Edit the CSS custom properties inside `:root` at the top of `index.html` to quickly adjust accent colors, backgrounds, or borders.
* **Countdown Target:** The timer in the `<script>` tag currently resets daily at local midnight (`24:00:00`). You can replace `midnight` with a fixed `new Date('YYYY-MM-DDTHH:MM:SS')` for a specific campaign deadline.
* **Discount Label:** On the Production card, `$899` discounted to `$199` is mathematically `~78% OFF` (whereas `$599` to `$199` equals `67% OFF`). Update the badge text or original price if exact math is needed.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).