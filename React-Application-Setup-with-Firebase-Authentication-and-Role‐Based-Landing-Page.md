# React Application Setup with Firebase Authentication and Role-Based Landing Page

## Overview

This document outlines the structure and implementation plan for the Labyrinth UI React application. The application will use Firebase for email/password authentication and will feature role-based routing to direct users to different sections based on their roles. The overall design will have a dark, dungeon-like theme with placeholders for future images.

## Key Features and Structure

### 1. Opening Page

- The initial landing page will provide information about the app and options to log in or create an account.
- The page will feature a dark, dungeon-like aesthetic with space reserved for future images and graphics.
- There will be clear and user-friendly buttons for "Login" and "Create Account".

### 2. Authentication

- **Firebase Authentication**: Utilize Firebase to handle email and password authentication securely.
- **Login and Create Account Forms**:
  - **Login Form**: Users can enter their email and password to log in.
  - **Create Account Form**: Users can register with an email and password. This form will include:
    - Password verification.
    - Password strength meter.
    - Configurable password requirements (e.g., minimum length, special characters, etc.).
- **Error Handling**: Provide user feedback on errors such as incorrect password, invalid email, etc.

### 3. Role-Based Routing

- After successful login, users are redirected based on their role:
  - **Staff**: Access to a dashboard with options to navigate to Player, Moderator, or Staff sections.
  - **Moderator**: Access to a dashboard with options to navigate to Player or Moderator sections.
  - **Player**: Directly navigated to the Player section.
- The application will check the user's role from Firebase and redirect accordingly.

## Implementation Steps

### 1. Set Up Firebase Authentication

Before implementing Firebase authentication, set up Firebase for your project:

- **Create a Firebase Project**: Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
- **Enable Email/Password Authentication**: Navigate to the "Authentication" section in Firebase Console, then to "Sign-in method", and enable "Email/Password".
- **Install Firebase**: Install Firebase in your React project:

  ```bash
  npm install firebase
