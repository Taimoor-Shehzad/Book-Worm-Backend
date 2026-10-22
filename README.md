# Book Worm Backend

Book Worm Backend is the server-side API for a book management application built with Node.js, Express, and MongoDB. It handles user authentication, book creation, book listing, user-specific book data, and image uploads via Cloudinary.

## Features

- User registration and login
- JWT-based protected routes
- Password hashing with bcryptjs
- Book creation with image upload support
- Paginated book feed and user-specific book retrieval
- Book deletion with Cloudinary image cleanup
- MongoDB integration using Mongoose
- Scheduled health-check request using cron

## Tech Stack

- Node.js
- Express.js
- MongoDB + Mongoose
- JWT (jsonwebtoken)
- Cloudinary
- bcryptjs
- dotenv
- cron
- CORS

## Project Structure

```text
Book-Worm-Backend/
├── src/
│   ├── index.js
│   ├── lib/
│   │   ├── cloudinary.js
│   │   ├── cron.js
│   │   └── db.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── models/
│   │   ├── Book.js
│   │   └── User.js
│   └── routes/
│       ├── authRoutes.js
│       └── bookRoutes.js
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Prerequisites

Before running the project, make sure you have:

- Node.js installed
- MongoDB running locally or a MongoDB Atlas connection string
- Cloudinary account credentials
- A JWT secret

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Taimoor-Shehzad/Book-Worm-Backend.git
cd Book-Worm-Backend
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the root directory and add the following environment variables:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
API_URL=https://your-app-url.com
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## Running the Application

Start the development server:

```bash
npm run dev
```

The server will run on the port defined in `PORT` (default: `3000`).

## API Endpoints

### Authentication

#### Register a user

```http
POST /api/auth/register
```

Request body:

```json
{
  "username": "john",
  "email": "john@example.com",
  "password": "securepassword"
}
```

#### Login a user

```http
POST /api/auth/login
```

Request body:

```json
{
  "email": "john@example.com",
  "password": "securepassword"
}
```

### Books

All book routes require authentication.

#### Create a book

```http
POST /api/books
```

Request body:

```json
{
  "title": "The Alchemist",
  "caption": "A beautiful novel about finding purpose.",
  "rating": 5,
  "image": "https://example.com/book-cover.jpg"
}
```

#### Get books

```http
GET /api/books?page=1&limit=5
```

#### Get books belonging to the logged-in user

```http
GET /api/books/user
```

#### Delete a book

```http
DELETE /api/books/:id
```

## Models

### User

Fields:

- `username`: unique username
- `email`: unique email
- `password`: hashed password
- `profileImage`: avatar image URL
- `createdAt`, `updatedAt`

### Book

Fields:

- `title`
- `caption`
- `rating` (1-5)
- `image`
- `user`: reference to the user who created the book
- `createdAt`, `updatedAt`

## Notes

- The app uses a cron job to ping a configured `API_URL` every 14 minutes.
- Book images are uploaded to Cloudinary before saving to MongoDB.
- JWT tokens are set to expire after 15 days.

## License

This project is licensed under the ISC License.

## Author

Taimoor Shehzad
