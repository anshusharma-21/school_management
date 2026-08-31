# School Management & Examination System (EduPortal)

A full-stack, production-ready **School Management & Examination Application** featuring real-time authentication, role-based authorization (Admin, Teacher, Student), automated examination evaluation, scorecard publishing workflows, and strict security enforcement.

---

## 🌟 Tech Stack

### Frontend
- **Framework**: React.js (Vite)
- **Styling**: Tailwind CSS & Custom Modern SaaS Design System
- **Routing**: React Router v6
- **HTTP Client**: Axios (with Bearer Token interceptor)
- **Icons**: Lucide React

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM (includes embedded `mongodb-memory-server` fallback for zero-config database execution)
- **Authentication**: JWT (JSON Web Tokens) & Password Hashing via `bcryptjs`
- **File Storage**: Multer (Local disk upload support for training materials)

---

## 🔐 Key Features & Role Permissions

### 1. Admin Portal (`/admin/*`)
- **Teacher Management**: Full CRUD (Add, View, Edit, Delete teacher accounts).
- **Student Management**: Full CRUD (Add, View, Edit, Delete student accounts & assign classes).
- **Training Material Management**: Upload, View, Edit, Delete PDF documents and MP4 videos.
- **Syllabus Management**: Create, Edit, Delete subject syllabi for students.
- **Result Management**: View all student scorecards, Approve or Reject results with rejection reasons.

### 2. Teacher Portal (`/teacher/*`)
- **Training Material Access**: **VIEW ONLY** access to Admin-uploaded materials (streaming/inline view). Edit, Delete, and Download permissions are strictly blocked both on UI and backend (403 Forbidden).
- **Syllabus Access**: View official institutional syllabi.
- **Examination Builder**: Create online exams with MCQ questions (4 options + correct answer) and Descriptive questions (Question + Answer Key + Marks).
- **Exam Publishing**: Toggle exam states between `Draft` and `Published`.
- **Submissions & Results**: View student submissions, auto-evaluated scorecards, and Approve or Reject result publication.

### 3. Student Portal (`/student/*`)
- **Syllabus Access**: View assigned class syllabi.
- **Examination Interface**:
  - Attempt published examinations with live countdown timer.
  - Automatic test submission when the timer reaches 0.
  - Radio options for MCQs and text areas for descriptive answers.
  - Submission locked upon completion.
- **Result & Scorecard Security**:
  - View ONLY teacher-approved scorecards.
  - Pending & Rejected scorecards are strictly hidden.
  - Students can ONLY access their own scorecards (Backend JWT identity verification). Accessing another student's scorecard returns 403 Forbidden.

---

## 🔑 Seeded Demo Credentials

Use these working credentials on the common login page (`/login`) or click the **Quick Demo Accounts** buttons:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@school.com` | `Admin@123` |
| **Teacher** | `teacher@school.com` | `Teacher@123` |
| **Student** | `student@school.com` | `Student@123` |

---

## ⚙️ Environment Variables

### Backend (`backend/.env`)
```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/school_management
JWT_SECRET=super_secret_school_management_jwt_key_2026
NODE_ENV=development
```

### Frontend (`frontend/.env`)
```env
VITE_API_URL=http://localhost:5000/api
```

---

## 🚀 How to Run the Application

### 1. Start the Backend Server
```bash
cd backend
npm install
npm start
```
*Note: If local MongoDB daemon is not running on port 27017, the backend automatically initializes an in-memory MongoDB instance so all database operations work out-of-the-box!*

### 2. Start the Frontend Application
```bash
cd frontend
npm install
npm run dev
```
Open your browser and navigate to `http://localhost:3000`.

---

## 🛡️ Security Verification Test Suite

To run the automated role-based permission test suite:
```bash
cd backend
node src/utils/testSecurityAndFlow.js
```
This runs 10 backend security checks validating unauthorized endpoint blocks, training material lockdowns, and scorecard access isolation.
