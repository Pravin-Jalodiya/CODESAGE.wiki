# User Endpoints

## Get Users

### Endpoint
`/users`

### Description
Fetch users with optional pagination. If limit and offset are provided, returns users accordingly. Otherwise, all users are returned.

### Request
- **Method**: GET 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `limit`: integer, example: 3, description: "Limit the number of users returned. If not provided, all users will be returned."
    - `offset`: integer, example: 0, description: "Offset for pagination."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/users?limit=1' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNDQ2NTYsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImEyMWUxYzNkLTIyY2ItNGE5YS05N2VkLTA3ZjUwZDY4Mzg1ZiIsInVzZXJuYW1lIjoiYWRtaW4ifQ.CF9fCrDOoFqtmlBNJenP9d3vb-n-cxCAx_EZcQGAL2g'
    ```

### Responses
- **200: Fetched users successfully**
    ```json
    {
    "code": 200,
    "message": "Fetched users successfully",
    "total": 2,
    "users": [
        {
            "role": "user",
            "username": "pravin",
            "name": "rebel",
            "email": "pravin@gmail.com",
            "organisation": "Watchguard",
            "country": "brazil",
            "is_banned": false,
            "leetcode_id": "PravinJalodiya",
            "last_seen": "2024-09-30T03:03:48.662667Z"
        },
        {
            "role": "user",
            "username": "njw0r2qreoh5w",
            "name": "Jose Monahan",
            "email": "daisha17@gmail.com",
            "organisation": "XYZ Company",
            "country": "India",
            "is_banned": false,
            "leetcode_id": "Anish_Sharma22",
            "last_seen": "2024-10-02T12:55:38.005651Z"
        }
    ]
}
    ```
- **400: Bad Request - Invalid parameters**
    ```json
    {
        "error_code": 1100,
        "message": "Invalid limit: must be a positive number / Invalid offset: must be a non-negative number"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Error fetching users"
    }
    ```

## Update User Profile

### Endpoint
`/users/update-profile`

### Description
Update the user's profile.

### Request
- **Method**: PATCH 
- **Header**:
  - Content-Type: application/json
  - Authorization: Bearer `<token>`
- **Body**:
    ```json
    {
        "username": "newUsername123",
        "password": "NewS3cur3P@assw0rd!",
        "name": "Pravin",
        "email": "pravin@example.com",
        "organisation": "NewOrg Inc.",
        "country": "USA"
    }
    ```
- **Curl Command**:
    ```sh
    curl --location --request PATCH 'http://localhost:8080/users/update-profile' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6ZmFsc2UsImV4cCI6MTcyNzU5NDcwMywicm9sZSI6InVzZXIiLCJ1c2VySWQiOiI4YWM4M2QxZS01ZTlmLTQ1ODgtOTZlZi05ZmEwMGUxY2JlNTMiLCJ1c2VybmFtZSI6InByYXZpbiJ9.zOjTa4PK0KhziIO-l1FUqE3XYMz9KykPtSyOujcqqHI' \
    --data '{
        "id": "Pravin"
    }'
    ```

### Responses
- **200: User profile updated successfully**
    ```json
    {
        "code": 200,
        "message": "User profile updated successfully"
    }
    ```
- **400: Bad Request - Various validation errors**
    ```json
    {
        "error_code": 1100,
        "message": "Empty request body / Invalid request body / Invalid username / Invalid password / Invalid name / Invalid email format / Unsupported email domain / Invalid organization name / Invalid country name / Found invalid field(s): invalid_field"
    }
    ```
- **403: Forbidden - Attempt to update restricted fields**
    ```json
    {
        "error_code": 2200,
        "message": "Cannot update restricted field(s): id, role, last_seen, leetcode_id, is_banned"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Failed to update user"
    }
    ```

## Get User Profile

### Endpoint
`/users/profile/{username}`

### Description
Fetch the user's profile by username.

### Request
- **Method**: GET 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `username`: string, required, description: "Username of the user."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/users/profile/x9ym34tm5ftubm' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6ZmFsc2UsImV4cCI6MTcyNzU5MTU3Nywicm9sZSI6InVzZXIiLCJ1c2VySWQiOiI4YWM4M2QxZS01ZTlmLTQ1ODgtOTZlZi05ZmEwMGUxY2JlNTMiLCJ1c2VybmFtZSI6InByYXZpbiJ9.pa_wpbZOXjOlL0OJUxHCrLK_jcn-U4EOY8mKT02vpFk'
    ```

### Responses
- **200: User profile retrieved successfully**
    ```json
    {
        "code": 200,
        "message": "User profile retrieved successfully",
        "user_profile": {
            "username": "dummy",
            "name": "Dummy User",
            "email": "dummy@gmail.com",
            "leetcodeId": "Anish_Sharma22",
            "organisation": "Dummy Org",
            "country": "India"
        }
    }
    ```
- **400: Bad Request - Invalid username**
    ```json
    {
        "error_code": 1100,
        "message": "Invalid username"
    }
    ```
- **404: Not Found - User not found**
    ```json
    {
        "error_code": 1100,
        "message": "User not found"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Error fetching user profile"
    }
    ```

## Get User Progress

### Endpoint
`/users/progress/{username}`

### Description
Fetch the user's progress by username.

### Request
- **Method**: GET 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `username`: string, required, description: "Username of the user."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/users/progress/x9ym34tm5ftubm' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6dHJ1ZSwiZXhwIjoxNzI3NTkxNTI3LCJyb2xlIjoidXNlciIsInVzZXJJZCI6IjhhYzgzZDFlLTVlOWYtNDU4OC05NmVmLTlmYTAwZTFjYmU1MyIsInVzZXJuYW1lIjoicHJhdmluIn0.3gorrjObA6gQfT0h2Sdiv3NA6r-kDLLy6YuGjo5aSDk'
    ```

### Responses
- **200: Fetched user progress successfully**
    ```json
    {
        "code": 200,
        "message": "Fetched user progress successfully",
        "leetcodeStats": {
            "TotalQuestionsCount": 3298,
            "TotalQuestionsDoneCount": 77,
            "TotalEasyCount": 826,
            "TotalMediumCount": 1726,
            "TotalHardCount": 746,
            "EasyDoneCount": 44,
            "MediumDoneCount": 30,
            "HardDoneCount": 3,
            "recent_ac_submission_title": [
                "Vertical Order Traversal of a Binary Tree",
                "Binary Tree Zigzag Level Order Traversal",
                "Same Tree",
                "Balanced Binary Tree",
                "Diameter of Binary Tree",
                "Maximum Depth of Binary Tree",
                "Reverse String",
                "Reverse Prefix of Word",
                "Merge Intervals",
                "Replace All Digits with Characters"
            ],
            "recent_ac_submissions_title_slugs": [
                "vertical-order-traversal-of-a-binary-tree",
                "binary-tree-zigzag-level-order-traversal",
                "same-tree",
                "balanced-binary-tree",
                "diameter-of-binary-tree",
                "maximum-depth-of-binary-tree",
                "reverse-string",
                "reverse-prefix-of-word",
                "merge-intervals",
                "replace-all-digits-with-characters"
            ]
        },
        "codesageStats": {
            "TotalQuestionsCount": 21,
            "TotalQuestionsDoneCount": 0,
            "TotalEasyCount": 0,
            "TotalMediumCount": 0,
            "TotalHardCount": 0,
            "EasyDoneCount": 0,
            "MediumDoneCount": 0,
            "HardDoneCount": 0,
            "CompanyWiseStats": {},
            "TopicWiseStats": {}
        }
    }
    ```
- **400: Bad Request - Invalid username**
    ```json
    {
        "error_code": 1100,
        "message": "Unauthorized access"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Error fetching data from LeetCode API / Error fetching Codesage stats / Internal server error"
    }
    ```

## Update User Progress

### Endpoint
`/users/progress/{username}`

### Description
Update the user's progress.

### Request
- **Method**: PATCH 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `username`: string, required, description: "Username of the user."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location --request PATCH 'http://localhost:8080/users/progress/x9ym34tm5ftubm' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc0MDUyMjksInJvbGUiOiJ1c2VyIiwidXNlcklkIjoiOGFjODNkMWUtNWU5Zi00NTg4LTk2ZWYtOWZhMDBlMWNiZTUzIiwidXNlcm5hbWUiOiJwcmF2aW4ifQ.Z0InN0g41lEQ_Ap6yIArxIqcQ6NxMN7VtypXOawEDXo'
    ```

### Responses
- **200: User progress updated successfully**
    ```json
    {
        "code": 200,
        "message": "User progress updated successfully"
    }
    ```
- **400: Bad Request**
    ```json
    {
        "error_code": 1100,
        "message": "Invalid user ID"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Error fetching data from LeetCode API / Database error updating user progress / Internal server error"
    }
    ```

## Delete a User

### Endpoint
`/users/delete`

### Description
Delete a specific user by username.

### Request
- **Method**: DELETE 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `username`: string, required, description: "Username of the user to be deleted."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location --request DELETE 'http://localhost:8080/users/delete?username=hero' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6ZmFsc2UsImV4cCI6MTcyNzU5NDcwMywicm9sZSI6InVzZXIiLCJ1c2VySWQiOiI4YWM4M2QxZS01ZTlmLTQ1ODgtOTZlZi05ZmEwMGUxY2JlNTMiLCJ1c2VybmFtZSI6InByYXZpbiJ9.zOjTa4PK0KhziIO-l1FUqE3XYMz9KykPtSyOujcqqHI'
    ```

### Responses
- **200: User deleted successfully**
    ```json
    {
        "code": 200,
        "message": "User deleted successfully"
    }
    ```
- **400: Bad Request - Missing username parameter**
    ```json
    {
        "error_code": 1100,
        "message": "Missing username parameter"
    }
    ```
- **404: Not Found - User not found**
    ```json
    {
        "error_code": 1100,
        "message": "User not found"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Failed to delete user"
    }
    ```

## Get Platform Stats

### Endpoint
`/platform-stats`

### Description
Fetch the platform statistics.

### Request
- **Method**: GET 
- **Header**:
  - Authorization: Bearer `<token>`
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/platform-stats' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcwNTU5NzEsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImEyMWUxYzNkLTIyY2ItNGE5YS05N2VkLTA3ZjUwZDY4Mzg1ZiIsInVzZXJuYW1lIjoiYWRtaW4ifQ.GKH2VepA4-vfSjHNAfyOwoDf3GU2OxDId0aQfW-aTVQ'
    ```

### Responses
- **200: Fetched platform stats successfully**
    ```json
    {
        "code": 200,
        "message": "Fetched platform stats successfully",
        "stats": {
            "ActiveUserInLast24Hours": 38712,
            "TotalQuestionsCount": 2100,
            "DifficultyWiseQuestionsCount": {
                "easy": 8,
                "medium": 11,
                "hard": 2
            },
            "TopicWiseQuestionsCount": {
                "Arrays": 3,
                "Strings": 3,
                "LinkedLists": 3
            },
            "CompanyWiseQuestionsCount": {
                "Google": 10,
                "Facebook": 10,
                "Amazon": 10
            }
        }
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Failed to fetch platform stats"
    }
    ```

## Update User Ban State

### Endpoint
`/users/update-user-ban-state`

### Description
Update the ban state of a user.

### Request
- **Method**: PATCH
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `username`: string, required, description: "Username of the user."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location --request PATCH 'http://localhost:8080/users/update-user-ban-state?username=pravin' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6ZmFsc2UsImV4cCI6MTcyNzU5MzE5MCwicm9sZSI6ImFkbWluIiwidXNlcklkIjoiYTIxZTFjM2QtMjJjYi00YTlhLTk3ZWQtMDdmNTBkNjgzODVmIiwidXNlcm5hbWUiOiJhZG1pbiJ9.ZZJHYzIxkbNfPBzTnsp5lTI1fUj6H1sQ9qgKzkrmy5w'
    ```

### Responses
- **200: User ban state updated successfully**
    ```json
    {
        "code": 200,
        "message": "User has been unbanned successfully"
    }
    ```
- **400: Bad Request**
    ```json
    {
        "error_code": 1100,
        "message": "Bad Request: 'username' query parameter is required"
    }
    ```
- **404: Not Found - User not found**
    ```json
    {
        "error_code": 1100,
        "message": "User not found"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Internal Server Error"
    }
    ```

