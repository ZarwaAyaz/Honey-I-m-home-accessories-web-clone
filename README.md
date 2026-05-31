# 🏠 Honey, I'm Home — Accessories Web Clone

A full-stack web application built with **Node.js**, **Express.js**, and **MongoDB** that clones the *Honey, I'm Home Accessories* e-commerce website. The project features user authentication, product showcasing, file uploads, session management, and a fully responsive front-end using EJS templating.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Routes](#api-routes)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This project is a web clone of the *Honey, I'm Home Accessories* online store. It was built as a lab exercise to practise full-stack MVC development using Express.js and MongoDB. The application includes a dynamic product catalogue, user authentication with JWT and sessions, image upload via Multer, and a newsletter subscription form — all rendered with EJS partials for a clean, maintainable view layer.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js 4.x |
| Templating | EJS 3.x |
| Database | MongoDB (via Mongoose 9.x) |
| Authentication | JWT (`jsonwebtoken`) + `bcryptjs` |
| Sessions | `express-session` + `connect-mongo` |
| Flash Messages | `connect-flash` |
| File Uploads | Multer |
| Environment | dotenv |
| Dev Server | Nodemon |
| Styling | Custom CSS |
| Client JS | Vanilla JavaScript |

---

## Features

- **User Authentication** — Register, log in, and log out with hashed passwords (bcryptjs) and JWT-based authorisation.
- **Session Management** — Persistent sessions stored in MongoDB via `connect-mongo`.
- **Product Showcase** — Browse home accessories displayed in a responsive grid layout.
- **Image Uploads** — Product images handled server-side by Multer.
- **Flash Notifications** — User-friendly success and error messages with `connect-flash`.
- **EJS Partials** — Reusable `header.ejs` and `footer.ejs` components for consistent layout.
- **Newsletter Subscription** — Front-end subscription form included on the home page.
- **Mobile-Responsive Design** — Hamburger menu toggle and fluid layout for all screen sizes.
- **Database Seeding** — `seed.js` script to pre-populate the database with sample data.
- **Static Asset Serving** — CSS, JavaScript, and `.webp` product images served from the `public/` directory.

---

## Project Structure

```
Honey-I-m-home-accessories-web-clone/
│
├── app.js                  # Express app entry point
├── seed.js                 # Database seeding script
├── package.json
├── package-lock.json
├── .gitignore
│
├── controllers/            # Route handler logic (MVC controllers)
├── middleware/             # Custom Express middleware (e.g., auth guards)
├── models/                 # Mongoose schemas and models
├── routes/                 # Express router definitions
├── scripts/                # Utility / helper scripts
│
├── views/                  # EJS templates
│   ├── index.ejs           # Home page
│   ├── header.ejs          # Header partial
│   └── footer.ejs          # Footer partial
│
└── public/                 # Static assets
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── script.js
    └── images/
        └── *.webp          # Product images
```

---

## Prerequisites

Make sure you have the following installed before proceeding:

- [Node.js](https://nodejs.org/) v16 or higher
- [npm](https://www.npmjs.com/) v8 or higher
- [MongoDB](https://www.mongodb.com/) (local instance or a MongoDB Atlas connection string)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ZarwaAyaz/Honey-I-m-home-accessories-web-clone.git
cd Honey-I-m-home-accessories-web-clone
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root (see [Environment Variables](#environment-variables) below).

### 4. Seed the database *(optional)*

```bash
node seed.js
```

### 5. Start the development server

```bash
npm run dev
```

Or, for production:

```bash
npm start
```

### 6. Open in your browser

```
http://localhost:3000
```

---

## Environment Variables

Create a `.env` file in the project root with the following variables:

```env
# Server
PORT=3000

# MongoDB
MONGO_URI=mongodb://localhost:27017/honey-im-home

# Session
SESSION_SECRET=your_session_secret_here

# JWT
JWT_SECRET=your_jwt_secret_here
```

> **Note:** Never commit your `.env` file to version control. It is already listed in `.gitignore`.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the server with `node app.js` |
| `npm run dev` | Start with Nodemon (auto-restart on file changes) |
| `node seed.js` | Seed the database with sample products |

---

## API Routes

> Routes are defined in the `routes/` directory and handled by controllers in `controllers/`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Home page — product listing |
| `GET` | `/auth/register` | Registration page |
| `POST` | `/auth/register` | Create a new user account |
| `GET` | `/auth/login` | Login page |
| `POST` | `/auth/login` | Authenticate user, issue session/JWT |
| `GET` | `/auth/logout` | Destroy session and log out |
| `GET` | `/products` | All products listing |
| `GET` | `/products/:id` | Single product detail |
| `POST` | `/products` | Create product *(protected)* |

*Exact route paths may vary — refer to the `routes/` directory for the full list.*

---

## Contributing

Contributions are welcome! To get started:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Open a Pull Request against `main`.

Please follow conventional commit messages and ensure your code runs without errors before submitting.

---

## License

This project is licensed under the **ISC License**. See the [LICENSE](LICENSE) file for details.

---

> Built with ❤️ by [ZarwaAyaz](https://github.com/ZarwaAyaz)
