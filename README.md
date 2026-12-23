📔 My Diary – Personal Diary & Mood Tracking Application

A full-stack personal diary application built using the MERN Stack (MongoDB, Express.js, React.js, and Node.js). It allows users to create personal diary entries, record their daily moods, and manage their thoughts securely through JWT-based authentication.

The application provides a simple and user-friendly interface to write, edit, view, search, and delete diary entries.

---

🚀 Features

🔐 User Authentication

- User registration and login.
- Password hashing using "bcryptjs".
- JWT-based authentication.
- Protected routes for authenticated users.
- Secure access to individual user diary entries.

📝 Diary Management

- Create new diary entries with a title, date, mood, and content.
- View all saved diary entries.
- Edit existing diary entries.
- Delete diary entries.
- Entries are associated with individual user accounts.

😊 Mood Tracking

- Select moods using interactive emoji buttons.
- Record daily emotions along with diary entries.
- Filter entries based on mood.

🔍 Search & User Interface

- Search bar for diary entries.
- Responsive dashboard layout.
- Interactive mood selection.
- Loading spinner during API operations.
- User-friendly navigation.
- Landing page with application features and introduction.

---

🛠️ Technologies Used

Frontend

- React.js
- React Hooks ("useState", "useEffect")
- React Router DOM
- JavaScript (ES6+)
- HTML5
- CSS3
- Fetch API

Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcryptjs
- CORS
- dotenv

---

📂 Project Structure

My-Diary/
│
├── backend/
│   ├── controllers/
│   │   └── userC.js
│   │
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── models/
│   │   └── user.js
│   │
│   ├── routes/
│   │   └── userR.js
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   │
│   └── src/
│       ├── App.js
│       ├── AddEntry.js
│       ├── ViewEntries.js
│       ├── SignUpform.js
│       ├── Protect.js
│       ├── Landing.js
│       │
│       ├── Style.css
│       ├── diary.css
│       └── land.css
│
└── README.md

---

⚙️ Installation & Setup

Follow these steps to run the project locally.

1. Clone the Repository

git clone <YOUR_GITHUB_REPOSITORY_URL>

Navigate into the project:

cd My-Diary

2. Backend Setup

Navigate to the backend directory:

cd backend

Install dependencies:

npm install

Create a ".env" file in the backend directory:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

Start the backend server:

node server.js

The backend will run at:

http://localhost:5000

3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

cd frontend

Install dependencies:

npm install

Create a ".env" file in the frontend directory:

REACT_APP_API_URL=http://localhost:5000

Start the React application:

npm start

The frontend will run at:

http://localhost:3000

---

🔗 API Documentation

The backend provides RESTful APIs for authentication and diary management.

Authentication APIs

Method| Endpoint| Description
POST| "/register"| Register a new user
POST| "/login"| Login an existing user

Diary Management APIs

Method| Endpoint| Description| Authentication
POST| "/content"| Create a diary entry| Required
GET| "/users"| Get logged-in user's entries| Required
PUT| "/edit/:id"| Update a diary entry| Required
DELETE| "/delete/:id"| Delete a diary entry| Required

Example: Register User

POST "/register"

Request Body:

{
  "Username": "John",
  "Email": "john@example.com",
  "password": "password123"
}

Example: Login User

POST "/login"

Request Body:

{
  "Email": "john@example.com",
  "password": "password123"
}

Response:

{
  "message": "Login successful",
  "token": "JWT_TOKEN"
}

Example: Create Diary Entry

POST "/content"

Headers:

Authorization: Bearer JWT_TOKEN
Content-Type: application/json

Request Body:

{
  "title": "My First Diary Entry",
  "content": "Today was a wonderful day!",
  "date": "2026-12-23",
  "mood": "😊"
}

---

🔒 Authentication & Security

The application uses JWT-based authentication to protect private diary data.

- Passwords are hashed using bcryptjs before being stored in MongoDB.
- JWT tokens are generated during registration and login.
- Protected API routes verify JWT tokens using authentication middleware.
- Each diary entry is associated with the authenticated user's MongoDB ID.
- Users can only access, update, and delete their own diary entries.

---

🗄️ Database Models

The application uses MongoDB with two Mongoose models.

User Model

Field| Type| Description
Username| String| User's name
Email| String| Unique email address
password| String| Hashed password

Entry Model

Field| Type| Description
title| String| Diary entry title
content| String| Diary entry content
date| Date| Entry creation date
mood| String| Selected mood emoji
userId| ObjectId| Reference to the user

---

📸 Application Screenshots

Add your application screenshots here to showcase the user interface.

Suggested screenshots:

1. Landing Page
2. User Registration and Login
3. Diary Dashboard
4. Add Diary Entry
5. Edit and Delete Entries
6. Mood Tracking Interface

Example:

![Landing Page](screenshots/landing.png)

![Diary Dashboard](screenshots/dashboard.png)

![Login Page](screenshots/login.png)

---

🔮 Future Enhancements

- Password reset functionality.
- Profile management.
- Advanced search and filtering.
- Calendar-based diary navigation.
- Mood analytics and visual charts.
- Dark mode.
- Image and file attachments.
- Deployment with a live database.

---

🌐 Environment Variables

Never commit your ".env" files or expose your database credentials and JWT secret.

Add the following to ".gitignore":

node_modules/
.env
build/

---

👨‍💻 Author

Developed with ❤️ using the MERN Stack.

This project demonstrates full-stack web development concepts, including REST API development, database integration, authentication, authorization, and React state management.

---

⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!