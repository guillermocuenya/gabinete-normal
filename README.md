# 📅 Reservas de Gabinete

> Resource booking system for a school (projectors, TVs, notebooks, computer lab) that replaced a Google Form — real-time availability, no double bookings, role-based admin panel.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Netlify Functions](https://img.shields.io/badge/Netlify%20Functions-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![Netlify Blobs](https://img.shields.io/badge/Netlify%20Blobs-00C7B7?style=flat-square&logo=netlify&logoColor=white)

| Teacher booking flow | Admin panel |
|---|---|
| ![Booking](docs/screenshot.png) | ![Admin](docs/screenshot-admin.png) |

## Overview
Teachers used to request equipment through a Google Form and staff resolved conflicts by hand. This system shows live availability, confirms bookings instantly and prevents overlaps per resource and quantity. Built for a secondary school in Córdoba.

## Key features
- **Three roles**: teachers (no login, identified by national ID), lab staff, and IT admin.
- **Conflict-free booking**: day → time slots → resources → details, with overlap control by resource and available quantity, and a configurable minimum notice.
- **Cancellations with mandatory reason**, surfaced to the teacher with a one-click *book again*.
- **Computer-lab usage reports**: students by machine number, room condition and faulty machines; student lists are remembered per course.
- **Admin panel**: daily agenda, delivered/returned tracking, internal notes, search, CSV exports, resource and user management, configurable school periods.
- **Privacy by design**: the public occupancy view shows only free/busy, never names or reports.

## Architecture
- Static frontend (`public/index.html`, `public/admin.html`).
- REST API as a Netlify Function (`netlify/functions/api.mjs`) with data in **Netlify Blobs**.
- Signed sessions (`AUTH_SECRET`), IT admin credentials from environment variables.
- `dev-server.mjs` runs everything locally with file-based storage.

## Run locally
```bash
npm install
IT_PASSWORD=admin123 npm run local   # http://localhost:8888  (admin: it / admin123)
```

## Deploy
Netlify from Git; set `IT_PASSWORD` (required), `AUTH_SECRET` (recommended) and optionally `IT_USER`.

📘 Detailed guide (Spanish): [docs/GUIA.md](docs/GUIA.md)

---

## Author

**Guillermo Cuenya** — Senior QA Automation Engineer / SDET · Telecommunications Engineer  
[LinkedIn](https://www.linkedin.com/in/guillermoadriancuenya/) · [GitHub](https://github.com/guillermocuenya) · [Portfolio](https://guillermocuenya.github.io)
