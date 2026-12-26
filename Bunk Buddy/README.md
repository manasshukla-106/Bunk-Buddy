<div align="center">

# 🗓️ Bunk Buddy

### Smart Attendance Tracker & Safe Bunk Calculator

**Know exactly where you stand, track multiple subjects, and calculate how many classes you can afford to skip.**

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Overview

**Bunk Buddy** is a sleek, responsive, and completely self-contained single-page web application designed for students to track their academic attendance percentages. By automating the calculations behind the mandatory **75% attendance rule**, Bunk Buddy helps students manage their schedules with clarity and confidence.

Built entirely using **Vanilla JavaScript (ES6+)**, **HTML5**, and modern **CSS3 with Glassmorphism**, the app requires zero external dependencies, no server-side setup, and loads instantly in any modern web browser.

---

## ✨ Features

| Feature | Description |
|---|---|
| **📊 Attendance Gauge** | A dynamic, circular SVG progress meter that turns from Red (Recovery Zone) to Green (Safe Zone) depending on status. |
| **🛠️ Safe Zone Indicator** | Instantly calculates how many subsequent classes can be safely skipped (bunked) without dropping below 75%. |
| **💪 Recovery Zone Plan** | Calculates the exact, consecutive number of classes a student must attend to pull their attendance back up to 75%. |
| **📚 Multi-Subject Tracker** | Add individual subjects with custom names, classes attended, and classes held. Add or remove cards dynamically. |
| **🔍 Real-Time Per-Field Validation** | Displays inline, intuitive error messages for missing fields, decimal/non-integer entries, or when attended classes exceed total classes. |
| **🧹 One-Click Form Reset** | Effortlessly reset inputs, clear validation states, wipe all subject cards, and bring the UI back to a clean slate. |
| **🎨 Responsive Glassmorphic UI** | Clean, mobile-friendly cards, high-contrast typography (Inter font), smooth hover transformations, and a gorgeous animated gradient background. |

---

## 🛠️ Tech Stack

```
Frontend       HTML5 · CSS3 (Variables, Flexbox, Grid, Multi-Layer Blur)
Logic          Vanilla JavaScript (ES6+, Functional Event Binding, Math Engines)
SVG Engine     Dynamic SVG stroke-dashoffset rendering for progress gauge
Icons          Native Unicode Emojis (Zero-weight asset-free load)
Dev Tools      VS Code · Git
```

---

## 📂 Project Structure

```
Bunk Buddy/
├── index.html              # Core application (Layout, Styles, Calculations, UI Logic)
├── test_buttons.html       # Sandbox and event trigger test environment
└── README.md               # Documentation
```

---

## 🚀 Getting Started

No installation, complex builds, or compilation required! 

### 1. Clone the Repository

```bash
git clone https://github.com/manasshukla-106/AscentLabs_BunkBuddy.git
cd AscentLabs_BunkBuddy
```

### 2. Run the App

#### Option A: Direct Launch (Recommended)
Simply double-click the `index.html` file or drag-and-drop it into any modern web browser (Chrome, Safari, Firefox, Edge).

#### Option B: Local Web Server
If you want to serve it locally using Node or Python:

Using Node.js:
```bash
npx http-server -p 3001
```

Using Python:
```bash
python -m http.server 3001
```

Access the app at **`http://localhost:3001`**.

---

## 📄 Mathematical Logic & Core Algorithms

Bunk Buddy is powered by highly targeted, algebraic formulas designed around a target benchmark of $75\%$ (or a ratio of $\frac{3}{4}$).

Let $A = \text{classes attended}$ and $T = \text{classes held (total)}$.

### 1. Safe Bunks Calculation (Above 75%)
If your current attendance ratio is $\ge 0.75$, Bunk Buddy calculates the maximum number of consecutive upcoming classes you can safely skip ($x$) before falling below 75%. 
After bunking $x$ classes, the attended count remains $A$, but the total count becomes $T + x$.

$$\frac{A}{T + x} \ge \frac{3}{4}$$

$$4A \ge 3(T + x)$$

$$4A \ge 3T + 3x$$

$$3x \le 4A - 3T$$

$$x \le \frac{4A - 3T}{3}$$

Therefore, the maximum safe bunks is:

$$\text{Safe Bunks} = \left\lfloor \frac{4A - 3T}{3} \right\rfloor$$

### 2. Recovery Class Calculation (Below 75%)
If your current attendance ratio is $< 0.75$, Bunk Buddy calculates the minimum number of consecutive classes you must attend ($y$) to reach the $75\%$ threshold.
Attending $y$ classes consecutively increases both the attended and total class counts by $y$.

$$\frac{A + y}{T + y} \ge \frac{3}{4}$$

$$4(A + y) \ge 3(T + y)$$

$$4A + 4y \ge 3T + 3y$$

$$y \ge 3T - 4A$$

Therefore, the minimum required consecutive attendances is:

$$\text{Recovery Attendances} = \max(0, 3T - 4A)$$

These formulas are computed efficiently in pure JS and mapped to real-time status card outputs.

---

## 🖼️ Screenshots

### Attendance Result
<img width="715" height="697" alt="Screenshot 2026-12-10 141958" src="https://github.com/user-attachments/assets/4a39350a-b7c3-4ba4-bacc-250120f4181e" />
<img width="696" height="632" alt="Screenshot 2026-12-10 142010" src="https://github.com/user-attachments/assets/a3ee0431-10a7-42b7-a21d-ca2c0badf832" />

### Multiple Subjects Card View
<img width="685" height="606" alt="Screenshot 2026-12-10 142125" src="https://github.com/user-attachments/assets/7dd5a83e-42d2-474c-851e-42d7c764692c" />
<img width="696" height="556" alt="Screenshot 2026-12-10 142136" src="https://github.com/user-attachments/assets/117507f9-b608-44ae-b3f3-baffec167e41" />

---

## 🛡️ Robust Validation & Edge-Case Safeguards

Bunk Buddy is built with meticulous error boundaries on inputs:
- **Empty Field Catching:** Highlight the border and block action before calculations try to run on null values.
- **Negative Value Restraints:** Attended class validation is strictly kept to non-negative counts.
- **Whole Number Restraints:** Enforces integer-only counts through `Number.isInteger()`, gracefully returning friendly warning alerts instead of mathematical anomalies.
- **Logic Bounds check:** Instantly rejects runs where $A > T$, preventing the impossibility of attending more classes than those actually held.
- **Division-by-Zero Protection:** Prevents math overflows when total classes are entered as 0 or empty.

---

## 📁 License

MIT © 2026 — Free to use, modify, distribute, and learn from.

---

<div align="center">

**Built with ❤️ using Vanilla JS · HTML5 · CSS3**

*For bugs, queries, or PR contributions, please open an issue or pull request.*

</div>