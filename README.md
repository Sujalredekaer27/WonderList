# 🏨 WonderList: Airbnb-Style Property Listing App

![Node](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![License](https://img.shields.io/badge/license-ISC-blue)

WonderList is a full-stack web application where users can discover, list and review vacation properties. It is built with **Node.js, Express, MongoDB and EJS** and follows the **MVC** pattern.

🔗 **Live demo:** [_add your deployed link here_](https://wonderlist-uri6.onrender.com/listings)
📸 **Screenshots** 

### Home Page
![Home Page](Docs/homePage.png)

### Home Page (Tax Toggle On)
![Home Page with GST](Docs/homePage2.png)

### Sign Up
![Sign Up](Docs/SignUp.png)

### Add a New Listing
![Add Listing](Docs/AddListing.png)

---

## ✨ Features

- **Authentication:** sign up, log in and log out with Passport (local strategy). Passwords are salted and hashed.
- **Persistent sessions:** sessions are stored in MongoDB (`connect-mongo`), so logins survive server restarts.
- **Listings CRUD:** create, view, edit and delete property listings.
- **Image upload:** photos are uploaded through Multer to Cloudinary (png, jpg, jpeg).
- **Reviews and ratings:** logged-in users can leave star-rated reviews. Reviews can be deleted by their author.
- **Authorization:** only a listing's owner can edit or delete it. Only a review's author can delete it.
- **Validation:** request data is validated on the server with Joi.
- **Flash messages:** success and error feedback after actions.
- **Error handling:** an async wrapper (`wrapAsync`), a custom `ExpressError` class, a 404 handler and a global error page.
- **Redirect after login:** users return to the page they originally tried to open.
- **Cascade delete:** deleting a listing also deletes its reviews.
- **Map:** a Mapbox map on each listing page.
- **Responsive UI:** Bootstrap 5 cards, Font Awesome icons and a shared layout (`ejs-mate`).

---

## 🧰 Tech Stack

| Area | Technology | Used for |
|---|---|---|
| Runtime / server | Node.js, Express 5 | Server, routing, middleware |
| Database | MongoDB Atlas, Mongoose | Data storage, schemas, relations |
| Templating | EJS, ejs-mate | Server-rendered pages, shared layout |
| Auth | Passport, passport-local, passport-local-mongoose | Login, password hashing |
| Sessions | express-session, connect-mongo | Sessions stored in MongoDB |
| Validation | Joi | Server-side input validation |
| Uploads | Multer, multer-storage-cloudinary, Cloudinary | Image upload and hosting |
| Messages | connect-flash | One-time notifications |
| Forms | method-override | PUT / DELETE from HTML forms |
| UI | Bootstrap 5, Font Awesome, Starability | Layout, icons, star ratings |
| Maps | Mapbox GL JS | Map display |
| Config | dotenv | Environment variables |

---

## 🏗️ Architecture

```
Request → app.js → Router → Middleware → Controller → Model (MongoDB) → EJS View → Response
```

1. **Routes** (`routes/`) map URLs to controller functions.
2. **Middleware** (`middleware.js`) runs checks first: `isLoggedIn`, `isOwner`, `isReviewAuthor`, `validateListing`, `validateReview`.
3. **Controllers** (`controllers/`) hold the business logic.
4. **Models** (`models/`) define the Mongoose schemas for `Listing`, `Review` and `User`.
5. **Views** (`views/`) are the EJS templates that render the HTML.

### Data model
- **User:** `username`, `email`, hashed password (added by passport-local-mongoose).
- **Listing:** `title`, `description`, `image {url, filename}`, `price`, `location`, `country`, `owner` (User), `reviews[]` (Review).
- **Review:** `comment`, `rating` (1–5), `author` (User), `createdat`.

---

## 🚦 Routes

| Method | Route | Access | Description |
|---|---|---|---|
| GET | `/listings` | Public | All listings |
| GET | `/listings/new` | Logged in | New listing form |
| POST | `/listings` | Logged in | Create a listing (with image) |
| GET | `/listings/:id` | Public | Listing details, reviews and map |
| GET | `/listings/:id/edit` | Owner | Edit form |
| PUT | `/listings/:id` | Owner | Update a listing |
| DELETE | `/listings/:id` | Owner | Delete a listing and its reviews |
| POST | `/listings/:id/reviews` | Logged in | Add a review |
| DELETE | `/listings/:id/reviews/:reviewId` | Review author | Delete a review |
| GET / POST | `/signup` | Public | Sign-up form / create account |
| GET / POST | `/login` | Public | Login form / log in |
| GET | `/logout` | Logged in | Log out |

---

## 📂 Project Structure

```text
MajorProject/
├── app.js                 # Server setup, sessions, Passport, routes, error handlers
├── cloudConfig.js         # Cloudinary + Multer storage config
├── middleware.js          # Auth, ownership and validation middleware
├── schema.js              # Joi validation schemas
├── controllers/           # listings.js, review.js, user.js
├── models/                # listing.js, review.js, user.js
├── routes/                # listing.js, review.js, user.js
├── utils/                 # wrapAsync.js, ExpressError.js
├── views/                 # layouts, includes, listing pages, user pages, error page
├── public/                # css and client-side js
├── init/                  # sample data
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 22.x
- A MongoDB database (a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster works)
- A free [Cloudinary](https://cloudinary.com/) account
- A free [Mapbox](https://www.mapbox.com/) access token

### Installation

```bash
git clone 
cd MajorProject
npm install
```

### Environment variables

Create a `.env` file in the project root. **Never commit this file.**

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=a_long_random_string_for_sessions
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_public_token
```

### Run

```bash
node app.js
```

Open **http://localhost:8080**.

---

## 🔒 Security Notes

- Passwords are salted and hashed. Plain-text passwords are never stored.
- Session cookies are `httpOnly`, and the session store is encrypted with `SECRET`.
- Edit and delete actions are authorized on the server, not just hidden in the UI.
- Keep `.env` out of version control (it is listed in `.gitignore`). If keys were ever exposed, rotate them.

---

## 🛣️ Roadmap

- [ ] Pagination for the listings page
- [ ] Working category filters and search
- [ ] Mapbox geocoding, so the map shows each listing's real location
- [ ] Booking and availability calendar
- [ ] Caching with Redis
- [ ] Rate limiting and security headers (helmet)
- [ ] Automated tests (Jest and Supertest)

---

## 👤 Author

**Sujal Sanjay Redekar**
GitHub: [@Sujalredekaer27](https://github.com/Sujalredekaer27)

## 📄 License

ISC
