## Login User

This endpoint allows users to log in using their credentials.

- **HTTP Method:** POST
- **URL:** `/jwt/login`

### Request

#### Request Body

The request body should be a JSON object containing the user's login credentials.

```json
{
    "email": "user@example.com",
    "password": "password123"
}
email (string): User's email address.
password (string): User's password.
Response
Upon successful login, the API will respond with a token. If the provided email or password is incorrect, the API will respond with an error message.

Successful Response
json
Copy code
{
    "code": "200",
    "message": "Login successful",
    "token": "your_auth_token_here"
}
Error Response
json
Copy code
{
    "code": "401",
    "message": "Invalid username or password!"
}