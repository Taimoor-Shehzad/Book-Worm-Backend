# 📚 Book Worm Backend

A RESTful API for the Book Worm application, built with Node.js and Express.js. It provides user authentication, book management, Cloudinary image hosting, MongoDB persistence, and protected API routes.

**Live application:** [https://book-worm-two-beta.vercel.app](https://book-worm-two-beta.vercel.app)

## ✨ Features

- User registration and login
- Password hashing with bcryptjs
- JWT authentication with 15-day token expiration
- Bearer-token protected book routes
- Cover image uploads through Cloudinary
- Paginated community book feed
- User-specific book listings
- Ownership-checked book deletion
- Automatic Cloudinary image cleanup when a book is deleted
- MongoDB integration with Mongoose
- Scheduled HTTPS health checks to keep deployed services active
- ES module support

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express 5 | HTTP server and routing |
| MongoDB | Document database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication tokens |
| bcryptjs | Password hashing |
| Cloudinary | Book-cover image storage |
| dotenv | Environment variable management |
| cron | Scheduled health-check requests |
| CORS | Cross-origin request support |

## 🗂️ Project Structure

```text
Book-Worm-Backend/
├── src/
│   ├── index.js                  # Application entry point
│   ├── lib/
│   │   ├── cloudinary.js         # Cloudinary configuration
│   │   ├── cron.js               # Scheduled API health check
│   │   └── db.js                 # MongoDB connection
│   ├── middleware/
│   │   └── auth.middleware.js    # JWT authentication middleware
│   ├── models/
│   │   ├── Book.js               # Book schema
│   │   └── User.js               # User schema and password methods
│   └── routes/
│       ├── authRoutes.js         # Registration and login routes
│       └── bookRoutes.js         # Book CRUD routes
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## ✅ Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm
- A [MongoDB](https://www.mongodb.com/) database (local or MongoDB Atlas)
- A [Cloudinary](https://cloudinary.com/) account

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Taimoor-Shehzad/Book-Worm-Backend.git
cd Book-Worm-Backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=3000
MONGO_URI=mongodb+srv://username:password@cluster.example.mongodb.net/bookworm
JWT_SECRET=replace_with_a_long_random_secret
API_URL=https://your-deployed-api-url.com
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

| Variable | Required | Description |
|---|---:|---|
| `PORT` | No | HTTP port; defaults to `3000` |
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWTs |
| `API_URL` | For cron | Public HTTPS URL pinged every 14 minutes |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |

> Never commit `.env` or real credentials to source control.

### 4. Start the server

```bash
npm run dev
```

The API starts at `http://localhost:3000` by default and connects to MongoDB when the HTTP server starts.

## 🔐 Authentication

User registration and login return a JWT. Send that token in the `Authorization` header for protected routes:

```http
Authorization: Bearer <token>
```

Tokens expire after 15 days.

## 🔌 API Reference

All endpoints use JSON request and response bodies unless noted otherwise.

### Base URL

```text
http://localhost:3000
```

## Authentication Routes

Base path: `/api/auth`

### Register

```http
POST /api/auth/register
```

**Request body**

```json
{
  "username": "john",
  "email": "john@example.com",
  "password": "securepassword"
}
```

**Validation**

- Username must contain at least 3 characters
- Password must contain at least 6 characters
- Email and username must be unique
- A DiceBear avatar URL is generated automatically

**Success response: `201 Created`**

```json
{
  "token": "<jwt>",
  "user": {
    "id": "<mongo-user-id>",
    "username": "john",
    "email": "john@example.com",
    "profileImage": "https://api.dicebear.com/10.x/avataaars/svg?seed=john",
    "createdAt": "2026-11-30T12:00:00.000Z"
  }
}
```

### Login

```http
POST /api/auth/login
```

**Request body**

```json
{
  "email": "john@example.com",
  "password": "securepassword"
}
```

**Success response: `200 OK`**

```json
{
  "token": "<jwt>",
  "user": {
    "id": "<mongo-user-id>",
    "username": "john",
    "email": "john@example.com",
    "profileImage": "<avatar-url>",
    "createdAt": "2026-11-30T12:00:00.000Z"
  }
}
```

## Book Routes

Base path: `/api/books`

> Every route in this section requires a valid Bearer token.

### Create a book

```http
POST /api/books
Authorization: Bearer <token>
```

**Request body**

```json
{
  "title": "The Alchemist",
  "caption": "A story about following dreams and discovering purpose.",
  "rating": 5,
  "image": "https://example.com/book-cover.jpg"
}
```

The `image` value is uploaded to Cloudinary. The resulting secure URL is stored in MongoDB.

**Success response: `201 Created`**

Returns the newly created Mongoose book document.

### Get the paginated book feed

```http
GET /api/books?page=1&limit=5
Authorization: Bearer <token>
```

| Query parameter | Default | Description |
|---|---:|---|
| `page` | `1` | Page number |
| `limit` | `5` | Number of books per page |

Books are sorted by newest first and include the author's `username` and `profileImage`.

**Success response: `200 OK`**

```json
{
  "books": [],
  "currentPage": "1",
  "totalBooks": 20,
  "totalPages": 4
}
```

### Get the logged-in user's books

```http
GET /api/books/user
Authorization: Bearer <token>
```

Returns the authenticated user's books, sorted by newest first.

### Delete a book

```http
DELETE /api/books/:id
Authorization: Bearer <token>
```

Only the user who created the book can delete it. Cloudinary images are also removed when the stored image URL belongs to Cloudinary.

**Success response: `200 OK`**

```json
{
  "message": "Book deleted succesfully"
}
```

## 📦 Data Models

### User

| Field | Type | Rules |
|---|---|---|
| `username` | String | Required and unique; at least 3 characters at registration |
| `email` | String | Required and unique |
| `password` | String | Required; at least 6 characters; hashed before saving |
| `profileImage` | String | Generated avatar URL; defaults to an empty string |
| `createdAt` | Date | Added by Mongoose timestamps |
| `updatedAt` | Date | Added by Mongoose timestamps |

Passwords are hashed with a bcrypt salt round of 10. The original password is never stored.

### Book

| Field | Type | Rules |
|---|---|---|
| `title` | String | Required |
| `caption` | String | Required |
| `rating` | Number | Required; between 1 and 5 |
| `image` | String | Required; Cloudinary secure URL |
| `user` | ObjectId | Required; references a `User` |
| `createdAt` | Date | Added by Mongoose timestamps |
| `updatedAt` | Date | Added by Mongoose timestamps |

## ⏰ Scheduled Health Check

The server starts a cron job that runs every 14 minutes and sends an HTTPS GET request to `API_URL`. This is useful for periodically waking or checking a deployed instance.

The cron job is initialized in `src/index.js` and uses `https.get`, so `API_URL` should be a valid HTTPS URL.

## 🧪 Testing

No automated test suite is configured yet. The current `npm test` script is a placeholder.

```bash
npm test
```

When adding tests, consider covering:

- User registration validation and duplicate checks
- Password hashing and login credentials
- JWT middleware behavior
- Book feed pagination
- Ownership checks for deletion
- Cloudinary upload and cleanup

## 🚢 Deployment

For a Node.js deployment platform:

1. Set `MONGO_URI`, `JWT_SECRET`, `API_URL`, and all Cloudinary variables.
2. Set `PORT` if your platform requires a specific value.
3. Install dependencies with `npm install`.
4. Start the server with `node src/index.js` or the platform's Node.js start command.
5. Configure CORS and frontend API URLs as needed.

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit and push your changes.
4. Open a pull request with a clear description of the update.

## 👤 Author

Created by [Taimoor Shehzad](https://github.com/Taimoor-Shehzad).

## 📄 License

This project is licensed under the **ISC License**. See [package.json](./package.json) for package metadata.
