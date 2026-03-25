# 🚀 WhatsApp Student Groups Registration System

A modern, full-stack web application for managing WhatsApp student group registrations with security features, real-time validation, and an admin dashboard.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Security Features](#security-features)
- [Admin Panel](#admin-panel)

## ✨ Features

### Student Features
- **Modern Registration Form**: Beautiful, animated UI with multi-step form
- **Real-time Validation**: Instant feedback on student ID and phone numbers
- **Auto-fill Student Name**: Automatic fetching of student information
- **Multiple Doctor Selection**: Choose from multiple available doctors
- **Security CAPTCHA**: Mathematical challenge to prevent spam
- **Success Confirmation**: Detailed summary of submitted registration
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop

### Security Features
- ✅ Rate limiting (5 requests per 15 minutes)
- ✅ Anti-spam phone validation
- ✅ Fake number detection (repeated digits, sequences)
- ✅ Duplicate prevention (Student ID and phone)
- ✅ Egypt-specific phone format validation (01X format)
- ✅ CAPTCHA verification
- ✅ Input sanitization and validation

### Admin Features
- 📊 Dashboard with statistics
- 🔍 Search registered students
- 📥 Export data as CSV
- 📈 View registration analytics
- 💾 Real-time data management

## 🛠 Tech Stack

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Framer Motion** - Smooth animations
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **JSON Files** - Data storage
- **CORS** - Cross-origin requests
- **Rate Limiting** - Spam prevention

### Database
- **JSON Files** - Simple, file-based storage (easily upgradeable to MongoDB)

## 📁 Project Structure

```
WhatsApp Groups/
├── backend/
│   ├── data/
│   │   ├── students.json        # Student database
│   │   ├── doctors.json         # Doctor list
│   │   └── registrations.json   # Registrations storage
│   ├── middleware/
│   │   ├── rateLimiter.js       # Rate limiting middleware
│   │   └── captcha.js           # CAPTCHA logic
│   ├── utils/
│   │   ├── db.js                # Database operations
│   │   └── validation.js        # Validation functions
│   ├── server.js                # Main server file
│   ├── package.json
│   ├── .env
│   └── .gitignore
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── UI.jsx            # Reusable UI components
│   │   │   └── Icons.jsx         # SVG icons
│   │   ├── pages/
│   │   │   ├── LandingPage.jsx   # Home page
│   │   │   ├── RegistrationPage.jsx
│   │   │   ├── SuccessPage.jsx
│   │   │   └── AdminPage.jsx
│   │   ├── services/
│   │   │   └── api.js            # API calls
│   │   ├── styles/
│   │   │   └── globals.css       # Global styles
│   │   ├── App.jsx               # Main app component
│   │   └── main.jsx              # Entry point
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── package.json
│   ├── .gitignore
│   └── .env (optional)
```

## 🚀 Setup & Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory**
```bash
cd backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables** (already set in .env)
```
PORT=5000
NODE_ENV=development
RATE_LIMIT_WINDOW=15
RATE_LIMIT_MAX=5
```

4. **Start the server**
```bash
npm start          # Production
npm run dev        # Development with nodemon
```

Server runs on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory** (in a new terminal)
```bash
cd frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

Frontend runs on `http://localhost:3000`

### Access the Application

- **Student Registration**: http://localhost:3000
- **Admin Panel**: http://localhost:3000/admin (access via admin button)
- **API Endpoints**: http://localhost:5000/api

## 💻 Usage

### For Students

1. **Landing Page**: Review information about the system
2. **Click "Register Now"**: Navigate to registration form
3. **Step 1**: Enter Student ID (format: STU001)
   - Name auto-fills if ID is valid
4. **Step 2**: Enter and confirm phone number
   - Must be valid Egypt format (01X XXXXXXXX)
5. **Step 3**: Select doctors and solve CAPTCHA
6. **Success**: View confirmation with all submitted data

### For Admins

1. **Access Admin Panel**: Click admin button or visit `/admin`
2. **View Statistics**: Dashboard shows total registrations
3. **Search Registrations**: Find registrations by ID, name, or phone
4. **Export Data**: Download registrations as CSV file

## 🔌 API Documentation

### Public Endpoints

#### GET `/api/doctors`
Get all available doctors
```json
Response: [
  { "id": "DOC001", "name": "د. أحمد الشريف" },
  ...
]
```

#### GET `/api/student/:id`
Get student information by ID
```json
Response: { "id": "STU001", "name": "أحمد محمد" }
```

#### GET `/api/captcha`
Generate CAPTCHA challenge
```json
Response: {
  "challengeId": "uuid",
  "challenge": "5 + 3"
}
```

#### POST `/api/register`
Register a student
```json
Request Body: {
  "studentId": "STU001",
  "phone": "01012345678",
  "confirmPhone": "01012345678",
  "doctors": ["DOC001", "DOC002"],
  "challengeId": "uuid",
  "captchaAnswer": "8"
}

Response: {
  "success": true,
  "message": "تم التسجيل بنجاح!",
  "registration": {...}
}
```

### Admin Endpoints

#### GET `/api/admin/registrations`
Get all registrations
```json
Response: [...]
```

#### GET `/api/admin/registrations/search?query=STU001`
Search registrations
```json
Response: [...]
```

#### GET `/api/admin/registrations/export`
Export registrations as CSV
```
Downloads: registrations.csv
```

#### GET `/api/admin/stats`
Get registration statistics
```json
Response: {
  "totalRegistrations": 10,
  "totalDoctors": 5,
  "registrationsByDoctor": {...}
}
```

## 🔐 Security Features

### Input Validation
- Student ID format validation (STU###)
- Phone number format validation (Egypt 01X)
- Email validation (if added)

### Spam Prevention
- **Rate Limiting**: 5 requests per 15 minutes per IP
- **Fake Number Detection**: Rejects invalid patterns
- **CAPTCHA**: Mathematical challenge verification
- **Duplicate Prevention**: Checks for existing registrations

### Data Protection
- Input sanitization
- CORS enabled
- Body size limits
- Error messages don't leak sensitive info

### Database
- JSON file-based (can upgrade to MongoDB)
- Validation before storage
- Unique ID generation (UUID)

## 🎨 UI/UX Features

### Design Highlights
- Modern gradient backgrounds
- Smooth animations using Framer Motion
- Responsive grid layouts
- Custom loading spinners
- Beautiful error/success messages
- RTL (Arabic) support
- Dark/light compatible

### Animation Details
- Page transitions with fade/slide effects
- Button hover and tap animations
- Loading spinner
- Success confetti animation
- Staggered list animations
- Floating background elements

## 📱 Responsive Design

- **Mobile**: Optimized for touchscreen, single column
- **Tablet**: 2-column layouts
- **Desktop**: Full 3-column layouts
- **Landscape**: Adjusted spacing and fonts

## 🔄 Adding More Students/Doctors

### Add Students
Edit `backend/data/students.json`:
```json
[
  { "id": "STU001", "name": "اسم الطالب" },
  { "id": "STU002", "name": "اسم آخر" }
]
```

### Add Doctors
Edit `backend/data/doctors.json`:
```json
[
  { "id": "DOC001", "name": "د. الاسم الأول" },
  { "id": "DOC002", "name": "د. الاسم الثاني" }
]
```

## 🚀 Deployment

### Heroku (Backend)
```bash
cd backend
heroku create whatsapp-groups-api
git push heroku main
```

### Vercel (Frontend)
```bash
cd frontend
vercel
```

### Environment Variables
Update `.env` files with production URLs and settings

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Kill process on port 5000 (backend)
npx kill-port 5000

# Kill process on port 3000 (frontend)
npx kill-port 3000
```

### CORS Errors
- Ensure backend is running on port 5000
- Check Vite proxy settings in `vite.config.js`

### Data Not Persisting
- Check permissions on `backend/data/` folder
- Ensure JSON files are readable/writable

## 📚 Future Enhancements

- [ ] MongoDB integration
- [ ] User authentication
- [ ] Email notifications
- [ ] SMS alerts
- [ ] Real reCAPTCHA
- [ ] Advanced analytics
- [ ] Dark mode toggle
- [ ] Multi-language support
- [ ] Docker containerization
- [ ] Payment integration

## 📄 License

This project is open source and available for educational and commercial use.

## 👨‍💻 Support

For issues or questions, please create an issue in the repository or contact the developer.

---

**Happy Coding! 🚀**

Build with ❤️ using React, Node.js, and Tailwind CSS
