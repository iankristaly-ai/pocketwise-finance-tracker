# PocketWise Finance Tracker

A responsive, browser-based personal finance dashboard built with vanilla HTML, CSS, and JavaScript.

## Features

- Track income and expenses
- See your all-time balance and monthly totals
- View a six-month cash-flow chart
- Break down spending by category
- Set a monthly spending budget
- Delete transactions
- Data persists in your browser using `localStorage`
- Responsive layout for desktop and mobile

## Run locally

No build tools or dependencies are required.

1. Download or clone this repository.
2. Open `index.html` in your browser.

## Publish with GitHub Pages

1. Create a public repository on GitHub named `pocketwise-finance-tracker`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open the repository's **Settings** tab.
4. Select **Pages** in the left sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.
7. Wait a minute or two. GitHub will show your published website URL in the Pages section.

## Data and privacy

Transactions and the budget are stored locally in the browser on the device where they are entered. This project does not send financial data to a server. Clearing browser site data may erase saved transactions. It is a learning/demo project, not a bank-connected financial service.

## Currency

The starter version displays amounts in USD. You can change the currency in the `money()` function in `index.html` if needed.

## Contributing

Issues, bug reports, documentation improvements, and meaningful feature contributions are welcome.
