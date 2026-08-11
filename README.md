# SWAP UMinho

A web application developed as part of the **Human-Computer Interaction** course at the University of Minho to support the management of student schedules, shifts and Course Units.

---

## Overview

SWAP UMinho provides dedicated interfaces for students and the Course Director, helping manage schedules, detect conflicts, monitor shift occupancy and facilitate communication between users.

The application includes a multilingual interface and supports exporting schedules to PDF.

---

## Features

- Weekly schedule consultation
- Shift and Course Unit management
- Schedule conflict detection
- Shift occupancy dashboards
- Schedule editing for the Course Director
- Messaging between students and the Course Director
- Notifications for schedule changes
- Schedule export to PDF
- Multilingual interface

---

## Technologies

- Nuxt 3
- Vue
- TypeScript
- Tailwind CSS
- Axios
- JSON Server
- Chart.js
- jsPDF
- html2canvas
- Nuxt i18n

---

## Project Structure

```text
components/     # Reusable application components
pages/          # Main application pages
layouts/        # Application layouts
middleware/     # Authentication middleware
plugins/        # Plugin configuration
composables/    # Reusable application logic

database/
└── leiDB.json  # Simulated database

i18n/lang/      # Translation files
```

---

## Getting Started

Install the dependencies:

```bash
npm install
```

---

## Running the Application

The backend and frontend run separately.

### Start the JSON Server

```bash
npx json-server --watch database/leiDB.json --port 3001
```

The API will be available at:

```text
http://localhost:3001
```

### Start the Nuxt application

In another terminal:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

---

## Production Build

```bash
npm run build
npm run preview
```

---

## Academic Context

This project was developed collaboratively as part of the **Human-Computer Interaction** course of the Computer Engineering Bachelor's Degree at the University of Minho.

This repository is maintained as part of my personal software engineering portfolio.