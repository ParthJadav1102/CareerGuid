# J&K College Guidance Platform

## 🎯 Problem Statement
Students in J&K face confusion when choosing between Arts, Science, Commerce, or vocational streams, leading to poor choices, dropouts, and declining college enrollment (40–50%). This platform provides personalized guidance and connects students with local colleges.

## 🌐 Solution Overview
A comprehensive digital guidance platform with dual dashboards:
- **Student Side**: Aptitude quizzes, AI recommendations, college directory, career mapping
- **College/Teacher Side**: Course management, analytics, student engagement tools

## 🏗️ System Architecture

### Technology Stack
- **Frontend Web**: Next.js 14 with TypeScript
- **Mobile App**: React Native with Expo
- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT with role-based access
- **AI Engine**: Custom recommendation algorithm
- **Deployment**: Vercel (frontend), Railway (backend), Supabase (database)

### Project Structure
```
jk-guidance-platform/
├── backend/                 # Node.js API server
├── frontend/               # Next.js web application
├── mobile/                 # React Native mobile app
├── shared/                 # Shared types and utilities
└── docs/                   # Documentation and diagrams
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL
- Git

### Installation
```bash
# Clone repository
git clone <repo-url>
cd jk-guidance-platform

# Install dependencies for all projects
npm run install:all

# Setup environment variables
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Setup database
npm run db:setup

# Start development servers
npm run dev
```

## 📱 Features

### Student Dashboard
- ✅ Aptitude & Interest Assessment
- ✅ AI-Powered Course Recommendations
- ✅ Interactive Career Path Mapping
- ✅ Local College Directory
- ✅ Timeline Tracker & Alerts
- ✅ Personalized Learning Path

### College/Teacher Portal
- ✅ Course & Program Management
- ✅ Student Analytics & Insights
- ✅ Event & Scholarship Management
- ✅ Push Notification System
- ✅ Student Q&A Support
- ✅ Enrollment Tracking

## 🎯 Target Metrics
- Support 50,000+ students
- Reduce decision time by 60%
- Increase college enrollment by 25%
- 90% student satisfaction rate

## 📊 Database Schema
See `docs/database-schema.md` for detailed ER diagram and table structures.

## 🔗 API Documentation
API endpoints documentation available at `/api/docs` when running the backend server.

## 🚀 Deployment
- **Frontend**: Vercel
- **Backend**: Railway
- **Database**: Supabase
- **Mobile**: Expo Application Services (EAS)

## 📄 License
MIT License - See LICENSE file for details.
