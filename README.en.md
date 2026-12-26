**Language:** [Español](README.md) · **English**

# ⛴️ Click & Collect on board · Fred. Olsen Express

A prototype to order from the ship's café on your phone and pick up without queuing. Built at the **Talento Canario hackathon**.

**[Try the passenger app](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/cliente/)** · **[Desktop demo view](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/cliente_pc/)** · **[Crew panel](https://mosaico-hackathon-talento-canario.github.io/click-and-collect-fred-olsen/admin/)**

![Passenger app](docs/pasajero.png)

![Crew panel](docs/tripulacion.png)

## Features

- Catalogue with deals, cart, café selection (bow, midship or stern) and simulated payment.
- Estimated waiting time based on each café's queue.
- Crew panel with orders in preparation, ready orders and stock control.
- Real-time sync with Firebase Firestore.
- Multilingual interface.

## Tech stack

React 18 · Tailwind CSS · Firebase Firestore · GitHub Pages. No build step: modules are loaded from CDNs.

## Run locally

```bash
python -m http.server 8000
```

Open <http://localhost:8000>.

## Structure

| Path | Contents |
|---|---|
| `src/App.jsx` | Application (passenger and crew) |
| `cliente/`, `cliente_pc/`, `admin/` | Entry points |
| `data/` | Café catalogue |
| `assets/` | Logos |

## Team

Alejandro Delgado · Javier Ruano

> A hackathon prototype, not an official Fred. Olsen Express product. Payments are simulated.
