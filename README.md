Currency Converter

A simple currency and cryptocurrency converter built with Python and tkinter, created as the final project for CS 101 (Introduction to Computer Science Principles) at MiraCosta College, Summer 2026.

What it does

The app has two tabs:

Fiat — convert between USD, EUR, JPY, GBP, and CAD
Crypto — convert between BTC, ETH, USDT, SOL, and DOGE

Pick a currency to convert from, enter an amount, pick a currency to convert to, and hit Calculate.

Why

Built for anyone who's tired of googling a conversion every time they shop on a foreign site, travel abroad, or check crypto prices — a quick, no-lookup-required converter for both.

How it works

Each tab converts through USD as an intermediary: the input amount is converted to USD first, then from USD to the target currency. This means only one exchange rate per currency needs to be stored, rather than a rate for every possible pair.

Exchange rates are currently hardcoded (not pulled from a live API), so conversions reflect approximate rates at the time the project was built, not real-time prices.

Running it

Requires Python 3 with tkinter (included in the standard library). Run:

python3 main.py

Or open and run main.py directly in a Python 3 GUI (tkinter) environment such as CodeHS Sandbox.

Possible future improvements
Pull live exchange rates from an API instead of hardcoded values
Input validation beyond catching non-numeric entries
Additional currencies
