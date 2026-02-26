# Bank of Canada FX Converter for T5008 🍁

A lightweight, fully local web tool designed to help Canadian investors and taxpayers quickly convert foreign currency transactions into Canadian Dollars (CAD) using official Bank of Canada daily exchange rates. 

This tool is perfect for calculating adjusted cost base (ACB) and proceeds of disposition for **CRA T5008 tax forms** or general capital gains reporting.

## ✨ Features

* **🔒 100% Private & Local:** All parsing and math happens directly in your web browser. Your financial data and files are **never** uploaded to any server.
* **🔌 Zero Dependencies:** Built entirely with plain HTML, CSS, and vanilla JavaScript. No React, no NPM, no external calendar libraries. Just open the file and it works.
* **🖱️ Drag-and-Drop Interface:** Simply drag your downloaded JSON file onto the page to load the exchange rates.
* **🧠 Smart Currency Detection:** Automatically reads the JSON file to figure out which currency pair you are converting (e.g., USD to CAD, EUR to CAD).
* **📅 Holiday & Weekend Detection:** Native date picker restricts dates to the file's range and explicitly warns you if you select a weekend or statutory holiday where no official rate was published.
* **📋 One-Click Copy:** Instantly copies the raw CAD decimal value (without the `$` sign) to your clipboard, formatted perfectly to paste into tax software like Wealthsimple Tax or TurboTax.

## 🚀 How to Use

1. **Download the Tool:**
   * Clone this repository or simply download the `index.html` file to your computer.
   * Double-click `index.html` to open it in your preferred web browser.

2. **Get the Exchange Rate Data:**
   * Go to the [Bank of Canada Daily Exchange Rates Lookup](https://www.bankofcanada.ca/rates/exchange/daily-exchange-rates-lookup/).
   * Select your required currency (e.g., US Dollar).
   * Choose your date range (e.g., Jan 1, 2025 to Dec 31, 2025).
   * Click **Download** and select the **JSON** format.

3. **Convert Your Transactions:**
   * Drag and drop the downloaded `.json` file into the dashed box in the tool.
   * Select the exact date of your trade/transaction.
   * Enter the amount in the foreign currency.
   * Click the **Copy CAD Amount** button to grab your converted total!

## 🛠️ Technical Stack

* **HTML5**
* **CSS3** (Flexbox, native styling)
* **JavaScript** (ES6, FileReader API, JSON parsing)

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

---
*Disclaimer: This tool is for informational and convenience purposes only. Always verify your exchange rates and calculations before filing your taxes with the Canada Revenue Agency (CRA).*
