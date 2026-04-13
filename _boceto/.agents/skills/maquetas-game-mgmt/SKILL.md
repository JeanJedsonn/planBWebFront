---
name: maquetas-game-mgmt
description: Specialized skill for managing and evolving the Game Management System mockups (Maquetas).
---

# Game Management System (Maquetas + Backend) Skill

This skill provides the context and rules to maintain and evolve the Game Management System, covering both the frontend mockups and the Node.js backend.

## Project Structure
- **Frontend (Maquetas)**: `e:\Maquetas`
  - Modules: `CRUD_Cliente`, `CRUD_Correo`, `CRUD_CuentJuego`, `CRUD_Factura`, `CRUD_Juego`, `CRUD_Opciones`.
  - Design: Static HTML/CSS/JS with a dark/glassmorphic aesthetic.
- **Backend**: `e:\ProyectoWeb\RepositorioBack\backend`
  - Stack: Node.js, Express, PostgreSQL (`pg` library).
  - Structure: `controllers/`, `routes/`, `seeders/`, `index.js`.

## Core Design Principles (Frontend)
1. **Consistency**: Use CSS variables (root/local) and the shared Inter font.
2. **Visual Aesthetics**: Premium dark mode with `backdrop-filter: blur(10px)`.
3. **Interactivity**: Smooth hover states, SVG icons (Feather), and clipboard integration.

## Backend Architecture
- **Controllers**: Logic for managing entities.
- **Routes**: RESTful API endpoints (GET, POST, PATCH, DELETE).
- **Database**: PostgreSQL (config in `databaseCredentials.js`).
- **Initial Setup**: Tables are created using `createTables.js`.

## Key Workflows

### Creating a New Feature
1. **Frontend**:
   - Create a module folder in `e:\Maquetas`.
   - Update sidebar navigation in ALL HTML files to include the new feature.
2. **Backend**:
   - Add a router in `routes/`.
   - Add a controller in `controllers/`.
   - Register the router in `index.js`.
   - Ensure tables are defined in `createTables.js` or via a new migration script.

### Updating Shared Frontend Components
- **Sidebar**: The sidebar is currently duplicated across all HTML files. Any change must be propagated to all `.html` files in all CRUD folders.

### Clipboard Integration (Frontend)
- Use standard `copyTextEvent` at the bottom of pages for interactive elements.

## Key CSS Variables
- `--bg-main`: `#0b0d12` (Main background)
- `--bg-card`: `#161821` (Card background)
- `--accent-primary`: `#6366f1` (Indigo accent)
- `--radius-lg`: `20px` (Common border radius)
