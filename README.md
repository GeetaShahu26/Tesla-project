
# 🌸 Blossoming Flower Animation

A pure CSS animation of a elegant flower transitioning from a closed bud to a fully blossomed state. This project demonstrates advanced CSS techniques including keyframes, transforms, and clever use of variables to create a smooth and performant visual effect.

![Blossoming Flower Animation](https://via.placeholder.com/800x500/FFB6C1/FFFFFF?text=Blossoming+Flower+Animation) 
*(Replace this with a direct link to a GIF/video of your animation once deployed)*

## ✨ Features

*   **Pure CSS Magic:** The entire animation is driven by CSS3 `@keyframes` and the `transform` property—no JavaScript required for the core effect.
*   **Smooth Performance:** Optimized using GPU-accelerated properties (`transform`, `opacity`) for a buttery-smooth 60 FPS experience.
*   **Fully Responsive:** The flower scales gracefully to look great on all device sizes.
*   **Clean Code:** Well-structured and commented HTML & CSS for easy understanding and customization.
*   **Customizable:** Easily change the color, number of petals, animation speed, and size through CSS variables.

## 🚀 Live Demo

See the flower blossom live here:  
**[https://your-username.github.io/blossoming-flower-animation](https://your-username.github.io/blossoming-flower-animation)**  
*(Replace with your actual deployment link, e.g., from GitHub Pages, Netlify, or Vercel)*

## 🛠️ How It Works

The animation is achieved through a combination of CSS properties:

1.  **Structure:** Each petal is a separate `<div>` element, absolutely positioned within a central container.
2.  **Transform Origin:** The critical `transform-origin: center bottom;` property ensures each petal rotates and scales from its base, mimicking natural growth.
3.  **Keyframes Animation:** The `blossom` animation handles three properties simultaneously:
    *   `rotate`: Moves each petal from a closed position to its final place in the circle.
    *   `scale`: Grows the petal from a tiny bud to its full size.
    *   `opacity`: Fades the petal in for a softer, more natural appearance.
4.  **Staggering:** A calculated animation delay (`calc(var(--i) * 0.1s)`) applied to each petal creates the sequential, staggered blossoming effect.

## 📁 Project Structure

```
blossoming-flower-animation/
│
├── index.html          # The main HTML file
├── styles.css          # The stylesheet containing all animations and styles
└── README.md           # This file
```

## 🧪 Running Locally

Want to run this project on your own machine? It's simple!

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/blossoming-flower-animation.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd blossoming-flower-animation
    ```
3.  **Open `index.html` in your browser:**
    *   Simply double-click the file, or
    *   Use a local server (e.g., with Live Server in VSCode, or Python's `python -m http.server`).

## 🎨 Customization

You can easily customize the flower by changing the CSS variables in the `:root` selector within `styles.css`:

```css
:root {
    --petal-count: 8;           /* Change the number of petals */
    --petal-color: #ff6b6b;     /* Change the petal color */
    --petal-color-center: #ff8e8e; /* Gradient center color */
    --animation-duration: 0.5s; /* Speed of the blossom animation */
    --flower-size: 30vmin;      /* Overall size of the flower (responsive) */
    --center-color: #ffd166;    /* Color of the flower's center */
}
```

## 🌐 Browser Compatibility

This animation works best in modern browsers that fully support CSS3 Transforms and Keyframes:
*   Chrome (≥ 43)
*   Firefox (≥ 16)
*   Safari (≥ 9)
*   Edge (≥ 12)

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

### 💡 Inspiration

This project was created to explore the power and elegance of CSS animations, proving that complex and beautiful motion graphics can be built without heavy JavaScript libraries.