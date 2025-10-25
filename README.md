# Mini Project Manager

Full-stack project management system with JWT authentication built with .NET 9.0 and React TypeScript.

## Features

### Authentication
- User registration with validation
- Login with JWT tokens
- Protected routes
- Persistent sessions via LocalStorage

### Projects
- Create projects with title and description
- View all user projects
- Delete projects (with cascading task deletion)
- Each user can only see their own projects

### Tasks
- Add tasks to projects with titles
- Set optional due dates
- Toggle task completion status
- Delete tasks
- View all tasks within a project

## Technology Stack

**Backend:**
- .NET 9.0 Web API
- JWT Authentication with Bearer tokens
- In-memory data storage
- CORS enabled
- Password hashing (SHA256)

**Frontend:**
- React 18 with TypeScript
- React Router v6
- Axios for API calls
- LocalStorage for JWT persistence
- CSS3 for styling
- Protected routes with authentication checks

## Prerequisites

- .NET 9.0 SDK
- Node.js (v16+) and npm
- Git

## Setup Instructions

### Backend Setup

1. Navigate to backend directory:
   ```bash
   cd ProjectManagerAPI
   ```

2. Restore dependencies:
   ```bash
   dotnet restore
   ```

3. Build the project:
   ```bash
   dotnet build
   ```

4. Run the API:
   ```bash
   dotnet run
   ```

   API will be available at: http://localhost:5124

### Frontend Setup

1. Navigate to frontend directory:
   ```bash
   cd project-manager-ui
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

   Application will open at: http://localhost:3000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
  - Body: `{ username: string, password: string }`
  - Returns: `{ token: string, username: string }`

- `POST /api/auth/login` - Login user
  - Body: `{ username: string, password: string }`
  - Returns: `{ token: string, username: string }`

### Projects (Authentication Required)
- `GET /api/projects` - Get all user projects
- `POST /api/projects` - Create a new project
  - Body: `{ title: string, description?: string }`
- `GET /api/projects/{id}` - Get single project
- `DELETE /api/projects/{id}` - Delete project and all its tasks

### Tasks (Authentication Required)
- `GET /api/projects/{projectId}/tasks` - Get all tasks for a project
- `POST /api/projects/{projectId}/tasks` - Create a new task
  - Body: `{ title: string, dueDate?: string }`
- `PUT /api/tasks/{id}` - Update task
  - Body: `{ title?: string, dueDate?: string, isCompleted?: boolean }`
- `DELETE /api/tasks/{id}` - Delete task

## Usage Guide

1. **Register a New Account**
   - Navigate to http://localhost:3000
   - Click "Register" link
   - Enter username and password (min 6 characters)
   - Confirm password
   - Auto-login after successful registration

2. **Login**
   - Enter your credentials
   - Click "Login"
   - Redirected to dashboard

3. **Create Projects**
   - Click "+ New Project" button
   - Enter project title (required, 3-100 chars)
   - Optionally add description (max 500 chars)
   - Click "Create"

4. **View Project Details**
   - Click on any project card
   - View project description
   - See all tasks within the project

5. **Manage Tasks**
   - Click "+ Add Task" in project details
   - Enter task title (required)
   - Optionally set due date
   - Click checkbox to mark as complete
   - Click "Delete" to remove task

6. **Delete Projects**
   - Click "Delete" button on project card
   - Confirm deletion
   - All tasks within project are also deleted

7. **Logout**
   - Click "Logout" button in navigation bar
   - Redirected to login page
   - JWT token removed from storage

## Security Features

- **Password Security**: SHA256 hashing for all passwords
- **JWT Tokens**: 7-day expiration, Bearer token authentication
- **Protected Endpoints**: All project/task endpoints require authentication
- **User Isolation**: Users can only access their own data
- **Authorization Checks**: User ID verified on every protected request
- **CORS Configuration**: Restricted to frontend origin

## Validation Rules

### Registration
- Username: Required
- Password: Minimum 6 characters, required
- Password Confirmation: Must match password

### Projects
- Title: Required, 3-100 characters
- Description: Optional, max 500 characters

### Tasks
- Title: Required
- Due Date: Optional, date format
- Completion Status: Boolean

## Project Structure

```
assn2/
├── ProjectManagerAPI/              # .NET Backend
│   ├── Models/
│   │   ├── User.cs                # User entity
│   │   ├── Project.cs             # Project entity
│   │   └── TaskItem.cs            # Task entity
│   ├── DTOs/
│   │   ├── AuthDtos.cs            # Auth request/response DTOs
│   │   ├── ProjectDtos.cs         # Project DTOs
│   │   └── TaskDtos.cs            # Task DTOs
│   ├── Services/
│   │   └── AuthService.cs         # Authentication logic
│   ├── Properties/
│   │   └── launchSettings.json    # Port configuration
│   ├── Program.cs                 # API endpoints & configuration
│   ├── appsettings.json          # JWT secret
│   └── ProjectManagerAPI.csproj   # Package references
│
└── project-manager-ui/             # React Frontend
    ├── public/
    │   ├── index.html             # Entry HTML
    │   └── manifest.json          # PWA manifest
    ├── src/
    │   ├── components/
    │   │   ├── Login.tsx          # Login page
    │   │   ├── Register.tsx       # Registration page
    │   │   ├── Dashboard.tsx      # Projects list
    │   │   ├── ProjectDetails.tsx # Project + tasks view
    │   │   ├── PrivateRoute.tsx   # Route protection
    │   │   ├── Auth.css           # Auth pages styling
    │   │   ├── Dashboard.css      # Dashboard styling
    │   │   └── ProjectDetails.css # Project details styling
    │   ├── services/
    │   │   ├── api.ts             # Axios instance
    │   │   ├── authService.ts     # Auth API calls
    │   │   └── projectService.ts  # Project/Task API calls
    │   ├── types.ts               # TypeScript interfaces
    │   ├── App.tsx                # Routing configuration
    │   ├── App.css                # Global styles
    │   ├── index.tsx              # React entry point
    │   └── index.css              # Base styles
    ├── package.json               # Dependencies
    └── tsconfig.json              # TypeScript config
```

## Development Notes

- **Data Persistence**: In-memory storage - data lost on API restart
- **Concurrent Users**: Multiple users can register and maintain separate data
- **Session Management**: Tokens stored in LocalStorage, persist across page refreshes
- **Error Handling**: User-friendly error messages for all operations
- **Responsive Design**: CSS Grid and Flexbox for responsive layouts
- **Type Safety**: Full TypeScript implementation with strict mode

## Troubleshooting

### Backend Issues

**Port Already in Use:**
- Change port in `launchSettings.json`
- Kill process: `lsof -ti:5124 | xargs kill -9` (Linux/Mac)

**Build Errors:**
```bash
dotnet clean
dotnet restore
dotnet build
```

### Frontend Issues

**Port 3000 in Use:**
```bash
PORT=3001 npm start
```

**npm Install Fails:**
```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

**CORS Errors:**
- Verify backend is running on port 5124
- Check CORS policy in Program.cs includes http://localhost:3000

**Authentication Issues:**
- Clear LocalStorage in browser DevTools
- Check Network tab for 401 responses
- Verify JWT secret matches in appsettings.json

### TypeScript Compilation

**Type Errors:**
```bash
npm run build
```

**Missing Dependencies:**
```bash
npm install --save-dev @types/react-router-dom
```

## Testing Checklist

- [ ] Register new user with valid credentials
- [ ] Register fails with short password (< 6 chars)
- [ ] Register fails with mismatched passwords
- [ ] Login with correct credentials
- [ ] Login fails with incorrect credentials
- [ ] Dashboard shows empty state initially
- [ ] Create project with title only
- [ ] Create project with title and description
- [ ] Project appears in dashboard immediately
- [ ] Click project navigates to details page
- [ ] Project description displays correctly
- [ ] Tasks section shows empty state initially
- [ ] Create task with title only
- [ ] Create task with title and due date
- [ ] Toggle task completion status
- [ ] Task strikethrough appears when completed
- [ ] Due date displays correctly
- [ ] Delete task with confirmation
- [ ] Delete project with confirmation
- [ ] All project tasks deleted with project
- [ ] Logout clears authentication
- [ ] Protected routes redirect to login
- [ ] Login redirects to dashboard
- [ ] Multiple users maintain separate data
- [ ] Page refresh maintains session
- [ ] Token expiration after 7 days

## License

This project is for educational purposes (Assignment 2 - 20 Credits).

## Credits

- Mini Project Manager
- Full-stack Development Assignment
- .NET 9.0 + React TypeScript Implementation

---

Last updated: 2025
