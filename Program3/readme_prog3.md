# Continuous Probability Distributions: Industry Applications

An interactive, browser-based learning tool built for undergraduate **AI & Machine Learning (AIML)** students. Instead of staring at static textbook formulas, you can tweak parameters in real time, watch probability density curves reshape on the fly, and see how core statistical distributions solve real engineering problems.

---

## What’s Inside

The app is organized into a beginner-friendly overview page and three hands-on industry modules:

### 1. Normal Distribution — Manufacturing Quality Control *(Live)*
* **The Scenario:** A CNC machining line produces steel drive shafts with a target diameter of `10.00 mm` ($\mu = 10\text{ mm}$, $\sigma = 0.05\text{ mm}$) and tolerance limits between `9.90 mm` and `10.10 mm`.
* **What You Can Do:** Adjust the process mean ($\mu$), standard deviation ($\sigma$), specification limits (LSL/USL), and a test diameter $x$ using synchronized sliders or direct numeric inputs, or test quick presets like *High Precision* and *Tool Drift*.
* **What It Calculates:** Evaluates the probability density $f(x)$, acceptable yield $P(\text{LSL} \le X \le \text{USL})$, undersized/oversized defect probabilities, and expected defective units per 1,000 shafts—paired with a color-coded bell curve and plain-language quality control takeaways.

### 2. Exponential Distribution — Cloud Request Inter-arrival Time *(Live)*
* **The Scenario:** An AI inference microservice receives API calls via a constant-rate Poisson arrival process ($\lambda = 12\text{ requests/min}$).
* **What You Can Do:** Change the arrival rate ($\lambda$ in requests/min), waiting threshold ($t$ in seconds), and conditional interval bounds ($t_1, t_2$), with automatic unit conversions between minutes and seconds.
* **What It Calculates:** Computes mean inter-arrival time ($1/\lambda$), variance ($1/\lambda^2$), $P(T \le t)$, $P(T > t)$, and the memoryless conditional probability $P(T > t_2 \mid T > t_1)$—complete with a toggleable shaded density plot and an intuitive breakdown of why the distribution has "no memory" of past wait times.

### 3. Central Limit Theorem — Warehouse Processing Time *(UI Layout Ready)*
* **The Scenario:** Modeling average fulfillment times across sample batches of warehouse orders to show how sample means converge toward a Normal distribution regardless of the underlying distribution shape.
* **Status:** Page structure, controls, formulas, and schematic canvas are in place; full Monte Carlo/analytical sampling calculations are up next.

---

## Tech Stack & Architecture

* **Zero Build Step:** Everything runs directly in the browser from a single self-contained `index.html` file—no `npm install`, bundlers, or backend servers needed.
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) via CDN for a clean, responsive layout across desktop and mobile screens.
* **Numerical Engine & Charts:** Pure, lightweight JavaScript implementations of the Normal PDF/CDF (using the Abramowitz & Stegun approximation) and Exponential PDF/CDF, rendered on responsive HiDPI HTML5 `<canvas>` elements.

---

## Getting Started

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/your-username/continuous-probability-distributions.git
   ```
2. **Open the app:** Double-click `index.html` (or serve it with VS Code Live Server / `python -m http.server`) in any modern web browser.

---

## Project Structure

```text
├── index.html   # Complete interactive web application (UI, math engine, and canvas charts)
└── README.md    # Project overview and usage guide
```

---

## Roadmap

- [x] Responsive navigation and Home overview primer
- [x] **Module 1:** Normal Distribution PDF/CDF engine, input validation, and 3-region shaded bell curve
- [x] **Module 2:** Exponential Distribution engine, unit conversion, memoryless property demo, and dynamic PDF chart
- [ ] **Module 3:** Full interactive simulation and calculations for the Central Limit Theorem module
