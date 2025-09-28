# React Demo App – Technical Interview Task

**Author:** Lamia Sehli

## Description
A simple React web application with Login, Main, and Detail pages.  
Used for technical interview assessment demonstrating: React Hooks, API integration, routing, and clean UI design.

## Pages

### 1. Login Page
- Input fields: phone number (validated to start with +254) and password (min 6 characters)  
- Mock login logic, redirects to Main Page on success  
- Shows error messages for invalid input  

### 2. Main Page
- Displays a list of users fetched from JSONPlaceholder API  
- Search bar filters the list dynamically  
- Clicking a user navigates to Detail Page  

### 3. Detail Page
- Displays detailed information about selected user  
- Button to navigate back to Main Page  

## Technologies Used
- React.js (Functional Components & Hooks)  
- React Router for routing  
- LocalStorage for login state  
- Fetch API for data retrieval  
- CSS for responsive styling  

## File Structure
react-demo-app/
├─ public/
├─ src/
│ ├─ pages/
│ │ ├─ LoginPage.jsx
│ │ ├─ MainPage.jsx
│ │ └─ DetailPage.jsx
│ ├─ styles/
│ │ ├─ LoginPage.css
│ │ ├─ MainPage.css
│ │ └─ DetailPage.css
│ ├─ App.js
│ ├─ index.js
│ └─ reportWebVitals.js
├─ .gitignore
├─ package.json
├─ package-lock.json
└─ README.md


## Installation & Setup
```bash
# Navigate to the project folder
cd react-demo-app

# Install dependencies
npm install

# Start the development server
npm start


Open http://localhost:3000
 to view the app.

Testing

Unit testing can be done using Jest and React Testing Library.
Example test file: App.test.js

npm test

Notes

Responsive design for mobile and desktop

LocalStorage maintains login state

Simple and clean UI for easy user interaction
