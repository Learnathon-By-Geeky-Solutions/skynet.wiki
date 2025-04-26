**Environment variables**:
Create a .env file in both frontend and backend directories.
   
   - **Frontend (`frontend/.env`)**:
     ```
     VITE_API_URL=<your-backend-api-url>
     ```

   - **Backend (`backend/.env`)**:
     ```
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