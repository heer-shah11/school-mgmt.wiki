## System Architecture

The system follows a three-layer architecture:

- **Presentation Layer** 
— Vite-powered frontend (HTML, CSS, JS) that renders the UI and communicates with the backend via HTTP requests.

- **Application Layer**
 — Node.js + Express.js backend that handles API routes,  runs business logic, and executes SQL queries.
 
- **Data Layer** — MariaDB relational database that stores product/order records, maintains entity relationships, and enforces data integrity through keys and constraints.

**Request flow:** `User → Frontend → HTTP → Express API → SQL → MariaDB`