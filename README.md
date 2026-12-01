# HomeHolding

[Русская версия](README.ru.md) · [Live demo](https://homeholding.online)

HomeHolding is a multi-user property management system for short-term rentals. I built it independently as my 2026 graduation project. Property operators use their own workspaces to manage bookings, guests, prices, services, and payments. The platform owner manages account invitations and access from a separate admin panel.

## Features

- Booking grid, date-specific occupancy, and a front-desk dashboard.
- Rates, pricing, booking restrictions, and iCal calendar synchronization.
- Booking folios, guest records, and a guest blocklist.
- Additional services, payments, refunds, and reporting.
- Account management, role-based access, and platform-owner invitations.

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP 7.4+ |
| Data | SQLite via PDO SQLite |
| Supporting languages | Python, Shell |

## Architecture

The browser interface uses HTML, CSS, and JavaScript. PHP handles server-side business logic and accesses SQLite through PDO SQLite. Each operator uses an account workspace, and role-based permissions control access. The platform-owner panel provides a separate interface for account administration and invitations. The project uses no server-side framework or build tools.

[Workflow overview](docs/workflows.md)

## Screenshots

![Booking grid and main workspace](screenshots/booking-grid.png)

- [Front-desk dashboard](screenshots/front-desk.png)
- [Occupancy](screenshots/occupancy.png)
- [Booking folio](screenshots/booking-folio.png)
- [Guest directory](screenshots/guests.png)
- [Payment operations report](screenshots/financial-report.png)
- [Occupancy and revenue report](screenshots/reports.png)
- [Room, rate, channel, and service settings](screenshots/room-settings.png)

## Demo

Visit [HomeHolding](https://homeholding.online). Demo access is available on request.

## Author

**Vasiliy Terekhov** · [GitHub](https://github.com/KennyFull)

I designed and implemented the frontend and backend, including booking workflows, account management, financial records, and iCal synchronization.

The application source code is private. This repository contains portfolio documentation and presentation materials.
