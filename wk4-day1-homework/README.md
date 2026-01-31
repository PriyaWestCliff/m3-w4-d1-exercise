# Module 3 – Week 4 Day 1 LESS Homework

This project demonstrates the use of LESS (CSS Preprocessor) by converting the provided CSS (from `stylecss.png`) into modular LESS files and compiling them into CSS.

## 📌 Assignment Objective
- Convert the CSS shown in `stylecss.png` into LESS
- Apply core LESS principles as taught in class


## LESS Concepts Used
The following LESS principles were implemented as required:
- **Variables** (colors and fonts)
- **Nesting** (structured selectors)
- **Import** (modular LESS files)
- **Mixin** (reusable style blocks)


- `index.html` was **not modified**
- Provided CSS files (`bootstrap.min.css` and `responsive.css`) were **not modified**
- Styling was generated only by compiling LESS into `style.css`


## 🛠 LESS Files Description
- **colors.less**  
  Contains all color variables used throughout the project

- **fonts.less**  
  Contains font imports and font-related variables

- **racing.less**  
  Main LESS file that:
  - imports colors and fonts
  - uses variables, nesting, and mixins
  - compiles into `style.css`

---

## ▶️ How to Compile LESS
LESS is installed locally.  
Run the following command from the project root:

```bash
npx lessc less/racing.less css/style.css
