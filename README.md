# All Nigeria Marketplace (PERN)

This repository contains the starter scaffold for the All Nigeria Marketplace using the PERN stack (Postgres, Express, React, Node).

What I created so far:
- `server/` folder with `db/schema.sql` containing the initial PostgreSQL tables for `users`, `wallets`, `products`, and `messages`.
- `client/` folder with `src/pages/` and `public/` folders for the React app pages.

Next suggested steps:
1. Initialize the `server/` with `npm init` and install `express`, `pg`, `dotenv`, `nodemon`.
2. Initialize the `client/` with `create-react-app` or Vite and add React Router for `/shopping`, `/chat`, `/post`, `/wallet`, `/profile`.
3. Add migrations or use an ORM (e.g., Prisma or Sequelize) and run the SQL in `server/db/schema.sql` to create tables.
4. Plan and integrate `socket.io` for chat and `paystack` for wallet payments.

Tell me which step you'd like me to do next and I will continue (init server, init client, create migration scripts, or connect to Postgres).