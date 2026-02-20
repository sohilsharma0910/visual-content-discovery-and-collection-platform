# Visual Content Discovery & Collection Platform

A full-stack Pinterest-inspired visual discovery and pin collection web application built with **Node.js**, **Express**, **MongoDB**, **EJS**, **Tailwind CSS**, and **Cloudinary**. Users can register and authenticate securely, publish visual pins with tags and descriptions, organize pins into custom boards, explore a responsive masonry feed, and search across posts.

---

## Key Features

- **Authentication & Sessions**: Account registration, login, and logout powered by `passport`, `passport-local-mongoose`, and `express-session`, with route protection via custom `isLoggedIn` middleware and feedback alerts via `connect-flash`.
- **Visual Discovery Feed**: Responsive multi-column masonry layout displaying pins with hover overlays, tag badges, creator attribution, and direct image saving.
- **Keyword & Tag Search**: Case-insensitive search across pin titles (`posttext`), descriptions (`postDesc`), and tags (`tag`).
- **Pin Publishing**: Drag-and-drop image uploader with instant client-side preview, tag assignment, description, and optional board association.
- **Board Collections**: Create custom boards with cover images to group and browse related pins.
- **User Profiles & Avatars**: Dedicated profile page showcasing created boards, user pins, and one-click profile avatar updates.
- **Cloud Media Storage**: Direct image uploads to **Cloudinary** via `multer` and `multer-storage-cloudinary`.
- **Traffic Protection**: Built-in IP rate limiting (100 requests per 15-minute window) via `express-rate-limit`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Runtime & Framework** | Node.js, Express.js |
| **Templating & UI** | EJS, Tailwind CSS, Flowbite, RemixIcon |
| **Database & ODM** | MongoDB, Mongoose |
| **Authentication** | Passport.js (`passport-local-mongoose`), Express Session, Connect Flash |
| **Media Upload & Storage** | Multer, `multer-storage-cloudinary`, Cloudinary |
| **Security & Middleware** | `express-rate-limit`, `cookie-parser`, `dotenv` |
| **Deployment** | Vercel (`vercel.json`) |

---

## Project Structure

```text
.
├── api/
│   └── index.js                 # Express app setup, middleware, routes, and server entry
├── config/
│   └── cloudinary.js            # Cloudinary SDK configuration
├── controllers/
│   ├── post.controller.js       # Feed, search, post creation, board & post views
│   └── user.controller.js       # Registration, login, logout, profile, avatar upload
├── middleware/
│   └── isLoggedIn.js            # Authentication guard for protected routes
├── models/
│   ├── board.model.js           # Board schema (cover image, title, owner, posts)
│   ├── post.model.js            # Post/Pin schema (image, title, description, tag, likes)
│   └── user.model.js            # User schema with passport-local-mongoose plugin
├── public/
│   ├── images/
│   │   └── favicon.png
│   └── stylesheets/
│       ├── input.css            # Tailwind CSS directives
│       ├── output.css           # Compiled Tailwind CSS bundle
│       └── styles.css           # Custom scrollbar styling
├── routes/
│   ├── board.routes.js          # Board creation and overview routes
│   ├── posts.routes.js          # Feed, pin creation, upload, and board/post view routes
│   └── user.routes.js           # Auth, profile, feed redirect, and avatar upload routes
├── utils/
│   ├── db.js                    # MongoDB connection helper
│   └── multer.js                # Multer + Cloudinary storage configuration
├── views/
│   ├── partials/
│   │   ├── header.ejs           # Shared navigation bar and search form
│   │   └── footer.ejs           # Shared footer and alert dismissal scripts
│   ├── boardposts.ejs           # Pins inside a specific board
│   ├── createPost.ejs           # Drag-and-drop pin creation & board modal
│   ├── error.ejs                # Error page template
│   ├── feed.ejs                 # Public masonry discovery feed
│   ├── index.ejs                # Registration page
│   ├── login.ejs                # Login page
│   ├── myposts.ejs              # Authenticated user's pins
│   ├── profile.ejs              # User profile, avatar upload, and boards
│   └── singlepost.ejs           # Individual pin detail page
├── .env.example                 # Required environment variable template
├── .gitignore
├── LICENSE
├── package.json
├── tailwind.config.js
└── vercel.json                  # Vercel serverless deployment configuration
```

---

## Route Overview

### User Routes (`/`)
| Method | Path | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` or `/feed` | No | Redirects to `/posts` discovery feed |
| `GET` | `/register` | No | Renders registration page |
| `POST` | `/register` | No | Registers a new user and starts session |
| `GET` | `/login` | No | Renders login page |
| `POST` | `/login` | No | Authenticates user credentials |
| `GET` | `/profile` | Yes | Renders user profile with posts and boards |
| `POST` | `/avatarupload` | Yes | Uploads and updates user avatar on Cloudinary |
| `GET` | `/logout` | Yes | Destroys session and redirects home |

### Post Routes (`/posts`)
| Method | Path | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/posts` | No | Renders feed (supports `?search=<query>` filtering) |
| `GET` | `/posts/post/:postid` | No | Renders single post detail view |
| `GET` | `/posts/createPost` | Yes | Renders pin creation page |
| `POST` | `/posts/upload` | Yes | Uploads pin image to Cloudinary and saves post |
| `GET` | `/posts/show` | Yes | Renders current user's uploaded pins |
| `GET` | `/posts/show/:boardid` | Yes | Renders pins belonging to a board |

### Board Routes (`/board`)
| Method | Path | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/board` | No | Displays platform summary counts (users, posts, boards) |
| `POST` | `/board/create` | Yes | Creates a new board with a Cloudinary cover image |

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- A **MongoDB** database (local instance or MongoDB Atlas)
- A **Cloudinary** account for image uploads

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sohilsharma0910/visual-content-discovery-and-collection-platform.git
   cd visual-content-discovery-and-collection-platform
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**

   Copy `.env.example` to `.env` and fill in your credentials:
   ```bash
   cp .env.example .env
   ```

   ```env
   MONGODB_URI=your_mongodb_connection_string
   SESSION_SECRET=your_session_secret
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

4. **Build Tailwind CSS (optional during development)**
   ```bash
   npm run build
   # Or watch for template changes:
   npm run build:css
   ```

5. **Start the server**
   ```bash
   npm start
   ```

   Visit `http://localhost:3000` in your browser.

---

## Deployment

The repository includes a [`vercel.json`](vercel.json) configuration routing incoming requests to [`api/index.js`](api/index.js) via `@vercel/node`. Add the environment variables from `.env.example` in your Vercel project settings before deploying.

---

## License

This project is licensed under the [MIT License](LICENSE).
