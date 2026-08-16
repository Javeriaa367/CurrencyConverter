# Currency Converter

A small Flask app that converts between currencies using live exchange
rates from the exchangerate-api.com API. Also runnable as a
command-line tool (`convert` / `list` / `exit` commands).

## Features
- Live exchange rates via exchangerate-api.com
- Web UI (`/`) and JSON API endpoints (`/convert`, `/currencies`)
- CLI mode when run directly

## Tech stack
Python, Flask, `requests`

## Setup

```bash
git clone https://github.com/Javeriaa367/CurrencyConverter.git
cd CurrencyConverter/CurrencyConverter
pip install flask requests
```

Set your API key as an environment variable rather than hardcoding it:
```bash
export EXCHANGE_API_KEY=your_key_here   # get one free at exchangerate-api.com
```

> **Security note:** an earlier version of this file had the API key
> hardcoded in `currency.py`. If you're re-publishing this repo, rotate
> that key at exchangerate-api.com and read it from `os.environ` instead.

## Usage
```bash
python currency.py
```

## Author
**Javeria** — GitHub: [@Javeriaa367](https://github.com/Javeriaa367)
