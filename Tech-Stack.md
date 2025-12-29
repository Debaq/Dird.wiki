# Tech Stack Overview

This application is built as a local-first Single Page Application (SPA).  
Most functionality runs entirely in the browser, including data storage, AI inference, and file generation.  
Server usage is limited to a small auxiliary role.

---

## Core Frameworks & Libraries

| Technology | Purpose |
|---|---|
| React | Core UI library for building long-lived SPAs |
| TypeScript | Strongly typed JavaScript for long-term maintainability and scale |
| Vite | Development server and build tool, faster development workflow |
| Tailwind CSS | Utility-first styling framework with minimal runtime overhead |
| i18n | Internationalization and multi-language support across the UI and reports |
---

## Frontend & UI

| Technology | Purpose |
|---|---|
| Radix UI | Accessible, unstyled UI primitives with full control |
| Framer Motion | Animations and UI transitions, keeps motion logic close to UI state|
| Lucide React | Icon set, integrates cleanly with React components |
| Zustand | Global state management (single store) without heavy architectural overhead |
| Dnd Kit | Drag-and-drop interactions |
| React Markdown + GFM | Rendering markdown content for detection images |
| Sonner | Toast notifications for user and system events |

---

## Data & Persistence

| Technology | Purpose |
|---|---|
| IndexedDB | Primary local database directly in the browser |
| Dexie.js | IndexedDB wrapper for queries and transactions, cleaner API |

---

## File & Document Handling

| Technology | Purpose |
|---|---|
| jsPDF | Client-side PDF generation |
| PDF.js | PDF rendering and processing without conversion |
| JSZip | Client-side ZIP handling, along with custom formats (.dird) |

---

## AI / Machine Learning

| Technology | Purpose |
|---|---|
| YOLOv8n | Lightweight object detection model |
| ONNX Runtime Web | In-browser execution of ONNX models |

---

## Backend

| Technology | Purpose |
|---|---|
| PHP | Token service used to communicate with GROK for report conclusion generation |

---

## Platform & Tooling

| Technology | Purpose |
|---|---|
| Vite Plugin PWA | Progressive Web App support |
| @types/* | TypeScript type definitions for Node.js and React |
