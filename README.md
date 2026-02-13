# Event Management System - Production Ready Full Stack Application

## 🚀 System Overview

A comprehensive institutional event resource management system with multi-level approval workflow, role-based access control, and conflict detection.

### Tech Stack
- **Frontend**: React 18
- **Backend**: Spring Boot 3.2 (Java 17)
- **Database**: PostgreSQL
- **Authentication**: JWT
- **Deployment**: Render (Backend) + Netlify (Frontend)

---

## 📋 Features

### Core Functionality
- ✅ Multi-level approval workflow (Coordinator → HOD → Dean → Institution Head)
- ✅ Role-based access control (5 roles)
- ✅ Venue capacity validation
- ✅ Resource availability tracking
- ✅ Time overlap conflict detection
- ✅ Pessimistic locking for concurrency control
- ✅ Minimal conflicting set rejection reasons
- ✅ Event closure with resource release
- ✅ Complete approval history tracking

### Roles
1. **EVENT_COORDINATOR** - Creates events
2. **HOD** - First level approval
3. **DEAN** - Second level approval
4. **INSTITUTION_HEAD** - Final approval
5. **ADMIN_ITC** - System administration

---

## 🛠️ Local Setup Guide

### Prerequisites
- Java 17+
- Node.js 16+
- PostgreSQL 14+
- Maven 3.8+

### Step 1: Database Setup

```bash
# Create PostgreSQL database
psql -U postgres
CREATE DATABASE event_management;
\q
```

### Step 2: Backend Setup

```bash
cd backend

# Set environment variables (Linux/Mac)
export DATABASE_URL=jdbc:postgresql://localhost:5432/event_management
export DB_USERNAME=postgres
export DB_PASSWORD=your_password
export JWT_SECRET=your-super-secret-jwt-key-minimum-256-bits-long
export CORS_ORIGINS=http://localhost:3000

# Windows (Command Prompt)
set DATABASE_URL=jdbc:postgresql://localhost:5432/event_management
set DB_USERNAME=postgres
set DB_PASSWORD=your_password
set JWT_SECRET=your-super-secret-jwt-key-minimum-256-bits-long
set CORS_ORIGINS=http://localhost:3000

# Build and run
mvn clean install
mvn spring-boot:run
```

**Backend will run on**: http://localhost:8080

### Step 3: Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run development server
npm start
```

**Frontend will run on**: http://localhost:3000

### Step 4: Login with Demo Accounts

| Role | Username | Password |
|------|----------|----------|
| Event Coordinator | coordinator | coord123 |
| HOD | hod | hod123 |
| Dean | dean | dean123 |
| Institution Head | head | head123 |
| Admin | admin | admin123 |

---

## 🌐 Production Deployment Guide

### Backend Deployment (Render)

1. **Push code to GitHub**
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin your-repo-url
git push -u origin main
```

2. **Deploy to Render**
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Configure:
     - **Name**: event-management-backend
     - **Region**: Choose closest
     - **Branch**: main
     - **Root Directory**: backend
     - **Runtime**: Java
     - **Build Command**: `mvn clean install`
     - **Start Command**: `java -jar target/event-management-1.0.0.jar`

3. **Add Environment Variables in Render**
   ```
   DATABASE_URL=jdbc:postgresql://your-render-postgres-url/event_management
   DB_USERNAME=your_db_user
   DB_PASSWORD=your_db_password
   JWT_SECRET=your-super-secret-jwt-key-minimum-256-bits-long
   CORS_ORIGINS=https://your-frontend-url.netlify.app
   PORT=8080
   ```

4. **PostgreSQL on Render**
   - Create a PostgreSQL database in Render
   - Copy the **Internal Database URL** 
   - Use it as `DATABASE_URL` (replace `postgres://` with `jdbc:postgresql://`)

### Frontend Deployment (Netlify)

1. **Update Production API URL**
   - Edit `frontend/.env.production`
   ```
   REACT_APP_API_URL=https://your-backend-url.onrender.com/api
   ```

2. **Deploy to Netlify**
   - Go to [Netlify](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Connect GitHub
   - Configure:
     - **Base directory**: frontend
     - **Build command**: `npm run build`
     - **Publish directory**: `frontend/build`

3. **Add Environment Variables in Netlify**
   - Go to Site settings → Environment variables
   - Add: `REACT_APP_API_URL` = `https://your-backend.onrender.com/api`

4. **Deploy**
   - Netlify will auto-deploy on push to main branch

---

## 📡 API Documentation

### Authentication
```
POST /api/auth/login
Body: { "username": "coordinator", "password": "coord123" }
Response: { "token": "jwt-token", "username": "...", "fullName": "...", "role": "..." }
```

### Events
```
POST /api/events - Create event (EVENT_COORDINATOR only)
GET /api/events - Get all events
GET /api/events/my-events - Get my events (EVENT_COORDINATOR)
GET /api/events/pending-approvals - Get pending approvals (HOD/DEAN/HEAD)
GET /api/events/{id} - Get event details
POST /api/events/{id}/approve - Approve/Reject event (HOD/DEAN/HEAD)
POST /api/events/{id}/close - Close event (EVENT_COORDINATOR)
```

### Users (ADMIN_ITC only)
```
GET /api/users - Get all users
POST /api/users - Create user
PUT /api/users/{id} - Update user
DELETE /api/users/{id} - Deactivate user
```

### Venues (ADMIN_ITC for create/update)
```
GET /api/venues - Get all venues
POST /api/venues - Create venue
PUT /api/venues/{id} - Update venue
DELETE /api/venues/{id} - Deactivate venue
```

### Resources (ADMIN_ITC for create/update)
```
GET /api/resources - Get all resources
POST /api/resources - Create resource
PUT /api/resources/{id} - Update resource
DELETE /api/resources/{id} - Deactivate resource
```

---

## 🧪 Testing with Postman

### Example 1: Login
```
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{
  "username": "coordinator",
  "password": "coord123"
}
```

### Example 2: Create Event
```
POST http://localhost:8080/api/events
Authorization: Bearer {your-jwt-token}
Content-Type: application/json

{
  "title": "Tech Conference 2026",
  "description": "Annual technology conference",
  "startTime": "2026-03-15T09:00:00",
  "endTime": "2026-03-15T17:00:00",
  "participantCount": 200,
  "venueId": 1,
  "resourceRequirements": [
    { "resourceId": 1, "quantity": 2 },
    { "resourceId": 2, "quantity": 5 }
  ]
}
```

### Example 3: Approve Event
```
POST http://localhost:8080/api/events/1/approve
Authorization: Bearer {hod-jwt-token}
Content-Type: application/json

{
  "approved": true,
  "comments": "Looks good, approved!"
}
```

---

## 📊 Sample Workflow Scenario

### Scenario: Creating and Approving a Conference

1. **Coordinator creates event**
   - Login as coordinator
   - Create event for "AI Workshop"
   - Status: PENDING

2. **HOD reviews**
   - Login as HOD
   - View pending approvals
   - Approve the event
   - Status: APPROVED_BY_HOD

3. **Dean reviews**
   - Login as Dean
   - View pending approvals
   - Approve the event
   - Status: APPROVED_BY_DEAN

4. **Institution Head reviews**
   - Login as Head
   - View pending approvals
   - Approve the event
   - Status: APPROVED_BY_INSTITUTION_HEAD

5. **Event execution and closure**
   - Login as Coordinator
   - After event completes, close it
   - Status: CLOSED
   - Resources are released

### Rejection Scenario
- If HOD rejects: Status becomes REJECTED immediately
- Rejection reason includes minimal conflicting set
- Event cannot proceed further

---

## 🔒 Security Features

- ✅ BCrypt password hashing
- ✅ JWT token-based authentication
- ✅ Role-based access control with @PreAuthorize
- ✅ CORS configuration for production
- ✅ Input validation with Bean Validation
- ✅ SQL injection prevention with JPA
- ✅ XSS protection via Content Security

---

## 🏗️ Database Schema

### Tables Created (Auto-generated by JPA)
- users
- venues
- resources
- events
- event_resources
- approval_history

### Key Relationships
- User (1) → (N) Events (created_by)
- Event (N) → (1) Venue
- Event (N) → (N) Resources (via event_resources)
- Event (1) → (N) ApprovalHistory

---

## 🐛 Troubleshooting

### Backend won't start
- Check PostgreSQL is running
- Verify environment variables are set
- Ensure port 8080 is not in use

### Frontend can't connect to backend
- Check CORS_ORIGINS includes frontend URL
- Verify API_URL in .env file
- Check network tab for CORS errors

### Login fails
- Verify database has sample data (check DataInitializer)
- Check JWT_SECRET is set properly

### Deployment issues
- Render: Check build logs for errors
- Netlify: Ensure environment variables are set
- Database: Verify connection string format

---

## 📁 Project Structure

```
event-management-system/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/institution/eventmanagement/
│   │   │   │   ├── config/         # Security, CORS, Data Init
│   │   │   │   ├── controller/     # REST Controllers
│   │   │   │   ├── dto/            # Data Transfer Objects
│   │   │   │   ├── entity/         # JPA Entities
│   │   │   │   ├── enums/          # Role, Status Enums
│   │   │   │   ├── exception/      # Global Exception Handler
│   │   │   │   ├── repository/     # JPA Repositories
│   │   │   │   ├── security/       # JWT, UserDetails
│   │   │   │   └── service/        # Business Logic
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── pom.xml
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/     # Reusable components
    │   ├── pages/          # Page components
    │   ├── services/       # API services
    │   ├── styles/         # CSS files
    │   ├── utils/          # Auth utilities
    │   ├── App.js
    │   └── index.js
    ├── .env
    ├── .env.production
    ├── netlify.toml
    └── package.json
```

---

## 🎯 Production Checklist

- [ ] PostgreSQL database created on Render
- [ ] Backend deployed on Render
- [ ] Environment variables configured on Render
- [ ] Frontend built successfully
- [ ] Frontend deployed on Netlify
- [ ] CORS_ORIGINS updated with Netlify URL
- [ ] REACT_APP_API_URL points to Render backend
- [ ] Tested login functionality
- [ ] Tested event creation
- [ ] Tested approval workflow
- [ ] Verified conflict detection works

---

## 📞 Support

For issues or questions:
1. Check logs in Render/Netlify dashboards
2. Verify environment variables
3. Test API endpoints with Postman
4. Check browser console for frontend errors

---

## 📜 License

This project is created for educational purposes.

---

**Deployment URLs (After deployment):**
- Backend: `https://your-app.onrender.com`
- Frontend: `https://your-app.netlify.app`

