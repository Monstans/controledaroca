# Controle da Roça

An **offline-first farm management app** for small rural producers: livestock, pastures, machinery, stock and money in one place. It is a single HTML file, so it works without internet, on a phone or a computer, with nothing to install.

> The interface is in Brazilian Portuguese, because it was built for a real family farm in Bahia, Brazil.

## Features

- **Quick money entries**: register an expense or income in a few taps (value, category, description, date, payment method).
- **Monthly summary**: balance of the month, totals and breakdown by category, with month navigation.
- **Livestock**: beef and dairy cattle, lots, sales and losses.
- **Pastures, machinery and stock** records.
- **Installments** tracking.
- **Backup and restore** of all data to a file.
- **Mobile-first layout**, designed for a non-technical user.

## How to use

1. Download `index.html` and open it in any modern browser, or use the GitHub Pages link of this repository once enabled.
2. Start adding entries. Nothing is sent to a server.

## Important: where the data lives

Data is stored in the browser (`localStorage`). Clearing the browser data or switching devices removes it, so use the built-in **backup** function regularly.

## Tech

Plain HTML, CSS and JavaScript. No framework, no build step, no external requests.

## Author

Built by **Claudio Monstans**, self-taught web developer based in Itabuna, Bahia, Brazil.
