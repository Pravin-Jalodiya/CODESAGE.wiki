# Question Endpoints

## Get Questions with Filters

### Endpoint
`/questions`

### Description
Fetch questions with optional filters like difficulty, company, and topic, with pagination support.

### Request
- **Method**: GET 
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `limit`: integer, example: 1, description: "Limit the number of questions returned. If not provided, all questions will be returned."
    - `offset`: integer, example: 0, description: "Offset for pagination."
    - `difficulty`: string, description: "Filter questions by difficulty level."
    - `company`: string, description: "Filter questions by company tags."
    - `topic`: string, description: "Filter questions by topic tags."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/questions?limit=1&company=google&difficulty=easy' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJiYW5TdGF0ZSI6ZmFsc2UsImV4cCI6MTcyNzU5NDcwMywicm9sZSI6InVzZXIiLCJ1c2VySWQiOiI4YWM4M2QxZS01ZTlmLTQ1ODgtOTZlZi05ZmEwMGUxY2JlNTMiLCJ1c2VybmFtZSI6InByYXZpbiJ9.zOjTa4PK0KhziIO-l1FUqE3XYMz9KykPtSyOujcqqHI' \
    --data ''
    ```

### Responses
- **200: Fetched questions successfully**
    ```json
    {
        "code": 200,
        "message": "Fetched questions successfully",
        "questions": [
            {
                "question_id": "200",
                "question_title": "number of islands",
                "difficulty": "medium",
                "question_link": "https://leetcode.com/problems/number-of-islands",
                "topic_tags": ["array", "depth-first-search"],
                "company_tags": ["tesla", "google"]
            }
        ],
        "total": 11,
        "limit": 1,
        "offset": 0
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
        "message": "Error fetching questions"
    }
    ```

## Add Questions from File

### Endpoint
`/questions`

### Description
Upload a CSV file to add questions.

### Request
- **Method**: POST 
- **Header**:
  - Authorization: Bearer `<token>`
  - Content-Type: multipart/form-data
- **Body**: form-data (csv file attached)
- **Curl Command**:
    ```sh
    curl --location 'http://localhost:8080/questions' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3Mjc1ODIzMjUsInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImEyMWUxYzNkLTIyY2ItNGE5YS05N2VkLTA3ZjUwZDY4Mzg1ZiIsInVzZXJuYW1lIjoiYWRtaW4ifQ.OELH2Uq45F6g45KoDdBiqu2_jRkfLxg1j_a6teCnYYQ' \
    --form 'questions_file=@"/Users/pravin/Desktop/CODESAGE/csv/questions_with_slug.csv"'
    ```

### Responses
- **200: Questions added successfully**
    ```json
    {
        "code": 200,
        "message": "Questions added successfully / No new questions found"
    }
    ```
- **400: Bad Request - Invalid file**
    ```json
    {
        "error_code": 1100,
        "message": "Error parsing form data"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Error retrieving the file / Error creating temporary file / Error saving the file / Error processing the file"
    }
    ```

## Delete a Question

### Endpoint
`/question`

### Description
Delete a specific question.

### Request
- **Method**: DELETE
- **Header**:
  - Authorization: Bearer `<token>`
- **Parameters**:
    - `id`: string, required, description: "Question ID to delete."
- **Body**: None
- **Curl Command**:
    ```sh
    curl --location --request DELETE 'http://localhost:8080/question?id=1' \
    --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3MjcxNDYyOTksInJvbGUiOiJhZG1pbiIsInVzZXJJZCI6ImEyMWUxYzNkLTIyY2ItNGE5YS05N2VkLTA3ZjUwZDY4Mzg1ZiIsInVzZXJuYW1lIjoiYWRtaW4ifQ.0OzVL9WssOPtSyfG4gVQrQOx-xKaT7haGEdx2ZteMtM'
    ```

### Responses
- **200: Question deleted successfully**
    ```json
    {
        "code": 200,
        "message": "Question deleted successfully"
    }
    ```
- **400: Bad Request - Invalid question ID**
    ```json
    {
        "error_code": 1100,
        "message": "Invalid question ID"
    }
    ```
- **404: Not Found - Question not found**
    ```json
    {
        "error_code": 1100,
        "message": "Question not found"
    }
    ```
- **500: Internal Server Error**
    ```json
    {
        "error_code": 9900,
        "message": "Failed to connect to database / Failed to execute query / Internal server error"
    }
    ```
