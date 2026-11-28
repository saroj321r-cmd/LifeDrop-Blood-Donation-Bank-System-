# 🩸 LifeDrop – Blood Bank Management System

**LifeDrop** is a full-stack Blood Bank Management System built to simplify blood bank operations and make donor management more organized and accessible.

The application uses a black and red themed interface and is built with **Node.js, Express.js, MongoDB, EJS, and JWT authentication**.

## ✨ Project Overview

LifeDrop provides an organized foundation for managing blood bank operations through a role-based authentication system.

### Key Highlights

- 🔐 **JWT Authentication** – Secure authentication using JSON Web Tokens.
- 👥 **Role-Based Access** – Supports separate `user` and `admin` roles.
- 🩸 **Donor Profiles** – Registered users can register as blood donors.
- 🍪 **HTTP-Only Cookies** – Supports token-based authentication through secure cookie handling.
- 🗄️ **MongoDB Database** – Stores application data.
- 🎨 **Dark UI** – Black and red themed application interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | Server-side framework |
| MongoDB | Database |
| EJS | Server-side rendering |
| JavaScript | Application logic |
| JWT | Authentication |
| CSS | Styling |

## 📁 Project Structure

```text
LifeDrop-Blood-Donation-Bank-System/
│
├── backend/
│   ├── controller/
│   ├── middleware/
│   ├── model/
│   ├── routes/
│   └── server.js
│
├── frontend/
│   ├── public/
│   │   └── css/
│   └── views/
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## 🔐 Authentication & Authorization

LifeDrop uses JWT-based authentication.

**Supported token sources:**
- Authorization Header: `Bearer <token>`
- HTTP-only Cookie: `token`

The JWT payload contains:
- User ID
- Name
- Email
- Role

**Available Roles:**

| Role | Description |
|---|---|
| `user` | Regular registered user |
| `admin` | Administrator |

**Note:** Donor is a profile/feature that a user can register for, not a separate authentication role.

## ⚙️ Installation & Setup

Follow these steps to run LifeDrop locally.

### 1. Clone the Repository

```bash
git clone https://github.com/saroj321r-cmd/LifeDrop-Blood-Donation-Bank-System-.git
```

### 2. Navigate to the Project

```bash
cd LifeDrop-Blood-Donation-Bank-System-
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Add your MongoDB connection URI and JWT secret to the `.env` file.

Example:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Use the actual variable names defined in your application if they differ.

### 5. Start the Application

```bash
npm run dev
```

### 6. Open in Browser

```text
http://localhost:5001
```

## 🔒 Security Notes

- JWT authentication is used for protected access.
- Authentication cookies are configured as HTTP-only.
- Environment variables are used for sensitive configuration.
- Never commit your `.env` file or expose database credentials and JWT secrets.

## 🚀 Future Improvements

- Blood availability tracking.
- Donor search and filtering by blood group.
- Blood donation request management.
- Donation history and tracking.
- Admin dashboard with statistics.
- Notifications for blood donation requests.

## 👩‍💻 Author

**Saroj Vishwakarma**

- GitHub: [@saroj321r-cmd](https://github.com/saroj321r-cmd)
