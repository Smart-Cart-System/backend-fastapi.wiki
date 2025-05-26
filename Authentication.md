## **Authentication Module Documentation for Frontend**

### **Endpoints**

#### 1. **User Signup**
- **URL**: `/auth/signup`
- **Method**: `POST`
- **Description**: Creates a new user account with encrypted password.
- **Request Body**: `UserCreate` schema
- **Response**:
  - **200 OK**: User created successfully, returns `User` schema.
  - **400 Bad Request**: Username already registered.

#### 2. **User Login**
- **URL**: `/auth/login`
- **Method**: `POST`
- **Description**: Authenticates user credentials and returns access token.
- **Request Body**: OAuth2 form data with `username` and `password`
- **Response**:
  - **200 OK**: Returns authentication token and user ID.
    ```json
    {
      "access_token": "string",
      "token_type": "bearer",
      "user_id": "integer"
    }
    ```
  - **401 Unauthorized**: Incorrect username or password.

### **Schemas**

#### 1. **`UserCreate`**
- **Fields**:
  - `username` (str): Unique username for the account.
  - `email` (str): User's email address.
  - `password` (str): Plain text password (will be hashed).
  - `mobile` (str): User's mobile number.
  - `age` (int): User's age.

#### 2. **`User`**
- **Fields**:
  - `id` (int): Unique user identifier.
  - `username` (str): User's username.
  - `email` (str): User's email address.
  - `mobile` (str): User's mobile number.
  - `age` (int): User's age.
  - `hashed_password` (str): Encrypted password (for internal use).

### **Authentication Flow**

#### **Token Management**
- **Token Type**: Bearer token
- **Expiration**: 6 hours from creation
- **Usage**: Include in Authorization header as `Bearer <token>` for protected endpoints

#### **Security Features**
- **Password Hashing**: All passwords are encrypted using secure hashing algorithms
- **Token-Based Authentication**: Uses JWT tokens for session management
- **Username Uniqueness**: Prevents duplicate usernames during registration

### **Error Handling**

#### **Common Error Responses**
1. **400 Bad Request**: Username already exists during signup
2. **401 Unauthorized**: Invalid credentials during login
3. **422 Unprocessable Entity**: Invalid request data format

### **Frontend Integration Notes**

#### **Signup Process**
1. Collect user information (username, email, password, mobile, age)
2. Send POST request to `/auth/signup`
3. Handle success/error responses appropriately
4. Redirect to login or auto-login on success

#### **Login Process**
1. Collect username and password
2. Send POST request to `/auth/login` with form data
3. Store returned `access_token` securely (localStorage/sessionStorage)
4. Store `user_id` for user-specific operations
5. Include token in subsequent API requests

#### **Token Storage Recommendations**
- Store access token securely in browser storage
- Include token expiration handling (6-hour limit)
- Implement token refresh mechanism if needed
- Clear token on logout