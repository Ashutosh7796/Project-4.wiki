# API Documentation

This documentation provides information about the User Management API, which allows you to manage user accounts within your application. The API offers endpoints for registering new users, user login, updating user details, and retrieving user information.

## Base URL

The base URL for all API endpoints is: `http://localhost:8080`

## Authentication

Authentication is not currently required for any of the API endpoints.

## Endpoints

### 1. Register User

Register a new user account using the POST method.

- **URL:** `POST /user/register`

#### Request Body

The request body should be a JSON object containing user details for registration.

```json
{
    "email": "user@example.com",
    "password": "password123",
    "mobile_no": 1234567890,
    "role": "USER",
    "fullName": "John Doe",
    "time": "03:40:33",
    "userProfileType": "normal",
    "profilePhoto": "profile.jpg",
    "subType": "basic",
    "paymentValidity": "2023-12-31"
}
email (string): User's email address.
password (string): User's password.
mobile_no (number): User's mobile number.
role (string): User's role (e.g., "USER").
fullName (string): User's full name.
userProfileType (string): User's profile type.
profilePhoto (string): User's profile photo file name.
subType (string): User's subscription type.
paymentValidity (string): User's payment validity date.
Response
Upon successfully registering a user, the API will respond with a success message.

json
Copy code
{
    "code": "Successful",
    "message": "Account created"
}
If the provided email is already registered, the API will respond with an error message.

json
Copy code
{
    "code": "unsuccessful",
    "message": "User Already Exists"
}
If an invalid role is provided during registration, the API will respond with an error message.

json
Copy code
{
    "code": "unsuccessful",
    "message": "Invalid Role"
}

