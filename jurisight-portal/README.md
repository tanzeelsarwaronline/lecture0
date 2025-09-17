# Jurisight - Contributors Portal

This is the repository for the Jurisight Contributors Portal, a platform for interns, writers, editors, and admins to manage legal content for the Jurisight platform.

## Tech Stack

This project is built with:

*   **Framework:** Next.js 14 (App Router)
*   **Language:** TypeScript
*   **UI:** Material UI (MUI) v6
*   **Database:** Prisma ORM (initially with SQLite for development, targeting PostgreSQL for production)
*   **Forms:** React Hook Form + Zod
*   **Styling:** Tailwind CSS

## Current Status

This repository contains the initial foundational setup of the project. The following has been completed:

*   Project scaffolding with Next.js 14.
*   Installation of all major dependencies.
*   Full database schema definition using Prisma.
*   Initial database migration (using a temporary SQLite database).
*   Custom MUI theme setup, fully integrated with the Next.js App Router.

The project is not yet functional and does not contain any application logic or UI. The next steps will involve building out the authentication, core features, and UI components.

## Development

To run the project locally, you will need to:

1.  Install dependencies: `npm install`
2.  Run the development server: `npm run dev`

*(Note: The database is currently a local SQLite file at `prisma/dev.db`. The production setup will target a PostgreSQL database.)*
