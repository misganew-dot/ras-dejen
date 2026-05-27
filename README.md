# ⛰️ Ras Dejen Visitor Registration & Information Portal

> **A Secure, Interactive, and Fully Responsive Tourism Web Platform Dedicated to Ethiopia's Highest Peak.**

---

## 🌐 Live Demo & Deployment
Experience the fully functional web application live in your browser:
🔗 **[Launch Ras Dejen Portal](https://misganew-dot.github.io/ras-dejen/ras-dejen/)**

---

## ✨ Core Engineering Features

### 1. 🌐 Dual-Language Input Architecture
* Built an intelligent validation engine that processes inputs in both **Ethiopic (አማርኛ)** and **Latin (English)** scripts.
* Utilizes customized client-side Regular Expressions (Regex) to dynamically match character sets based on user interaction.

### 2. 🛡️ Robust Anti-Spam & Keyboard-Mash Protection
* **Mashing Filter:** Restricts repetitive, invalid character sequences (e.g., "asdfasdf" or "ንንንንን").
* **Strict Email Validation:** Implements a strict pattern matching algorithm that rejects fake or broken email chains.

### 3. ⚡ Dynamic DOM State Manipulation
* Replaced heavy backend redirects with pure JavaScript state handling.
* Upon successful form submission, the system fluidly hides the registration UI component and unlocks the immersive historical database section seamlessly.

---

## 🛠️ Technology Stack & Architecture

* **Frontend Structure:** `HTML5` (Semantic architecture for better SEO and structural accessibility)
* **Design & Layout:** `CSS3` (Advanced Flexbox, custom form controls, and CSS variables for smooth color palettes)
* **Core Logic Engine:** `JavaScript (ES6+)` (Real-time Event Listeners, Custom Regex Validation Patterns, and DOM manipulation)

---

## 📂 Repository File Structure

```text
├── ras-dejen/
│   ├── index.html   # Main entrance portal and historical content layout
│   ├── style.css    # Responsive layouts, typography, and custom animations
│   └── script.js    # Security validation engine and layout switcher logic
└── README.md        # Documentation and project overview
