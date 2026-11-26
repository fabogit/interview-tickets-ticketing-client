# interview-tickets-ticketing-client

> An Angular 14 single-page application (SPA) featuring reactive RxJS state management, FontAwesome iconography, and issue ticket lifecycle operations.

**Inception (First Commit):** `2022-07-15` • **Batch / Horizon:** `batch-2021-2022` • **Architecture Domain:** `Frontend SPA Architecture / Angular Client`

---

## 📌 Architecture & Overview

`JobInterview_tickets-client` is the client-facing presentation application developed as a companion interface to [`interview-tickets-ticketing-server`](https://github.com/fabogit/interview-tickets-ticketing-server). Built on Angular 14, it delivers an interactive dashboard for managing support tickets, creating new issues, toggling completion states, and streaming message updates.

The application adheres to classic Angular component-service architecture: components handle DOM interaction and event dispatching, while injectable singleton services manage HTTP persistence and reactive UI state via RxJS `Subject` streams.

```
+-------------------------------------------------------------------------+
|                       JobInterview_tickets-client                       |
|                                                                         |
|  [ User Browser ]                                                       |
|         |                                                               |
|         v                                                               |
|  +--------------------+       RxJS State Stream                         |
|  | AppComponent       |<-------------------------------+                |
|  +---------+----------+                                |                |
|            |                                           |                |
|            +-------------------+                       v                |
|            |                   |               +---------------+        |
|            v                   v               | UiService     |        |
|  +--------------------+  +--------------------+| (RxJS Subject)|       |
|  | Header & Button    |  | AddTicketComponent |+---------------+        |
|  +--------------------+  +--------------------+                         |
|            |                                                            |
|            v                                                            |
|  +--------------------+       HTTP REST (JSON)                          |
|  | TicketsComponent   +-------------------------------+                 |
|  | (TicketItem Lists) |                               |                 |
|  +---------+----------+                               v                 |
|            |                                  +-----------------------+ |
|            v                                  | TicketService         | |
|  +--------------------+                       | (HttpClient)          | |
|  | FontAwesome Icons  |                       +-----------+-----------+ |
|  +--------------------+                                   |             |
+-----------------------------------------------------------|-------------+
                                                            | HTTP (3000)
                                                            v
                                                +-----------------------+
                                                | JobInterview_tickets- |
                                                | server (Backend)      |
                                                +-----------------------+
```

* **Context:** Technical interview project designed to showcase Angular architecture, reactive data binding via RxJS, component hierarchy decomposition, and integration with a secured Express backend.
* **Key Patterns:**
  * **Reactive State Coordination:** Utilizing an injectable `UiService` with RxJS `Subject` to manage visibility state (e.g. toggling the Add Ticket form) across decoupled sibling components without prop drilling.
  * **Observable HTTP Services:** Encapsulating REST API calls within `TicketService` and `UserService` returning typed `Observable<T>` streams.
  * **Paired Client-Server Integration:** Built to communicate with [`interview-tickets-ticketing-server`](https://github.com/fabogit/interview-tickets-ticketing-server) at `http://localhost:3000`.

---

## 🛠 Tech Stack

* **Framework & Core:** Angular 14.0.0 (`@angular/core`, `@angular/common`, `@angular/forms`)
* **Reactive Programming:** RxJS ^7.5.0
* **Language & Build Tools:** TypeScript ~4.7.2, Angular CLI ~14.0.0
* **Iconography & Styling:** `@fortawesome/angular-fontawesome` ^0.11.0, FontAwesome Free Icons, CSS3
* **Testing:** Karma ~6.3.0, Jasmine ~4.1.0

---

## ✨ Features & Endpoints

* **Ticket Dashboard:** Dynamic presentation of active tickets displaying author, description, and status badges.
* **Reactive Form Toggle:** Smooth accordion-style creation form orchestrated through RxJS events.
* **Status Updates:** Immediate toggle of ticket completion state with backend synchronization.
* **Ticket Deletion:** Removal of ticket entities with local cache mutation.

### Application Components & Services

| Name | Type | Purpose |
|---|---|---|
| `AppComponent` | Root Component | Shell container assembling header and ticket views. |
| `HeaderComponent` | Presentation Component | Application banner and Add Ticket toggle trigger. |
| `AddTicketComponent` | Form Component | Input validation and submission for new ticket records. |
| `TicketsComponent` | Container Component | Manages ticket lists, deletions, and state toggles. |
| `TicketItemComponent` | Presentation Component | Individual ticket card with status indicators and action buttons. |
| `TicketService` | Injectable Service | Handles HTTP communication with the `/tickets` backend endpoints. |
| `UiService` | Injectable Service | Coordinates reactive UI events across unlinked components. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 16.0.0`
* Angular CLI `>= 14.0.0` (`npm install -g @angular/cli`)
* Active backend instance of [`interview-tickets-ticketing-server`](https://github.com/fabogit/interview-tickets-ticketing-server) running on port `3000`

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/interview-tickets-ticketing-client.git
cd interview-tickets-ticketing-client

# Install dependencies
npm install
```

### Running the Application

```bash
# Serve application locally (default port: 4200)
npm start

# Or using Angular CLI directly
ng serve
```

Navigate to `http://localhost:4200/` in your browser.

### Running Tests

```bash
# Run unit tests via Karma and Jasmine
npm test
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
