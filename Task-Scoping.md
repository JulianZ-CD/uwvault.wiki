## User & Authentication
### **1. User Registration**
**User Story:**  
As a new student, I want to register for an account using my university email, so that I can access course materials specific to my institution.

**Tasks:**
1. **Backend:**
   - Design the API endpoint for user registration (e.g., `/api/register`).
   - Implement email validation logic to ensure the registration email is a valid university email (e.g., via domain verification).
   - Store user information in the database (including email, password hash, registration time, etc.).
   - Implement the functionality to send a verification email (for account activation).
   - Handle error cases during registration (e.g., email already registered, invalid email format).

2. **Frontend:**
   - Create a registration page with form fields (e.g., email, password, confirm password).
   - Implement form validation (e.g., email format, password strength).
   - Call the backend registration API and handle the response (e.g., redirect to the login page upon successful registration or display error messages).
   - Implement a verification email prompt page (guiding users to check their email).

3. **Testing:**
   - Write backend unit tests (e.g., email validation logic, database storage).
   - Write frontend unit tests (e.g., form validation logic).
   - Write end-to-end tests (simulating the user registration flow).

---

### **2. Profile Management**
**User Story:**  
As a registered user, I want to change my username and password.

**Tasks:**
1. **Backend:**
   - Design the API endpoint for updating username and password (e.g., `/api/profile/update`).
   - Implement username update logic (check if the username already exists).
   - Implement password update logic (verify the old password, hash the new password).
   - Ensure the security of update operations (e.g., requiring user re-authentication).

2. **Frontend:**
   - Create a user profile page with forms for updating username and password.
   - Implement form validation (e.g., new password strength, old password matching).
   - Call the backend API to update user information and handle the response (e.g., display success or error messages).
   - Provide a re-authentication flow (e.g., entering the current password).

3. **Testing:**
   - Write backend unit tests (e.g., username and password update logic).
   - Write frontend unit tests (e.g., form validation logic).
   - Write end-to-end tests (simulating the user flow for updating username and password).

---

### **3. Admin User Management**
**User Story:**  
As an admin, I want to view and manage all user accounts, so that I can maintain the integrity of the platform.

**Tasks:**
1. **Backend:**
   - Design API endpoints for admin user management (e.g., `/api/admin/users`).
   - Implement permission control to ensure only admins can access these endpoints.
   - Implement functionality to query, update, and delete user accounts.
   - Add logging to track admin actions.

2. **Frontend:**
   - Create an admin dashboard displaying a list of users (including email, username, registration time, etc.).
   - Implement search and pagination functionality to help admins find users.
   - Provide interfaces for editing and deleting user accounts.
   - Call the backend API to perform admin actions and handle responses.

3. **Testing:**
   - Write backend unit tests (e.g., permission control, user management logic).
   - Write frontend unit tests (e.g., admin dashboard interaction logic).
   - Write end-to-end tests (simulating the admin flow for viewing and managing user accounts).

