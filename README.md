# React Studio App

A React application with routing (React Router v6), including Home, Studio, About, and Contact pages.

## Project Structure

```
react-studio-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   └── Navbar.css
│   ├── pages/
│   │   ├── Home.js
│   │   ├── Studio.js
│   │   ├── Studio.css
│   │   ├── About.js
│   │   ├── Contact.js
│   │   └── NotFound.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Setup

1. Extract the zip file.
2. Install dependencies:
   ```
   npm install
   ```
3. Start the development server:
   ```
   npm start
   ```
4. Open http://localhost:3000 in your browser.

## Routes

| Path       | Page    |
|------------|---------|
| `/`        | Home    |
| `/studio`  | Studio  |
| `/about`   | About   |
| `/contact` | Contact |
| `*`        | 404 Not Found |

The **Studio** page (`src/pages/Studio.js`) displays a grid of sample projects and can be customized with your own content, images, or data fetched from an API.
