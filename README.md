# Barber Shop Desktop Manager

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

A legacy desktop prototype for recording barbershop transactions and reviewing totals. The interface is built with Python Tkinter and the records are stored locally in SQLite.

## Features found in the source

- Records service revenue for two barber profiles
- Records bar sales, product sales, and expenses
- Calculates daily, monthly, and yearly summaries
- Includes a history view and confirmation windows

## Technologies

- Python 3
- Tkinter
- SQLite (`sqlite3`, Python standard library)

## Project layout

The application source is inside `Barbershop-Sistem/`. The main window is implemented in `barber_shop.py`; supporting modules handle database creation, inserts, history, and dialogs.

## Run

Run the main Python file from the `Barbershop-Sistem/` directory after ensuring all referenced Python modules are present:

```bash
python barber_shop.py
```

## Status and data note

This is an older prototype and has not been verified as production-ready. It creates a local `buy.db` SQLite database. Do not commit real customer, employee, or financial records to the repository.

## License

No explicit project license is currently documented.
