# 📈 Stock Portfolio Tracker

A simple, interactive, command-line based Stock Portfolio Tracker built with **Python**. Keep track of your stock investments, calculate their total value, and save your portfolio details for future reference.

## ✨ Features

- 📊 **Predefined Stock Prices:** Includes 8 popular companies with their sample stock prices.
- 🔍 **Stock Lookup:** Enter stock symbols to retrieve their prices.
- 🧮 **Investment Calculator:** Automatically calculates the value of each stock based on its quantity.
- 💰 **Portfolio Summary:** Displays individual investments and total portfolio value.
- 📁 **File Handling:** Saves your portfolio summary in a `.txt` file.
- ⚠️ **Input Validation:** Handles stock symbols that are not available in the predefined list.

## 🛠️ Technologies Used

- **Python 3**
- Dictionaries
- Loops and Conditional Statements
- User Input / Output
- File Handling (`open()`, `write()`)

## 📋 Available Stocks

| Stock Symbol | Company |
|---|---|
| AAPL | Apple |
| TSLA | Tesla |
| MSFT | Microsoft |
| GOOGL | Alphabet (Google) |
| AMZN | Amazon |
| NVDA | NVIDIA |
| META | Meta |
| NFLX | Netflix |

*Note: Stock prices are predefined sample values and are not fetched from the live stock market.*

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Stock-Portfolio-Tracker
```

### 3. Run the program

```bash
python main.py
```

## 💻 Sample Output

```text
===== STOCK PORTFOLIO TRACKER =====

Available Stocks:
AAPL - $180
TSLA - $250
MSFT - $400
GOOGL - $170
AMZN - $185
NVDA - $140
META - $500
NFLX - $650

Enter the number of investments: 2

Enter the stock name: AAPL
Enter quantity: 5

Enter the stock name: TSLA
Enter quantity: 2

===== YOUR PORTFOLIO =====

AAPL: 5 shares = $900
TSLA: 2 shares = $500

Total investment is: $1400

Portfolio saved successfully!
```

## 📂 Project Structure

```text
Stock-Portfolio-Tracker/
│
├── main.py
├── portfolio.txt
└── README.md
```

- `main.py` – Contains the main Python application.
- `portfolio.txt` – Stores the generated portfolio summary.
- `README.md` – Project documentation.

## 📚 What I Learned

Through this project, I practised:

- Working with Python dictionaries and nested dictionaries.
- Iterating through dictionary items.
- Retrieving values using the `.get()` method.
- Using loops and conditional statements.
- Performing basic financial calculations.
- Writing data to text files using Python file handling.

## 🔮 Future Improvements

- [ ] Add support for updating stock prices.
- [ ] Allow users to add custom stocks.
- [ ] Handle duplicate stock entries.
- [ ] Add better input validation.
- [ ] Store portfolio data in CSV format.
- [ ] Integrate a live stock market API.

---

**Built with ❤️ using Python**

*A beginner-friendly project to practise Python fundamentals and explore file handling.*
