# Auth with Cloudinary

A Node.js and Express authentication project that combines user accounts with Cloudinary image uploads, using EJS templates for the views.

## Features

- User registration with profile image upload
- Login and logout with session handling
- Protected dashboard route for signed-in users
- Image storage handled through Cloudinary
- Server-rendered pages with EJS

## Tech Stack

- Node.js and Express
- MongoDB with Mongoose
- Cloudinary and Multer for uploads
- bcrypt for password hashing
- express-session and connect-mongo for sessions
- EJS templates

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and fill in `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, and `MONGO_URI` with your own values. Never commit real credential values.

3. Start the server:

   ```bash
   npm start
   ```

   The app runs on `http://localhost:3000` by default.

## Author

**Hussain Dar** — [LinkedIn](https://www.linkedin.com/in/hussain-dar/)
