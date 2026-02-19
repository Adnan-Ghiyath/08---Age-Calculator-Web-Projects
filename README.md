# 📅 Age Calculator

A fully client-side Age Calculator built with pure HTML, CSS, and JavaScript. Calculate your **exact age** in years, months, and days — with next birthday countdown and total days lived, all with accurate calendar math.

---

## ✨ Features

- 🎂 **Exact Age** — Years, months, and days using real calendar rules
- 📆 **Next Birthday Countdown** — Days remaining until your next birthday
- 🔢 **Total Days Lived** — Approximate total days you've been alive
- ✅ **Input Validation** — Rejects future dates and invalid years
- ⌨️ **Keyboard Support** — Press `Enter` to calculate instantly
- 🎨 **Modern Dark UI** — Gradient background with clean card layout
- 📱 **Responsive** — Works on mobile and desktop

---

## 🚀 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/Adnan-Ghiyath/Certificate-generator.git
   ```
2. Open `Age Calculator.html` in your browser — no server needed
3. Select your **birth date** from the date picker
4. Click **Calculate Age** or press `Enter`
5. View your exact age + next birthday countdown

---

## 📁 Project Structure

```
Age Calculator.html    # HTML structure + all CSS styles
Js.js                  # Age calculation logic and UI events
```

---

## ⚙️ How It Works

The app uses **real calendar math** — not just milliseconds:

```
Birth Date selected
      ↓
Compare year / month / day parts
      ↓
If days < 0 → borrow days from previous month
If months < 0 → borrow months from previous year
      ↓
Display: Years | Months | Days
      ↓
Calculate next birthday date + days remaining
```

**Key JavaScript concepts used:**
- Manual date arithmetic (no libraries)
- Leap year and variable month length handling
- `toLocaleDateString()` for readable date formatting
- DOM manipulation + input validation

---

## 🛠️ Built With

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

- Pure Vanilla JavaScript
- Zero dependencies — no npm, no frameworks
- CSS variables for clean theming

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Calculate age |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Made with ❤️ by [Adnan-Ghiyath](https://github.com/Adnan-Ghiyath)
