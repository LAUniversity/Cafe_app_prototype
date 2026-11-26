Bean & Barrow – Café Dashboard Prototype

A clickable, high-fidelity prototype for user experience (UX) testing. It shows how a small, independent café owner could check how the day is going at a glance on a laptop between serving customers.

All data is made up and held in memory. There is no server, database, login or real API, so nothing is saved between visits.

Purpose

The prototype tests one main task:

Find out which item sold best yesterday, then see which items are running low on stock.

Key features
Screen	What it does
Overview	Today's sales, number of orders and busiest hour. Also shows yesterday's best seller and a stock warning, each with a link into the main task.
Sales by item	A table of all 20 menu items with simple bar charts. Sort by item, category, units sold or sales. Switch between "Yesterday" and "Last 7 days". Search for an item by name.
Item details	The last 7 days of units, sales and a bar chart for one item, plus its current stock status. A breadcrumb and "Back" button let testers return and correct mistakes.
Stock levels	Low-stock and out-of-stock warnings with status badges (shown with text and symbols, not colour alone). Filter to "Low or out of stock only".

Other behaviour:

Staff, Settings and Reorder are outside the task and show the message "This part isn't in the prototype yet."
Reset prototype (footer link) clears any sort, search or filter and returns to the Overview, so each test participant starts cleanly.
Content is realistic UK English: 20 menu items (coffees, teas, cakes, sandwiches) with 7 days of sales and stock figures in pounds (£).
Design and accessibility
Built with Pico CSS v2 (semantic, classless styling), with a terracotta accent on a cream background.
Semantic HTML, a label on every input, visible keyboard focus, a logical heading order and colour contrast intended to meet WCAG 2.2 AA.
Designed for a laptop screen (about 1280px wide) and responsive down to phone width.
Files
File	Description
index.html	The whole prototype: HTML, CSS and JavaScript in one file. Comments in the code mark where each screen starts.
README.md	This description.

The only external file is the official Pico CSS stylesheet, loaded from the jsDelivr CDN, so an internet connection is needed for the styling.

How to run it
Open index.html in any modern browser (double-click it). No installation or server is needed.
Start on the Overview screen and follow the main task above.
Select Reset prototype in the footer between test sessions.
Assumptions
"Today" is Thursday 26 November 2026, as of 2:15pm.
"Low stock" means stock at or below a reorder level invented for each item.
All figures, items and trends are fictional.
