# 🛠️ Troubleshooting and FAQs

### Common Issues:

- **Frontend 404 Error?**
  - Make sure VITE_API_URL is correctly pointing to your backend server.

- **Google OAuth not working?**
  - Check if your Google credentials and authorized redirect URIs are correctly set.

- **Database connection error?**
  - Verify your MONGO_URI is correct and MongoDB service is up.

- **Images not uploading?**
  - Ensure multer middleware is correctly configured and server has permission to store files.

### FAQs:

**Q: Can I book a property without logging in?**  
A: No, you must be logged in to book a room.

**Q: How do I become an admin?**  
A: Admin roles are manually assigned from the database.

**Q: Can I review a property without booking?**  
A: No, only users who have completed a booking can leave a review.
