# Rovo Dev Instructions: Backend Data Service API

## Project Overview
Build a complete backend data service API using Node.js, Express, and MongoDB with JWT authentication. This API will serve as the foundation for a full-stack web application with two levels of user access.

## Technical Requirements

### Core Technologies
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (hosted on MongoDB Atlas recommended)
- **ODM**: Mongoose for database object modeling
- **Authentication**: JSON Web Tokens (JWT)
- **Security**: Password encryption (bcrypt recommended)

### Project Structure
Create the following file structure:
```
backend/
├── package.json
├── server.js (main entry point)
├── models/
│   └── User.js
├── routes/
│   ├── user.js
│   └── auth.js
├── middleware/
│   └── auth.js (JWT validation middleware)
├── config/
│   └── database.js
└── .env (environment variables)
```

## API Endpoints Implementation

### 1. User Endpoint (`/user`)
Implement full CRUD operations:

- **GET /user** - Get all users
- **POST /user** - Create new user
- **GET /user/:id** - Get single user by ID
- **PUT /user/:id** - Update user by ID
- **DELETE /user/:id** - Delete user by ID

### 2. Authentication Endpoint (`/auth`)
Implement authentication functionality:

- **POST /auth/signin** - User sign in
  - Validate email and password
  - Decrypt stored password
  - Generate and return JWT token
- **GET /auth/validate** - Validate JWT token
  - Verify token validity
  - Return decrypted token data

## User Data Schema
Create a Mongoose schema with the following required fields:

```javascript
{
  _id: ObjectId (auto-generated),
  firstName: String (required),
  lastName: String (required),
  email: String (required, unique),
  password: String (required, encrypted),
  bio: String,
  accessLevel: Number (required)
}
```

## Implementation Details

### 1. Database Setup
- Connect to MongoDB using Mongoose
- Use environment variables for database connection string
- Implement proper error handling for database connections

### 2. Password Security
- Hash passwords before storing in database (use bcrypt)
- Compare hashed passwords during authentication
- Never store plain text passwords

### 3. JWT Implementation
- Generate JWT tokens upon successful authentication
- Include user information in token payload
- Implement token validation middleware
- Set appropriate token expiration

### 4. Error Handling
- Return proper HTTP status codes
- Provide user-friendly error messages in JSON format
- Log errors to console for debugging
- Handle validation errors, authentication errors, and database errors

### 5. API Response Format
All responses must be in JSON format with consistent structure:
```javascript
// Success response
{
  success: true,
  data: {...},
  message: "Operation successful"
}

// Error response
{
  success: false,
  error: "Error message",
  message: "User-friendly error description"
}
```

## Environment Configuration
Create a `.env` file with:
```
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=24h
```

## Database Population
- Create at least 10 user documents in the database
- Include users with different access levels
- Ensure all required fields are populated

## Testing Requirements
- Test all endpoints using Postman
- Verify CRUD operations work correctly
- Test authentication flow (signin and validate)
- Verify error handling for invalid requests
- Test with both valid and invalid JWT tokens

## Code Documentation
- Add comprehensive comment blocks above major code sections
- Explain the purpose and functionality of each route
- Document middleware functions
- Include inline comments for complex logic

## Validation and Middleware
- Implement input validation for all endpoints
- Create authentication middleware for protected routes
- Validate required fields in POST and PUT requests
- Sanitize user input to prevent injection attacks

## Security Best Practices
- Use CORS middleware if needed
- Implement rate limiting (optional but recommended)
- Validate and sanitize all user inputs
- Use HTTPS in production (environment dependent)
- Keep JWT secrets secure

## Development Workflow
1. Initialize Node.js project with npm
2. Install required dependencies
3. Set up database connection
4. Create user model and schema
5. Implement authentication routes
6. Implement user CRUD routes
7. Add error handling and validation
8. Test all endpoints thoroughly
9. Document code properly
10. Populate database with test users

## Dependencies to Install
```bash
npm install express mongoose bcryptjs jsonwebtoken cors dotenv
npm install --save-dev nodemon
```

## Success Criteria
- All CRUD operations working correctly
- Authentication system fully functional
- Proper error handling and status codes
- Database contains minimum 10 users
- All responses in JSON format
- Code properly documented
- API testable via Postman

## Final Deliverables
- Complete backend project folder
- All source code files
- Environment configuration
- Database with populated user data
- Fully functional API ready for testing

Remember: This is a backend-only assessment. No frontend or visual design is required. Focus on creating a robust, well-documented API that handles user management and authentication securely.