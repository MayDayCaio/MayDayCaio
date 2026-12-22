# Caio Silva

**English** · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

<p align="center"><img src="assets/banner.svg" alt="A circuit board with a chip labeled Caio F A Silva, wired to a chain of App, API, Edge and PLC" width="100%"></p>

Full-stack developer who also goes down to the hardware: from the app people use, through the API and the edge device, to the PLC relay that switches a real machine. Brazilian, living in Spain.

I take old processes and make them actually modern. When the problem isn't in the code, it's on the board, and I go down there.

## SinSin

*Founder · In production*

A multi-tenant SaaS with an IoT edge for self-service car washes. I founded and built it, and it runs in production at several sites in Spain. The code is private, so here is how it works.

### How it works

```text
app + web panel ↔ API ↔ MQTT
  ↔ Edge ↔ Modbus ↔ PLC
```

- **Box**: my own board in each wash bay, with the coin acceptor, buttons, relays and an LCD. I write its firmware. It talks MQTT to the edge on the local network.
- **Edge**: a mini PC inside the car wash, running Python 3.12. It is the brain: it keeps the balance, the timings and the wash programs locally, and drives a PLC with 30 relays over Modbus TCP.
- **Cloud**: a VPS running a Mosquitto MQTT broker with per-role access control, a Laravel 11 API, a React + Vite PWA (owner panel, customer app, kiosk) and Postgres with Supabase Auth. It records revenue, sends commands (app credits, updates) and serves the multi-company panel.

### Design rules

- If the internet goes down, the car wash keeps working. Tickets wait in an offline queue at the edge and are sent again when the connection returns.
- Every change goes through a branch and its tests before main. The server takes main with a fast-forward-only merge. Nothing is edited in production.
- Edges update remotely. The edge itself refuses the update while any machine is in use.
- No secrets in the repository. Each edge authenticates with its own token.

### What it does

**For customers**

- Pay at the bay with coins, tokens, card or the app.
- Top up the app by card, Google Pay, Apple Pay or Bizum, and earn bonus credit on every top-up.
- Pick a wash program and the system sets the time for each stage.

**For owners**

- Follow the revenue from one multi-company panel.
- Start any machine, and move a customer to another machine if one fails.

## UT61 Viewer

*Open source · macOS*

[UT61 Viewer](https://github.com/MayDayCaio/ut61-viewer) is a native macOS app (Swift, SwiftUI) for live readings from UNI-T UT61B+/D+/E+ multimeters over USB. The official software only runs on Windows, so I built one for the Mac: live chart, statistics, hold and relative mode, alarms, menu bar reading, mini window and CSV export. Available in English, Spanish and Brazilian Portuguese.

## Orla

*Free · macOS · Private code*

[Orla](https://orla.dustdevs.es/en/) is a native menu bar app that turns the edges of a Mac's trackpad into controls: volume on the right, brightness on the left, keyboard backlight at the top and music at the bottom. Double-tap a corner to open Claude or any app you choose, mute the sound or the microphone, or lock the screen. Slide two fingers over the top of a window to place it. The pointer stays still during the gesture and the trackpad taps back at every step. Written from scratch in Rust, with AppKit through objc2, and covered by 663 automated tests. It never connects to the internet: no accounts, no analytics, no updater. Available in English and Spanish, for Mac laptops with Apple silicon.

## caiosilva.me

[caiosilva.me](https://caiosilva.me) is my website, in English, Spanish and Brazilian Portuguese. It follows SinSin's signal path from the coin to the cloud, with a simulated wash session where you can cut the internet.

## Stack

Microcontroller firmware for my own boards · Python 3.12 · Modbus TCP · MQTT (Mosquitto) · Laravel 11 · React + Vite · Postgres · Supabase Auth · Swift · SwiftUI · Rust · AppKit

## Contact

Got a process that still runs on coins, paper or guesswork? Let's talk.

- Website: [caiosilva.me](https://caiosilva.me)
- Instagram: [@mayday_caio](https://instagram.com/mayday_caio)
- Email: [caiofabriciodearaujosilva@gmail.com](mailto:caiofabriciodearaujosilva@gmail.com)
