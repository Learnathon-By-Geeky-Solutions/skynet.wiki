# 🔧 Setup Guide

Follow these steps to run the project locally:

## Prerequisites
- Node.js (v18 or above recommended)
- npm
- MongoDB Atlas or Local MongoDB
- Google Developer Console Credentials (for OAuth)

## 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

## 2. Install Dependencies

Open two terminals:
   - For the frontend:
     ```bash
     cd frontend
     npm install
     ```
   - For the backend:
     ```bash
     cd backend
     npm install


## 3. Environment variables
Create a .env file in both frontend and backend directories.
   
   - **Frontend (`frontend/.env`)**:
     ```bash
     VITE_API_URL=<your-backend-api-url>
     ```

   - **Backend (`backend/.env`)**:
     ```bash
     PORT=<your-port>
     MONGO_URI=<your-mongodb-connection-string>
     GOOGLE_CLIENT_ID=<your-google-client-id>
     GOOGLE_CLIENT_SECRET=<your-google-client-secret>
     GOOGLE_CLIENT_HOST=<your-google-redirect-uri>
     GOOGLE_SERVER_HOST=<your-server-host>
     SESSION_SECRET=<your-session-secret>
     JWT_SECRET=<your-jwt-secret>
     CSRF_SECRET=<your-csrf-secret>
     ```
## 4. Run The Project
 - Run frontend
```bash
cd frontend
npm run dev
```

 - Run backend
```bash
cd backend
npm run dev
```
### The app should now be running locally at:

Frontend: http://localhost:5173

Backend API: http://localhost:4000
