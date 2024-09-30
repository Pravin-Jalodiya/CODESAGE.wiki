# Auth Endpoints

## User Signup

### Endpoint
`/auth/signup`

### Description
Signup a new user.

### Request
- **Method**: POST 
- **Header**:
  - Content-Type: application/json
- **Body**:
    ```json
    {
        "standard_user": {
            "username": "Dummy",
            "password": "Dummy@123",
            "name": "Dummy User",
            "email": "dummy@gmail.com",
            "organisation": "Dummy Org",
            "country": "India"
        },
        "leetcode_id": "Anish_Sharma22"
    }
    ```
    Curl Command:
    ```sh
    curl --location 'http://localhost:8080/auth/signup' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "username": "x9yM34TM5FtUBm",
        "password": "*6n`_bxe+R$TL7I",
        "name": "Kelly Davis",
        "email": "Neil39@gmail.com",
        "organisation": "XYZ company",
        "country": "India",
        "leetcode_id": "Anish_Sharma22"
    }'
    ```

### Responses
- **200: User successfully registered**
    ```json
    {
        "code": 200,
        "message": "User successfully registered",
        "user_info": {
            "username": "dummy",
            "organisation": "Dummy Org",
            "country": "India"
        }
    }
    ```
- **400: Bad Request - Validation error**
    ```json
    {
        "code": 400,
        "message": "Invalid request body / Invalid email format / Unsupported email domain"
    }
    ```
- **409: Conflict - User or Email or Leetcode Id already exists**
    ```json
    {
        "code": 409,
        "message": "User already exists / Email already registered / Leetcode id already exists"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "code": 500,
        "message": "Signup failed"
    }
    ```

## User Login

### Endpoint
`/auth/login`

### Description
Login an existing user.

### Request
- **Method**: POST 
- **Header**:
  - Content-Type: application/json
- **Body**:
    ```json
    {
        "username": "dummy",
        "password": "Dummy@123"
    }
    ```
    Curl Command:
    ```sh
    curl --location 'http://localhost:8080/auth/login' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "username": "pravin",
        "password": "Pravin@123"
    }'
    ```

### Responses
- **200: Login successful**
    ```json
    {
        "code": 200,
        "message": "Login successful",
        "role": "user",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```
- **400: Bad Request - Invalid username or password**
    ```json
    {
        "code": 400,
        "message": "Invalid username or password / User not found"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "code": 500,
        "message": "Login failed"
    }
    ```

## User Logout

### Endpoint
`/auth/logout`

### Description
Logout the current user.

### Request
- **Method**: POST 
- **Header**: None
- **Body**: None

    Curl Command:
    ```sh
    curl --location --request POST 'http://localhost:8080/auth/logout'
    ```

### Responses
- **200: Logout successful**
    ```json
    {
        "code": 200,
        "message": "Logout successful"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "code": 500,
        "message": "Logout failed"
    }
    ```
