# 🍽️ CuisineCanvas – Recipe Discovery & Food Management Platform

CuisineCanvas is a food-focused web application built using HTML, CSS, and JavaScript. It provides an interactive platform where users can discover recipes, explore cooking instructions, create their own recipes, save favorites, and manage dietary preferences.

The application features a modern, responsive interface with a warm food-inspired design.

## 📌 Project Overview

CuisineCanvas is designed for food enthusiasts who want to discover, organize, and manage their favorite recipes in one place.

Users can browse recipes, search for dishes, filter recipes based on dietary preferences, view detailed cooking instructions, and create their own recipes.

The application also provides profile management, favorite recipe storage, and customizable food preferences using browser LocalStorage.

## ✨ Features

### 1. 🍲 Recipe Discovery
- Browse available recipes.
- Explore different dishes.
- View recipe cards.
- Search for recipes.
- Filter recipes using dietary tags.

### 2. 📖 Recipe Details
- View individual recipe information.
- Display ingredients.
- View cooking instructions.
- Mark ingredients as completed.
- View recipe reviews and ratings.

### 3. ➕ Create Recipes
- Add new recipes.
- Enter recipe information.
- Dynamically add ingredients.
- Dynamically add cooking steps.
- Validate recipe creation forms.

### 4. ❤️ Favorites Management
- Save favorite recipes.
- Remove recipes from favorites.
- Access saved recipes through the favorites page.
- Persist favorite selections using LocalStorage.

### 5. 👤 User Profile
- Edit personal information.
- Update name and email.
- Manage profile details.
- Maintain user information.

### 6. ⚙️ Dietary Preferences
- Manage dietary preferences.
- Select food avoidances.
- Choose preferred cuisines.
- Save settings in browser LocalStorage.
- Use color-coded preference tags.

### 7. 🔐 Authentication Interface
- Student-style login and signup forms adapted for a recipe platform.
- Form validation.
- User-friendly notifications.

### 8. 📱 Responsive Design
- Mobile-friendly layouts.
- Modern food-themed interface.
- Smooth hover animations.
- Interactive buttons and components.
- Consistent design system.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application functionality |
| LocalStorage | Browser-side data persistence |
| Font Awesome | Icons |
| Google Fonts | Typography |

## 🎨 Design System

CuisineCanvas uses a warm, food-inspired design system.

| Element | Value | Purpose |
|---|---|---|
| Primary | `#e8602c` | Orange buttons and accents |
| Accent | `#3a9b5c` | Green secondary actions |
| Warning | `#f0b429` | Ratings and warnings |
| Background | `#faf8f4` | Warm white background |
| Heading Font | Playfair Display | Titles and headings |
| Body Font | DM Sans | General text |

## 📂 Project Structure

```text
cuisine-canvas-html/
│
├── assets/
│
├── css/
│   └── style.css
│
├── js/
│   └── utils.js
│
├── pages/
│   ├── about.html
│   ├── signup.html
│   ├── login.html
│   ├── home.html
│   ├── create-recipe.html
│   ├── recipe-detail.html
│   ├── favorites.html
│   ├── profile.html
│   ├── settings.html
│   └── not-found.html
│
├── index.html
└── README.md
```

### File Descriptions

- `index.html`: Main landing page.
- `css/style.css`: Shared styling and design system.
- `js/utils.js`: Shared JavaScript utilities, recipe data, toast notifications, and helper functions.
- `pages/home.html`: Main recipe feed.
- `pages/create-recipe.html`: Create new recipes.
- `pages/recipe-detail.html`: View individual recipes.
- `pages/favorites.html`: Manage saved recipes.
- `pages/profile.html`: Edit user information.
- `pages/settings.html`: Manage dietary preferences.
- `pages/login.html`: Login interface.
- `pages/signup.html`: Registration interface.
- `pages/about.html`: Application information.
- `pages/not-found.html`: Custom 404 page.

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Git
- Visual Studio Code (recommended)
- Google Chrome or another modern browser
- Python (optional, for local development server)

No backend, database, Node.js, or npm installation is required.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Durva9/cuisine-canvas-html.git
```

### Step 2: Navigate to the Project Directory

```bash
cd cuisine-canvas-html
```

### Step 3: Open in Visual Studio Code

```bash
code .
```

### Step 4: Run the Application

There are three ways to launch CuisineCanvas.

**Option 1: Open Directly in Browser**

1. Locate `index.html`.
2. Double-click the file.
3. The application opens in your default browser.

**Option 2: Using Python HTTP Server**

Run the following command from the project root:

```bash
python -m http.server 3000
```

Open your browser and visit:

```text
http://localhost:3000
```

**Option 3: Using VS Code Live Server**

1. Install the Live Server extension.
2. Open `index.html`.
3. Right-click inside the editor.
4. Select Open with Live Server.

The application will automatically open in your browser.

## 🚀 How to Use

1. Open CuisineCanvas in your browser.
2. Explore the landing page.
3. Navigate to the recipe feed.
4. Search for your favorite dishes.
5. Apply dietary filters.
6. Open individual recipes to view ingredients and instructions.
7. Mark ingredients as completed.
8. Save recipes to your favorites.
9. Create and publish your own recipes.
10. Update your profile.
11. Customize dietary preferences and food avoidances.

## 💾 Data Storage

CuisineCanvas uses browser LocalStorage to maintain selected application data.

The following information is stored:

| Data | LocalStorage Key | Purpose |
|---|---|---|
| Favorites | `favorites` | Stores favorite recipe IDs |
| Preferences | `prefs` | Stores dietary and food preferences |

Data is stored locally in the browser and remains available across visits to the same browser origin unless browser storage is cleared.

## 🔄 Application Workflow

1. The user opens the landing page.
2. The user navigates to the recipe feed.
3. JavaScript loads the available recipe data.
4. The user searches or filters recipes.
5. The user selects a recipe to view its details.
6. The user saves favorite recipes.
7. Favorite selections are stored in LocalStorage.
8. The user can create recipes and update personal preferences.

## ⚠️ Limitations

- This is a frontend-only web application.
- No separate backend server is implemented.
- No remote database is connected.
- Login and signup interfaces do not provide production-grade server authentication.
- Recipe and review data are managed on the client side.
- Favorites and preferences are stored in browser LocalStorage.
- LocalStorage data is browser-specific.
- The application does not provide cloud synchronization between devices.
- Some external fonts and resources may require an internet connection.

## 🔐 Security Considerations

For a production-ready recipe platform, consider:

- Adding server-side authentication.
- Implementing secure password hashing.
- Integrating a backend API.
- Using a persistent database.
- Validating and sanitizing user inputs.
- Implementing proper authorization.
- Adding secure cloud storage for recipe images.

## 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Frontend web development.
- HTML5 and CSS3.
- JavaScript DOM manipulation.
- Responsive web design.
- Browser LocalStorage.
- Dynamic form creation.
- Client-side form validation.
- Search and filtering functionality.
- Recipe management interfaces.
- UI/UX design principles.

## 🔮 Future Enhancements

Potential improvements include:

- Integrating a backend using Python FastAPI or Node.js.
- Adding a PostgreSQL or MongoDB database.
- Implementing real user authentication.
- Adding user-to-user recipe sharing.
- Integrating AI-powered recipe recommendations.
- Adding nutritional information and calorie tracking.
- Implementing meal planning.
- Adding shopping lists based on missing ingredients.
- Supporting cloud-based recipe storage.
- Deploying the application online.

## 📜 License

Please refer to the repository for licensing information.

---

**Project Name:** CuisineCanvas

**Project Type:** Frontend Web Application

**Frontend:** HTML, CSS, JavaScript

**Data Storage:** Browser LocalStorage

**Domain:** Food, Cooking and Recipe Management

**Purpose:** Recipe Discovery and Food Preference Management
