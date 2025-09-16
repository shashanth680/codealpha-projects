
# 🐍 Python Mini Projects

This repository contains three beginner-friendly **Python console applications** that demonstrate the use of conditionals, loops, input handling, and file operations.

## 📂 Projects

1. 🎮 Hangman Game (`task1.py`)

A classic **Hangman** game where the player guesses letters to uncover a secret word.

**Features:**

* Randomly selects a word from a predefined list.
* Tracks guessed letters and remaining attempts.
* Ends with a win/lose message.

**Run the game:**

```bash
python task1.py
```

**Sample Gameplay:**

```
Welcome to Hangman!
_ _ _ _ _

Guess a letter: a
Correct! The word is now: a _ _ a _
Guess a letter: z
Incorrect guess. You have 5 guesses left.
```

---

 2. 💹 Stock Portfolio Tracker (`task2.py`)

A simple tool to calculate the total value of your stock portfolio.

**Features:**

* Predefined stock prices (`AAPL`, `TSLA`, `GOOG`, `MSFT`, `AMZN`).
* User inputs stock ticker and quantity.
* Calculates and displays current stock values.
* Saves portfolio summary to `portfolio_summary.txt`.

**Run the tracker:**

```bash
python task2.py
```

**Sample Usage:**

```
Welcome to your Stock Portfolio Tracker.
Available stocks: AAPL, TSLA, GOOG, MSFT, AMZN
Enter a stock ticker (e.g., AAPL) or 'done' to finish: AAPL
Enter the quantity of AAPL you own: 10
Current value of AAPL: $1800
Enter a stock ticker (e.g., AAPL) or 'done' to finish: done

Your total investment portfolio is worth: $1800
Portfolio summary saved to portfolio_summary.txt
```

---
 3. 🤖 Rule-Based Chatbot (`task3.py`)

A simple **chatbot** that uses regex-based rules to respond to user input.

**Features:**

* Responds to greetings, farewells, and simple questions.
* Provides fallback responses for unknown queries.
* Exit anytime with `quit` or `bye`.

**Run the chatbot:**

```bash
python task3.py
```

**Sample Conversation:**

```
RuleBot: Hello! (type 'quit' or 'bye' to exit)
You: hi
RuleBot: Hello! 👋 How can I help you today?
You: what's your name?
RuleBot: I'm a simple rule-based chatbot.
You: bye
RuleBot: Goodbye! 👋
```

---

##  Requirements

* Python **3.x**
* No external libraries required (uses only built-in modules)

---

## 🚀 Future Improvements

* **Hangman:** Add difficulty levels & ASCII art for the gallows.
* **Portfolio Tracker:** Fetch live stock prices from an API.
* **Chatbot:** Improve with Natural Language Processing (NLP) or AI.

---

## 📜 License

This project is licensed under the **MIT License** — you are free to use, modify, and distribute it.


