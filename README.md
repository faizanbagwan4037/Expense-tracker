# Expense Tracker

A simple, beginner-friendly expense tracker built with plain HTML, CSS and JavaScript. No frameworks, no libraries, no build step. Everything lives in one file, `index.html`.

![Screenshot](screenshot.png)

**Live demo:** https://faizanbagwan4037.github.io/Expense-tracker/

## Features

- Add expenses with a name, amount (₹), category (Food, Travel, Bills, Other) and date
- Live **Total Spent** for the selected month
- **Monthly budget**: the total turns red when you go over, and shows how much is left
- **Month filter** to look at any month's expenses
- **Category breakdown** with a simple bar chart
- **Edit** or **delete** any expense
- **Clear all** button with a confirmation prompt
- Data is saved automatically in your browser with `localStorage`

## How to run

1. Download or clone this repository
2. Open `index.html` in any modern browser

That's it.

## How it works

The code is commented for beginners. The main idea: expenses are stored in an array, and one `render()` function redraws the list, total, budget status and chart from that array every time something changes.

## Known limitations

- Data is stored only in your browser. Clearing site data or switching browser/device loses it.
- The budget is one amount applied to every month.
- Amounts are in ₹ only.

## Ideas for the future

- Export / import as CSV
- A different budget per month
- Custom categories

## Licence

MIT, see [LICENSE](LICENSE).
