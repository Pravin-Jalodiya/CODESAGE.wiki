# Codesage Wiki

## Table of Contents
1. [Introduction](#introduction)
2. [Key Features](#key-features)
    - [User Management](#user-management)
    - [Question Management](#question-management)
    - [LeetCode Integration](#leetcode-integration)
    - [Admin Dashboard](#admin-dashboard)
    - [Data Integrity and Maintenance](#data-integrity-and-maintenance)
3. [Database Schema](#database-schema)
    - [Users Table](#users-table)
    - [Questions Table](#questions-table)
    - [Users Progress Table](#users-progress-table)
4. [Potential Use Cases](#potential-use-cases)
    - [For Users](#for-users)
    - [For Admins](#for-admins)
5. [Future Enhancements](#future-enhancements)
6. [API Documentation](#api-documentation)

## Introduction

Welcome to **Codesage**, a comprehensive platform designed to help users practice and master Data Structures and Algorithms (DSA) by solving LeetCode questions. Codesage allows users to filter questions based on difficulty, topics, and company tags, and tracks their progress over time. Admins can manage questions, users, and platform statistics. The platform is backed by a robust PostgreSQL database with three main tables: users, questions, and users progress.

## Key Features

### User Management
- **Registration and Authentication**: Users can sign up and log in using their username and password.
- **Role-Based Access**: The platform supports different roles ("user" and "admin"), allowing role-based access to various features.
- **User Activity Tracking**: The `last_seen` field records when a user was last active.

### Question Management
- **Filter and Search**: Users can filter questions by difficulty, topics, and company tags.
- **Admin Capabilities**: Admins can manage the list of questions, add new ones, and edit existing questions.

### LeetCode Integration
- Users can link their LeetCode accounts (`leetcode_id`) to fetch statistics, such as the number of problems solved across different difficulty levels.

### Admin Dashboard
- **User Management**: Admins can view the number of active users, ban/unban users.
- **Platform Statistics**: Admins can see the total number of questions and various other metrics.

### Data Integrity and Maintenance
- **Foreign Key Constraints**: `user_id` in `users_progress` references `users(id)` with `ON DELETE CASCADE`, ensuring that when a user is deleted, their progress records are also removed.
- **Unique Constraints**: Ensure no duplicate usernames, emails, or LeetCode IDs.
- **Array Fields**: Use arrays (`VARCHAR[]`) for `company_tags` and `topic_tags` in the `questions` table to store multiple tags efficiently.

## Database Schema

### Users Table
This table stores information about users on the platform, including both regular users and admins.

- `id`: Unique identifier for each user (UUID).
- `username`: The username chosen by the user (VARCHAR, unique).
- `password`: The hashed password for the user (VARCHAR).
- `name`: The full name of the user (VARCHAR).
- `email`: The email address of the user (VARCHAR, unique).
- `role`: Specifies whether the user is an "admin" or a regular "user".
- `last_seen`: Timestamp of the user's last activity on the platform.
- `organisation`: The user's affiliated organization (VARCHAR).
- `country`: The user's country of residence (VARCHAR).
- `leetcode_id`: The user's LeetCode ID, used for fetching their LeetCode stats (Nullable for admins).
- `is_banned`: A boolean flag indicating if the user is banned (Nullable for admins, default is FALSE).

**Purpose**:
This table holds the core user data, managing both authentication and user roles, and tracks user status like activity and ban status.

### Questions Table
This table stores the details of the LeetCode questions available on the platform.

- `title_slug`: A URL-friendly version of the question title, serving as the primary key (VARCHAR).
- `question_id`: The unique ID of the question (INT).
- `title`: The human-readable title of the question (VARCHAR).
- `difficulty`: The difficulty level of the question (e.g., "Easy", "Medium", "Hard") (VARCHAR).
- `link`: The URL link to the LeetCode question (VARCHAR).
- `company_tags`: An array of companies that have asked this question in interviews (VARCHAR[]).
- `topic_tags`: An array of topic tags related to the question (VARCHAR[]).

**Purpose**:
This table provides detailed information about each DSA question, enabling users to filter questions based on difficulty, topic, and company tags. The `title_slug` uniquely identifies each question and is used to link questions with user progress.

### Users Progress Table
This table tracks the progress of users in solving LeetCode questions.

- `user_id`: References the `id` in the `users` table (UUID). Acts as the primary key and a foreign key with `ON DELETE CASCADE`.
- `title_slugs`: An array of `title_slug` values from the `questions` table, indicating the questions solved by the user (VARCHAR[]).

**Purpose**:
This table maintains a record of which questions each user has solved, helping users track their progress and visualize their learning journey.

## Potential Use Cases

### For Users
- Practice DSA questions filtered by company, difficulty, and topics.
- Track progress over time with a personalized dashboard.
- Link LeetCode accounts to track stats across platforms.

### For Admins
- Manage the list of questions and user base.
- View platform statistics and active users.
- Ensure a safe and well-maintained platform by monitoring user activity.

## Future Enhancements

- **Leaderboard**: Add a leaderboard to showcase top performers.
- **Custom Question Sets**: Allow users to create custom sets of questions for targeted practice.
- **Detailed Analytics**: Offer insights into user progress and performance trends.
- **Gamification**: Introduce badges and rewards for milestones reached.

## API Documentation

For detailed API documentation, please refer to our [Swagger page](https://bettergpt.chat/#).
