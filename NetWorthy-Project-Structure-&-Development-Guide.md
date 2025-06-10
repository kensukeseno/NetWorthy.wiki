Welcome! This guide explains how the NetWorthy project is organized and how you can start developing..

---

## Project Structure Overview

NetWorthy is a **full-stack web app**. That means it has:
- A **frontend** (what users see)
- A **backend** (the server, database, and logic)

Here’s a breakdown of the main folders and files:

```
NetWorthy/
├── graphql/
├── prisma/
├── public/
├── src/
│   └── app/
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── next-env.d.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── README.md
└── tsconfig.json
```

---

## Key Folders and Files

### 1. `graphql/`
- **Purpose:** Handles GraphQL API logic.
- `resolvers.ts`: Functions that answer GraphQL queries (how the server responds to requests).
- `schema.ts`: Defines what data and operations are available via GraphQL.

### 2. `prisma/`
- **Purpose:** Manages the database.
- `migrations/`: Tracks changes to the database structure.
- `schema.ts`: Defines the database tables and relationships.

### 3. `public/`
- **Purpose:** Stores static files (images, icons, etc.) that are directly accessible by the browser.

### 4. `src/app/`
- **Purpose:** Main application code (frontend and backend logic).
- `api/`: Server-side API routes (e.g., authentication, GraphQL endpoint).
- `components/`: Reusable React components (buttons, forms, etc.).
- `page.tsx`: Main page component (the entry point for the UI).

### 5. Configuration Files
- `package.json`: Lists dependencies and scripts (like `npm run dev`).
- `tsconfig.json`: TypeScript settings.
- `next.config.ts`: Next.js settings.
- `eslint.config.mjs`: Code quality rules.
- `postcss.config.mjs`: CSS processing settings.

---

## How It Works

1. **Frontend (User Interface)**
   - Built with **Next.js** (a React framework).
   - Users interact with pages and components in `src/app/`.
   - Styling is handled by **Tailwind CSS**.

2. **Backend (Server & Database)**
   - Uses **GraphQL Yoga** for the API (in `graphql/`).
   - **Prisma** connects the app to a **PostgreSQL** database (in `prisma/`).
   - Authentication is managed by **NextAuth.js**.

3. **Development Workflow**
   - Write React components in `src/app/components/`.
   - Define API logic in `src/app/api/` or `graphql/`.
   - Update the database schema in `prisma/schema.ts` and run migrations.
   - Run the app locally with `npm run dev`.

---

## How to Develop

1. **Start the app:**  
   Run `npm run dev` to start the development server.

2. **Edit the UI:**  
   Change or add components in `src/app/components/` and update pages in `src/app/`.

3. **Work with the API:**  
   Update GraphQL logic in `graphql/` or API routes in `src/app/api/`.

4. **Change the database:**  
   Edit `prisma/schema.ts`, then run `npx prisma migrate dev` to update the database.

5. **Test your changes:**  
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Tips

- **React** is used for building the UI. If you’re new, start by learning React basics.
- **Next.js** adds features like routing and server-side rendering.
- **GraphQL** is a way to ask for exactly the data you need from the server.
- **Prisma** makes it easier to work with databases in TypeScript/JavaScript.
- **Tailwind CSS** is a utility-first CSS framework for styling.
