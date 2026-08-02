# CuisineCanvas — HTML/CSS/JS Version

## 📁 Project Structure

```
cuisinecanvas/
│
├── index.html                  ← Landing page (root)
│
├── css/
│   └── style.css               ← All shared styles & design system
│
├── js/
│   └── utils.js                ← Shared JS: toast, icons, recipe data, helpers
│
└── pages/
    ├── about.html              ← About Us page
    ├── signup.html             ← Sign Up page
    ├── login.html              ← Login page
    ├── home.html               ← Recipe feed (main app)
    ├── create-recipe.html      ← Create a new recipe
    ├── recipe-detail.html      ← View single recipe (uses ?id=1 query param)
    ├── favorites.html          ← Saved favorites
    ├── profile.html            ← User profile editor
    ├── settings.html           ← Diet preferences & settings
    └── not-found.html          ← 404 page
```

## 🚀 How to Run

**Option 1 — Just open in browser:**
Double-click `index.html` to open it. Navigate between pages using the links.

**Option 2 — Local dev server (recommended):**
```bash
# Using Python
python -m http.server 3000

# Using Node.js (npx)
npx serve .

# Using VS Code
Install "Live Server" extension → Right-click index.html → Open with Live Server
```
Then visit: `http://localhost:3000`

## 📄 Pages & Routes

| File | Description |
|------|-------------|
| `index.html` | Landing page with hero, features, showcase |
| `pages/about.html` | About Us — mission, story, CTA |
| `pages/signup.html` | Sign Up form |
| `pages/login.html` | Login form |
| `pages/home.html` | Recipe feed with search & diet filters |
| `pages/create-recipe.html` | Dynamic recipe creation form |
| `pages/recipe-detail.html?id=1` | Full recipe with ingredients checklist & reviews |
| `pages/favorites.html` | Saved recipes (persisted in localStorage) |
| `pages/profile.html` | Edit name, email, sex, birth year |
| `pages/settings.html` | Diet preferences, avoidances, cuisines |
| `pages/not-found.html` | 404 error page |

## 🎨 Design System

All CSS variables are in `css/style.css` under `:root {}`:

| Variable | Value | Use |
|----------|-------|-----|
| `--primary` | `#e8602c` | Orange — buttons, accents |
| `--accent` | `#3a9b5c` | Green — secondary actions |
| `--warning` | `#f0b429` | Gold — ratings, warnings |
| `--bg` | `#faf8f4` | Warm white background |
| `--font-display` | Playfair Display | Headings, titles |
| `--font-body` | DM Sans | All body text |

## 💾 Data Persistence

Uses `localStorage` for:
- **Favorites** — stored as array of recipe IDs under key `favorites`
- **Preferences** — stored as object under key `prefs`

## ✅ Features Implemented

- ✅ All 10 pages converted
- ✅ Search & filter recipes by diet tags
- ✅ Add/remove favorites (persisted)
- ✅ Ingredient checklist with "Order Missing" toast
- ✅ Star rating for reviews
- ✅ Dynamic ingredient & step addition in Create Recipe
- ✅ Form validation with toast notifications
- ✅ Settings preferences with color-coded tags
- ✅ Responsive design (mobile-friendly)
- ✅ Smooth hover animations & transitions
- ✅ Warm food-themed design system
