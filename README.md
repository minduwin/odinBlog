# alterNative

A full-stack blogging platform where readers can browse stories by topic and registered authors can write, edit, publish/unpublish, and manage posts with image URLs and comments. Built as part of **The Odin Project** Full Stack JavaScript curriculum.

**Live Demo:** [https://blogsfront-r99rkh6h2-minduwins-projects.vercel.app/](https://blogsfront-r99rkh6h2-minduwins-projects.vercel.app/)

---

## Screenshots

### Reader Home & Topic Feed
Browse featured and published stories across topics such as Technology, Lifestyle, Business & Finance, Education & Learning, and more.

![alterNative Home Page](./screenshots/main.png)

### Author Dashboard & Post Management
Create new articles via the **Editor** button, toggle **Published** / **Draft** status, edit posts, delete posts, and track comment counts.

![alterNative Dashboard](./screenshots/dash.png)

---

## Features

- **Authentication (JWT):** User registration and login with JSON Web Tokens and Passport JWT protection.
- **Article CRUD:** Create, read, edit, and delete blog posts, including optional cover image URLs and category assignment.
- **Draft & Publish Controls:** Toggle articles between **Draft** and **Published** states from the dashboard.
- **Comments:** Readers can leave comments on articles, with cascading deletion handled when removing posts.
- **Topic & Feed Views:** Public feed for reading stories alongside an authenticated dashboard for managing content.

---

## Tech Stack

- **Frontend:** React, Vite
- **Backend:** Node.js, Express, Passport (JWT)
- **Database & ORM:** PostgreSQL, Prisma
- **Deployment:** Vercel (Frontend), Render (Backend & PostgreSQL)

---

## Project Structure

```text
.
├── Backend/        # Node/Express API, Passport config, Prisma schema & controllers
├── Frontend/       # React + Vite client application
└── README.md
