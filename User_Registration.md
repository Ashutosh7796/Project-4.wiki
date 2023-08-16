# User Management API Documentation

The User Management API allows you to manage user accounts within your application. You can register new users, login, update user details, and retrieve user information.

## Base URL

The base URL for all API endpoints is: `http://localhost:8080`

## Authentication

This API does not currently require authentication for all endpoints.

## Endpoints

### 1. Register User

Register a new user account using the POST method.

- URL: `POST /user/register`
- Request Body:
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
Response:
Upon successfully registering a user:
json

{
    "code": "Successful",
    "message": "Account created"
}
If the provided email is already registered:
json

{
    "code": "unsuccessful",
    "message": "User Already Exists"
}
If an invalid role is provided during registration:
json

{
    "code": "unsuccessful",
    "message": "Invalid Role"
}

### 2. Login User
Login a user using the POST method.

URL: POST /jwt/login
Request Body:
json

{
    "email": "user@example.com",
    "password": "password123"
}
email (string): User's email address.
password (string): User's password.
Response:
Upon successful login:
json

{
    "code": "200",
    "message": "Login successful",
    "token": "your_auth_token_here"
}
If the provided email or password is incorrect:
json

{
    "code": "401",
    "message": "Invalid username or password!"
}

### 3. Update User Details
Update user details using the PATCH method.

Base URL: http://localhost:8080
URL: PATCH /user/updateUserDetails
Request Body:
json
Copy code
{
    "user_id": 6,
    "fullName": "Himani",
    "email": "himani@example.com",
    "mobile_no": 9876543210,
    "userProfileType": "Employee",
    "profilePhoto": "new-photo.jpg",
    "subType": "Regular"
}
user_id (number): The unique identifier of the user to be updated.
Other fields (same as registration fields): Updated user details.
Response:
Upon successfully updating user details:
json
Copy code
{
    "status": "success",
    "exception": null,
    "message": "User Details Updated"
}
If the provided user ID is incorrect or not found:
json
Copy code
{
    "status": "Unsuccess",
    "exception": "com.Salaryfy.Exception.UserNotFoundException: User not found with ID",
    "message": null
}

### 4. Get All Users
Retrieve all users using the GET method.

Base URL: http://localhost:8080
URL: GET /user/getAllUsers?pageNo={pageNo}
{pageNo}: The page number for pagination (optional).
Response:
Upon successfully retrieving all users:
json
Copy code
{
    "message": "success",
    "list": [
        {
            "email": "himani@example.com",
            "mobile_no": "9876543210",
            "fullName": "Himani",
            "date": null,
            "userProfileType": "Employee",
            "profilePhoto": "new-photo.jpg",
            "subType": "Regular",
            "paymentValidity": null,
            "user_id": 1
        },
        {
            "email": "uu1@example.com",
            "mobile_no": "1234567890",
            "fullName": "John Doe",
            "date": null,
            "userProfileType": "normal",
            "profilePhoto": "profile.jpg",
         }]
}