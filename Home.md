# Munchies Recipe Application - User Guide

## Overview
###  Welcome to the Munchies Recipe Application! 

This project is built using the **MERN** Stack:

* **MongoDB**: Database for storing recipes.

* **Express.js**: Backend framework for handling API requests.

* **React.js**: Frontend library for building the user interface.

* **Node.js**: Runtime environment for the backend.


This application allows users to:

* Browse recipes.
* Create and edit their own recipes.
* Explore featured dishes.

### Features
* Homepage: Introduction to the platform with featured sections.
* Recipe Management: Add, edit, delete and view recipes.
* Footer: Consistent footer with navigation links and contact information.
* Navbar: Reacts to a smaller screen.

## Tech Stack

**Frontend**

* React: User interface library.
* Axios: HTTP client for API requests.
* CSS: For styling components.

**Backend**

* Node.js: JavaScript runtime for the server.
* Express: Framework for handling routing and API logic.
* Nodemon: Development tool for automatically restarting the server during code changes.

**Database**
* MongoDB: NoSQL database for storing recipe data.

### Setup Instructions

**Prerequisites**

Before you begin, ensure you have the following installed:

1. [Node.js](https://nodejs.org/) (v16 or higher)
1. [MongoDB](https://www.mongodb.com/)
1. [Git](https://git-scm.com/)

**Step 1: Clone the Repository**

`git clone https://github.com/yourusername/your-repo-name.git`
`cd your-repo-name`

**Step 2: Install Dependencies**

Install dependencies for both the backend and frontend.

`npm install`

**Step 3: Setup Environment Variables**

**Create a .env file in the root directory and add the following:**

`MONGO_URI=your_mongodb_connection_string`
`PORT=4000`

**Step 4: Start the Backend Server**
Run the backend server with Nodemon for automatic restarts during development:

`nodemon server.js`

**Step 5: Start the Frontend**

Navigate to the client folder and start the React development server:

`npm start`

## Usage
### Homepage
* Displays the platform's introduction and navigation options.
* Highlights featured recipes.
### Read Page
* Displays all recipes stored in the database.
* Recipes are arranged vertically for easy browsing.
### Actions:
* Edit Recipe: Navigate to the edit page to update a recipe.
* Delete Recipe: On the edit page you can click to delete a recipe.

## Create Page
Use the "Create Recipe" form to add new recipes.

### Required Fields:
* Title
* Time
* Calories
* Instructions
* Image URL

**Steps:**
* Fill out all required fields.
* Click Submit to save the recipe.

### Edit Page
The "Edit Recipe" page displays a pre-filled form with existing recipe details.

**Steps:**
1. Modify the fields you want to update.
1. Click Save to apply the changes.
1.  Or delete

## Error Handling
## Common Issues
1. Database Connection Failed:

* Verify that the MONGO_URI in the server.js file is correct.
* Ensure MongoDB is running locally or accessible via a cloud service.

1. API Not Responding:

* Confirm the backend server is running: npm run dev in the root directory.
* Verify that the frontend is connected to the correct API endpoint.

1. Images Not Loading:

* Ensure the URL in the image field is valid and publicly accessible.
Contributing

### Future Enhancements
* Add user authentication for personalized recipe saving.
* Include image upload functionality for recipes.
* Implement pagination for the recipe list.

### Note:
This was my Data Representation and Querying Christmas Project 
and I had a fun time doing it and hope to expand on this in the future