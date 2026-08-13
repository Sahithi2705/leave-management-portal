# Employee Leave Management Portal

A comprehensive cloud-based leave management system built with React, Node.js, and MongoDB. This application streamlines the leave request process for employees and enables efficient leave management for HR and managers.

## 🎯 Problem Statement

Organizations struggle with manual leave management processes, leading to:
- Administrative overhead and paperwork
- Lack of transparency in leave approvals
- Difficulty tracking leave balances across departments
- Miscommunication between employees and managers
- No centralized leave history or reports

## 💡 Objectives

- Provide a user-friendly platform for employees to request leaves
- Enable managers to review and approve/reject leave requests
- Maintain accurate leave balance records
- Generate leave reports and analytics
- Ensure data security and compliance

## 🏗️ Architecture

### Cloud Deployment Model
- **Multi-tier Cloud Architecture** on Firebase/AWS
- Scalable microservices approach
- Real-time database synchronization
- CDN for static assets

### Key Components
```
┌─────────────────┐
│   React SPA     │ (Vercel/Netlify)
│  (Frontend)     │
└────────┬────────┘
         │ HTTPS
┌────────▼────────┐
│ Node.js API     │ (Railway/Render)
│ (Backend)       │
└────────┬────────┘
         │
┌────────▼────────────┐
│ MongoDB/Firebase    │
│ (Database)          │
└─────────────────────┘
```

## 🛠️ Technologies Used

### Frontend
- **React 18** - UI framework
- **Tailwind CSS** - Styling
- **Axios** - HTTP client
- **React Router** - Navigation
- **Firebase Auth** - Authentication
- **Chart.js** - Analytics

### Backend
- **Node.js** - Runtime
- **Express.js** - API framework
- **MongoDB** - NoSQL database
- **JWT** - Authentication tokens
- **Nodemailer** - Email notifications
- **Multer** - File upload handling

### Cloud Services
- **Firebase Authentication** - User management
- **Firebase Firestore/MongoDB** - Data storage
- **Vercel** - Frontend hosting
- **Railway/Render** - Backend hosting
- **SendGrid/Nodemailer** - Email service

## ✨ Features

### Employee Features
- ✅ User registration and login
- ✅ Submit leave requests with dates and reasons
- ✅ View leave balance and entitlements
- ✅ Track request status (pending, approved, rejected)
- ✅ View leave history and analytics
- ✅ Edit pending requests
- ✅ Cancel approved leaves
- ✅ Download leave certificates

### Manager Features
- ✅ View team's leave requests
- ✅ Approve/reject requests with comments
- ✅ Set department leave policies
- ✅ Monitor team leave balance
- ✅ Generate team reports

### HR/Admin Features
- ✅ Manage leave types and policies
- ✅ Override leave decisions
- ✅ System-wide reports and analytics
- ✅ User management
- ✅ Company-wide leave calendar
- ✅ Set holidays and weekend policies

## 🚀 Getting Started

### Prerequisites
- Node.js v14+
- MongoDB or Firebase account
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Sahithi2705/leave-management-portal.git
cd leave-management-portal
```

2. **Setup Backend**
```bash
cd backend
npm install
cp .env.example .env
# Update .env with your configuration
npm run dev
```

3. **Setup Frontend**
```bash
cd frontend
npm install
cp .env.example .env
# Update .env with your API endpoints
npm start
```

4. **Access the application**
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## 📋 Default Credentials

- **Admin**: admin@company.com / Admin@123
- **Manager**: manager@company.com / Manager@123
- **Employee**: emp@company.com / Employee@123

## 🌐 Deployment

### Frontend Deployment (Vercel)
```bash
cd frontend
npm run build
vercel deploy
```

### Backend Deployment (Railway/Render)
```bash
cd backend
git push heroku main
```

## 📚 API Documentation

See `backend/API_DOCS.md` for complete API documentation.

## 🧪 Testing

```bash
# Run tests
npm test

# With coverage
npm run test:coverage
```

## 📖 Documentation

- [Architecture Diagram](./docs/architecture.md)
- [Database Schema](./docs/database-schema.md)
- [API Endpoints](./backend/API_DOCS.md)
- [Setup Guide](./docs/SETUP.md)

## 🔐 Security Features

- JWT-based authentication
- Role-based access control (RBAC)
- Data encryption in transit (HTTPS)
- Database encryption at rest
- Input validation and sanitization
- SQL injection prevention
- CSRF protection

## 📊 Cloud Strategy Concepts

- **Scalability**: Auto-scaling based on user load
- **High Availability**: Multi-region deployment
- **Disaster Recovery**: Automated backups
- **Cost Optimization**: Serverless functions where applicable
- **Security**: Zero-trust security model

## 📝 License

This project is licensed under the MIT License - see LICENSE file for details.

## 👥 Support

For issues, questions, or suggestions, please create an issue in the GitHub repository.

---

**Built with ☁️ Cloud Computing Concepts** | **Powered by Vibe Coding Tools**
