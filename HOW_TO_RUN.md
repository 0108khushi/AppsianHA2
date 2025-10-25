# How to Launch the Mini Project Manager Application

## Quick Start Guide

### Step 1: Launch the Backend (C# API)

Open a terminal and navigate to the backend directory:

```bash
cd /home/alpha/Desktop/assn/assn2/ProjectManagerAPI
```

Run the .NET API:

```bash
dotnet run
```

**Expected Output:**
```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5124
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

✅ **Backend is now running at http://localhost:5124**

Leave this terminal window open!

---

### Step 2: Launch the Frontend (React TypeScript)

Open a **NEW** terminal window (keep the backend running) and navigate to the frontend directory:

```bash
cd /home/alpha/Desktop/assn/assn2/project-manager-ui
```

**First time only** - Install dependencies:

```bash
npm install
```

This will install:
- React and React DOM
- TypeScript
- React Router
- Axios
- All other dependencies

Start the React development server:

```bash
npm start
```

**Expected Output:**
```
Compiled successfully!

You can now view project-manager-ui in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.x.x:3000

Note that the development build is not optimized.
To create a production build, use npm run build.

webpack compiled successfully
```

✅ **Frontend is now running at http://localhost:3000**

Your browser should automatically open to http://localhost:3000

---

## What Happens Behind the Scenes

### Backend (.NET)
1. `dotnet run` compiles the C# code
2. Starts Kestrel web server on port 5124
3. Loads JWT configuration from appsettings.json
4. Initializes in-memory storage for users, projects, and tasks
5. Configures CORS to allow requests from http://localhost:3000
6. API endpoints are ready to accept requests

### Frontend (React)
1. `npm start` runs the React development server
2. TypeScript files are compiled to JavaScript
3. Webpack bundles all files
4. Hot Module Replacement (HMR) is enabled for live reloading
5. Browser opens automatically to http://localhost:3000
6. React Router handles navigation
7. Axios is configured to make API calls to http://localhost:5124

---

## First Time Setup (Assignment 1)

If you need to run Assignment 1 as well:

### Backend (Assignment 1)
```bash
cd /home/alpha/Desktop/assn/assn1/BasicTaskManager
dotnet run --launch-profile http
```
✅ Running at http://localhost:5123

### Frontend (Assignment 1)
```bash
cd /home/alpha/Desktop/assn/assn1/task-manager-ui
npm install  # First time only
npm start
```
✅ Running at http://localhost:3000

---

## Common Commands

### Backend Commands

```bash
# Clean build artifacts
dotnet clean

# Restore NuGet packages
dotnet restore

# Build without running
dotnet build

# Run the application
dotnet run

# Run with specific profile
dotnet run --launch-profile http

# Watch for changes and auto-restart
dotnet watch run
```

### Frontend Commands

```bash
# Install dependencies (first time or after package.json changes)
npm install

# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Check for TypeScript errors
npm run build

# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

---

## How TypeScript Files Are Processed

### 1. **Development Mode** (`npm start`)

```
TypeScript Files (.tsx, .ts)
    ↓
TypeScript Compiler (tsc)
    ↓
JavaScript (ES5/ES6)
    ↓
Webpack Bundler
    ↓
Browser (with source maps for debugging)
```

**Features in development:**
- Hot Module Replacement (HMR) - changes reflect instantly
- Source maps - debug TypeScript in browser
- Detailed error messages
- Not optimized for performance

### 2. **Production Build** (`npm run build`)

```
TypeScript Files (.tsx, .ts)
    ↓
TypeScript Compiler (strict mode)
    ↓
Babel Transpiler
    ↓
Webpack Bundler
    ↓
Minified & Optimized JavaScript
    ↓
/build folder (ready to deploy)
```

**Features in production:**
- Minified code
- Tree shaking (removes unused code)
- Optimized bundle size
- No source maps
- Ready for deployment

---

## TypeScript Compilation Process

The `tsconfig.json` controls how TypeScript is compiled:

```json
{
  "compilerOptions": {
    "target": "es5",              // Output JavaScript version
    "module": "esnext",           // Module system
    "jsx": "react-jsx",           // JSX support for React
    "strict": true,               // Enable all strict type checking
    "moduleResolution": "node",   // How to resolve imports
    "isolatedModules": true,      // Each file as separate module
    "noEmit": true               // Don't output files (Babel does)
  }
}
```

**What happens:**
1. TypeScript checks types at compile time
2. Catches errors before runtime
3. Provides IntelliSense in VS Code
4. Compiles to JavaScript for browser

---

## Debugging TypeScript in Browser

### Using Chrome DevTools:

1. Open browser at http://localhost:3000
2. Press `F12` to open DevTools
3. Go to **Sources** tab
4. Look for `webpack://` → `src/` folder
5. You'll see your original TypeScript files!
6. Set breakpoints directly in TypeScript code

**How it works:**
- Source maps link JavaScript to TypeScript
- Browser shows original TypeScript
- You debug TypeScript, not compiled JavaScript

---

## Project Structure Explained

```
project-manager-ui/
├── node_modules/           # Dependencies (auto-generated)
├── public/                 # Static files
│   ├── index.html         # Entry HTML (loads React)
│   └── manifest.json      # PWA config
├── src/                   # Source code
│   ├── components/        # React components (.tsx)
│   ├── services/          # API services (.ts)
│   ├── types.ts          # TypeScript interfaces
│   ├── App.tsx           # Main app component
│   ├── App.css           # App styles
│   ├── index.tsx         # Entry point (ReactDOM.render)
│   └── index.css         # Global styles
├── package.json          # Dependencies & scripts
├── tsconfig.json         # TypeScript configuration
└── .gitignore           # Files to ignore in git
```

---

## Verifying Everything Works

### Check Backend is Running:

```bash
curl http://localhost:5124/api/projects
```

Expected: `401 Unauthorized` (because no JWT token)

### Check Frontend is Running:

Open browser to http://localhost:3000

You should see the Login page.

---

## Stopping the Applications

### Stop Backend:
- Press `Ctrl + C` in the backend terminal

### Stop Frontend:
- Press `Ctrl + C` in the frontend terminal

---

## Restarting After Stopping

You can restart anytime:

```bash
# Terminal 1 - Backend
cd /home/alpha/Desktop/assn/assn2/ProjectManagerAPI
dotnet run

# Terminal 2 - Frontend
cd /home/alpha/Desktop/assn/assn2/project-manager-ui
npm start
```

No need to run `npm install` again unless dependencies change.

---

## Troubleshooting

### Backend Won't Start

**Problem:** Port 5124 already in use

**Solution:**
```bash
# Find process using port
lsof -ti:5124

# Kill process
lsof -ti:5124 | xargs kill -9

# Or change port in launchSettings.json
```

### Frontend Won't Start

**Problem:** Port 3000 already in use

**Solution:**
```bash
# Use different port
PORT=3001 npm start

# Or kill process on port 3000
lsof -ti:3000 | xargs kill -9
```

**Problem:** `node_modules` corrupted

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### TypeScript Errors

**Problem:** Type errors in terminal

**Solution:**
```bash
# Check specific errors
npm run build

# Fix errors in code, save files
# React will auto-reload
```

### CORS Errors

**Problem:** `Access-Control-Allow-Origin` error

**Solution:**
1. Verify backend is running
2. Check backend CORS policy includes `http://localhost:3000`
3. Restart backend

---

## IDE Setup (VS Code Recommended)

### Install Extensions:

1. **C# Dev Kit** - For C# backend
2. **ESLint** - JavaScript/TypeScript linting
3. **Prettier** - Code formatting
4. **TypeScript Vue Plugin** - Better TypeScript support

### Open Project:

```bash
code /home/alpha/Desktop/assn/assn2
```

### Split Terminal in VS Code:

1. `Ctrl + `` ` (backtick) to open terminal
2. Click split terminal icon
3. Run backend in one terminal
4. Run frontend in other terminal

---

## Performance Tips

### Speed Up Frontend Builds:

```bash
# Use React Fast Refresh
# (Already enabled in Create React App)

# Clear cache if slow
rm -rf node_modules/.cache
```

### Speed Up Backend:

```bash
# Use watch mode (auto-restart on changes)
dotnet watch run
```

---

## Next Steps

1. ✅ Start backend: `dotnet run`
2. ✅ Start frontend: `npm start`
3. 🌐 Open http://localhost:3000
4. 📝 Register a new account
5. ✨ Start using the app!

---

**Need Help?**
- Check browser console for errors (F12)
- Check terminal output for error messages
- Verify both servers are running
- Check ports 5124 and 3000 are available
