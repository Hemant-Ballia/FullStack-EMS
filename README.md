# FullStack-EMS | Employee Management System

A full-stack Employee Management System built with the MERN stack to manage employee records, attendance, leave applications, payslips, and administrative operations through separate Admin and Employee portals.

## Features

### Admin Portal
- Admin authentication and protected access.
- Add, view, update, and delete employee records.
- View organization dashboard statistics.
- Monitor employee attendance.
- Review and manage leave applications.
- Generate and manage employee payslips.

### Employee Portal
- Secure employee login.
- View personal dashboard and profile.
- Clock in and clock out.
- View attendance history and working hours.
- Submit leave applications and track their status.
- View and access payslips.
- Change account password.

### Additional Features
- JWT-based authentication.
- Role-based authorization for Admin and Employee.
- Protected API routes.
- MongoDB database integration.
- Responsive React frontend.
- Background event handling using Inngest.
- Toast notifications for application feedback.

## Tech Stack

**Frontend**
- React.js 19
- Vite
- Tailwind CSS 4
- React Router
- Axios
- Lucide React
- React Hot Toast

**Backend**
- Node.js
- Express.js 5
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcrypt
- Multer
- Nodemailer
- Inngest

## Project Structure

```text
FullStack-EMS/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── package.json
│   └── index.html
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── inngest/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Hemant-Ballia/FullStack-EMS.git

cd FullStack-EMS
```

### 2. Setup Backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm run server
```

The backend will run at:

```text
http://localhost:4000
```

### 3. Setup Frontend

Open another terminal:

```bash
cd FullStack-EMS/client
npm install
npm run dev
```

Open the local URL provided by Vite in your browser.

Make sure the frontend API configuration points to your running backend.

## API Routes

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/session` | Get authenticated session |
| POST | `/api/auth/change-password` | Change password |
| GET | `/api/employees` | Get employees |
| POST | `/api/employees` | Create employee |
| PUT | `/api/employees/:id` | Update employee |
| DELETE | `/api/employees/:id` | Delete employee |
| GET | `/api/attendance` | Get attendance |
| POST | `/api/attendance` | Clock in / Clock out |
| GET | `/api/leaves` | Get leave applications |
| POST | `/api/leaves` | Submit leave application |
| PATCH | `/api/leaves/:id` | Update leave status |
| GET | `/api/payslips` | Get payslips |
| POST | `/api/payslips` | Create payslip |
| GET | `/api/payslips/:id` | Get specific payslip |
| GET | `/api/dashboard` | Get dashboard data |

Protected routes require a valid JWT token. Administrative operations require Admin authorization.

## Deployment

**Backend Deployment:**

https://full-stack-ems-server-jet.vercel.app/

**Source Code:**

https://github.com/Hemant-Ballia/FullStack-EMS

## Author

**Hemant Chauhan**

- GitHub: https://github.com/Hemant-Ballia
- LinkedIn: https://www.linkedin.com/in/hemant-chauhan-839a41322/
- Portfolio: https://hemant-app.vercel.app

