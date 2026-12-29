# Recadora

Chat support, orders and deliveries for small shops. *Release candidate 2. The source code is private.*

![Order summary waiting for the customer's confirmation](recadora-order.webp)

**The problem.** A small shop sells by message. A chatbot answers fast, but it can invent a price, sell something that is gone or repeat an order.

**The decision.** The model only proposes an action, as structured data. The server checks it against the database, shows a summary and waits for a "yes". With the model switched off, fixed rules answer and the shop keeps working.

| Risk | What the system does |
| --- | --- |
| Two people want the last unit | The database decides the reservation; one wins |
| A channel repeats a message | The event is recorded once |
| The AI provider fails | Rules answer instead |
| Staff see too much | The server enforces permissions on every route |

![The owner's panel, with one conversation waiting for a person](recadora-panel.webp)

**What works, with fictional shops:** storefront, web chat, orders, stock by size and colour, deliveries, owner and staff panel.
**Simulated:** WhatsApp, Instagram, Messenger and Shopify.
**Pending:** the final AI evaluation, an external audit and a first customer.

**How it was made.** I defined the product, its limits and its rules, and approved each stage. AI coding agents, mainly Claude, wrote most of the code under that direction.

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, JavaScript, Docker, pytest, Playwright.

© 2026 Bastian Altamirano. All rights reserved. Every person, shop and order shown is fictional. [Back to profile](https://github.com/Arcan17)
