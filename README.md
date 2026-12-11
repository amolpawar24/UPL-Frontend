# 🏏 UPL – Official

**Bhalwani Cricket Tournament League**

A modern, responsive, and scalable cricket tournament platform designed to bring teams, players, matches, and cricket enthusiasts together through a centralized digital experience.

UPL (Bhalwani Cricket League) aims to provide a comprehensive platform for tournament information, team management, player profiles, match schedules, live scores, auction management, points tables, and tournament administration.

Built using **React, TypeScript, Vite, SCSS, and modern frontend technologies**, the application follows a modular, feature-based architecture with reusable components, centralized state management, structured styling, and maintainable code organization.

---

## 🌐 Project Overview

UPL Official is a cricket tournament web application designed to digitize and simplify the management and presentation of cricket tournaments organized in Bhalwani.

The platform is intended to serve two primary purposes:

- **For Cricket Enthusiasts:** Access tournament information, teams, players, match schedules, scores, standings, and tournament highlights.
- **For Tournament Administrators:** Manage teams, players, matches, auctions, scores, and other tournament-related information through an administrative interface.

The application is designed with scalability, responsiveness, performance, and maintainability in mind.

---

## ✨ Key Features

The following features define the planned application scope. Their implementation status will evolve during development.

### 🏏 Tournament Management
- Tournament information and overview.
- Tournament announcements.
- Tournament schedule.
- Tournament rules and regulations.
- Tournament highlights.
- Participating team information.

### 👥 Team Management
- Team listing and details.
- Team logos and profiles.
- Team owners and captains.
- Team player rosters.
- Team statistics.
- Team-wise information.

### 🧑‍💼 Player Management
- Player profiles.
- Player information and photographs.
- Player categories and roles.
- Player statistics.
- Team assignments.
- Performance information.

### 🏟️ Match Management
- Match schedules.
- Upcoming matches.
- Completed matches.
- Match results.
- Match details.
- Venue information.
- Match status.

### 🔴 Live Scores
- Live match score display.
- Current innings information.
- Batting and bowling statistics.
- Over-by-over score updates.
- Match status updates.
- Real-time communication using Socket.IO.

### 🔨 Auction Management
- Player auction information.
- Auction player listings.
- Player bidding interface.
- Team-wise player purchases.
- Team purse tracking.
- Auction history.
- Sold and unsold player status.

### 📊 Points Table
- Team standings.
- Matches played.
- Matches won.
- Matches lost.
- Points.
- Net Run Rate (NRR).
- Qualification status.

### 🖼️ Tournament Gallery
- Tournament photographs.
- Match highlights.
- Team photographs.
- Player photographs.
- Event memories.
- Responsive image gallery.

### 🛠️ Administration
- Admin dashboard.
- Team management.
- Player management.
- Match management.
- Tournament management.
- Auction management.
- Score management.
- Content management.

### 🎨 User Interface
- Modern and intuitive design.
- Responsive layouts.
- Reusable UI components.
- Mobile-friendly navigation.
- Interactive components.
- Consistent design system.
- Smooth animations and transitions.

---

## 🛠️ Technology Stack

### Frontend Technologies

| Technology | Purpose |
|---|---|
| React | Component-based UI development |
| TypeScript | Static typing and type safety |
| Vite | Development server and build tooling |
| SCSS / Sass | Structured and maintainable styling |
| React Router DOM | Client-side routing |
| React Icons | Icon library |
| Framer Motion | UI animations and transitions |

### State Management

| Technology | Purpose |
|---|---|
| Redux Toolkit | Centralized application state |
| React Redux | React and Redux integration |

### API & Communication

| Technology | Purpose |
|---|---|
| Axios | HTTP requests and API integration |
| Socket.IO Client | Real-time communication |

### Development & Code Quality

| Technology | Purpose |
|---|---|
| ESLint | Code quality and linting |
| TypeScript | Type checking |
| npm | Package management |
| Git | Version control |
| GitHub | Source code management |

---

## 🏗️ Application Architecture

UPL follows a **modular, feature-based frontend architecture**.

The application separates routing, business features, reusable components, state management, API services, hooks, utilities, and styling.

### Architecture Flow

```text
             Application
                  |
                  v
             React Router
                  |
                  v
             Page Routes
                  |
                  v
               Features
                  |
                  v
              Components
                  |
                  v
              Custom Hooks
                  |
          +-------+-------+
          |               |
          v               v
       Redux           Services
       Store           / API
          |               |
          +-------+-------+
                  |
                  v
          External Services
```

### Architecture Principles

- **Modularity:** Organize code into independent feature modules.
- **Reusability:** Build reusable components and custom hooks.
- **Maintainability:** Keep related functionality organized.
- **Scalability:** Support additional modules without restructuring the entire application.
- **Type Safety:** Use TypeScript interfaces and types.
- **Separation of Concerns:** Keep UI, business logic, services, and state management separate.

---

## 📁 Project Structure

The proposed project structure follows a feature-based architecture.

```text
upl-frontend/
│
├── public/
│   └── assets/
│       ├── images/
│       ├── logos/
│       └── icons/
│
├── src/
│   │
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   └── providers.tsx
│   │
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   └── ui/
│   │
│   ├── features/
│   │   ├── home/
│   │   ├── tournament/
│   │   ├── teams/
│   │   ├── players/
│   │   ├── matches/
│   │   ├── live-score/
│   │   ├── auction/
│   │   ├── points-table/
│   │   ├── gallery/
│   │   └── admin/
│   │
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   ├── useLocalStorage.ts
│   │   └── useSocket.ts
│   │
│   ├── services/
│   │   ├── api.ts
│   │   ├── team.service.ts
│   │   ├── player.service.ts
│   │   ├── match.service.ts
│   │   ├── score.service.ts
│   │   ├── auction.service.ts
│   │   └── auth.service.ts
│   │
│   ├── store/
│   │   ├── index.ts
│   │   └── slices/
│   │
│   ├── types/
│   │   ├── team.types.ts
│   │   ├── player.types.ts
│   │   ├── match.types.ts
│   │   ├── auction.types.ts
│   │   └── api.types.ts
│   │
│   ├── constants/
│   │   ├── routes.constants.ts
│   │   ├── api.constants.ts
│   │   └── app.constants.ts
│   │
│   ├── utils/
│   │   ├── formatDate.ts
│   │   ├── formatScore.ts
│   │   ├── calculateNRR.ts
│   │   └── helpers.ts
│   │
│   ├── styles/
│   │   ├── abstracts/
│   │   │   ├── _variables.scss
│   │   │   ├── _mixins.scss
│   │   │   └── _breakpoints.scss
│   │   │
│   │   ├── base/
│   │   │   ├── _reset.scss
│   │   │   ├── _typography.scss
│   │   │   └── _global.scss
│   │   │
│   │   ├── components/
│   │   ├── layouts/
│   │   └── main.scss
│   │
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env.example
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

> The structure is an architectural reference. Directories and files can be introduced as the corresponding features are developed.

---

## 📂 Architecture Breakdown

### 1. `app/`

Responsible for application initialization and configuration.

Responsibilities:

- Application routing.
- Global providers.
- Redux provider integration.
- Application configuration.
- Route protection where required.

### 2. `components/`

Contains reusable application-wide components.

```text
components/
├── common/
├── layout/
└── ui/
```

**Layout Components**
- Navbar
- Footer
- Sidebar
- PageLayout

**Common Components**
- Loader
- EmptyState
- ErrorMessage
- SearchBar

**UI Components**
- Button
- Input
- Card
- Modal
- Table
- Badge
- Dropdown

### 3. `features/`

Contains independent business modules.

Each feature can maintain its own components, styles, types, and hooks.

```text
features/
├── home/
├── tournament/
├── teams/
├── players/
├── matches/
├── live-score/
├── auction/
├── points-table/
├── gallery/
└── admin/
```

### 4. `hooks/`

Contains reusable custom React hooks.

Examples:

- `useDebounce.ts` – Handles debounced operations.
- `useLocalStorage.ts` – Provides local storage functionality.
- `useSocket.ts` – Handles Socket.IO client interactions.

### 5. `services/`

Responsible for API communication and external integrations.

Responsibilities:

- HTTP requests.
- API configuration.
- Request and response handling.
- Authentication requests.
- Team and player operations.
- Match and score operations.
- Auction operations.

### 6. `store/`

Contains centralized Redux Toolkit state management.

Responsibilities:

- Application-wide state.
- Authentication state.
- UI state.
- Feature-specific client state.
- Shared state between components.

### 7. `types/`

Contains reusable TypeScript interfaces and type definitions.

Examples:

- Team types.
- Player types.
- Match types.
- Auction types.
- API response types.

### 8. `constants/`

Contains application-wide constant values.

Examples:

- Route paths.
- API endpoints.
- Application configuration.
- Status values.

### 9. `utils/`

Contains reusable helper functions.

Examples:

- Date formatting.
- Score formatting.
- Net Run Rate calculations.
- Data transformation.
- General utility functions.

### 10. `styles/`

Contains the centralized SCSS architecture.

Responsibilities:

- Global styling.
- Variables and mixins.
- Responsive breakpoints.
- Typography.
- Component styling.
- Layout styling.

---

## 🎨 SCSS Architecture

The application uses SCSS to maintain a structured and reusable styling system.

```text
styles/
│
├── abstracts/
│   ├── _variables.scss
│   ├── _mixins.scss
│   └── _breakpoints.scss
│
├── base/
│   ├── _reset.scss
│   ├── _typography.scss
│   └── _global.scss
│
├── components/
│
├── layouts/
│
└── main.scss
```

### Abstracts

Contains reusable styling resources:

- Variables.
- Mixins.
- Breakpoints.
- Design tokens.

### Base

Contains foundational styles:

- CSS reset.
- Typography.
- Global styles.

### Components

Contains styles for reusable UI components.

### Layouts

Contains styles for application-wide layouts and page structures.

### Responsive Design

The application should support:

- Mobile devices.
- Tablets.
- Laptops.
- Desktop screens.

Responsive layouts should be implemented using reusable SCSS mixins and consistent breakpoints.

---

## 🔄 Application Data Flow

The frontend follows a structured data flow.

```text
          User Interaction
                 |
                 v
          React Components
                 |
                 v
           Custom Hooks
                 |
          +------+------+
          |             |
          v             v
       Redux          Services
       Store          / Axios
          |             |
          |             v
          |          Backend API
          |             |
          |             v
          |         API Response
          |             |
          +------+------+
                 |
                 v
          Updated UI State
                 |
                 v
          React Re-render
```

For live score and auction updates, Socket.IO can provide real-time communication when the backend supports it.

---

## 📱 Responsive Design

UPL is designed to provide a consistent user experience across different screen sizes.

### Supported Devices

| Device | Layout |
|---|---|
| Mobile | Optimized mobile interface |
| Tablet | Adaptive tablet layout |
| Laptop | Standard desktop layout |
| Desktop | Expanded desktop interface |

### Responsive Considerations

- Navigation and menus.
- Match cards.
- Team and player cards.
- Points tables.
- Auction interfaces.
- Forms and dialogs.
- Tournament galleries.
- Typography and spacing.

---

## ⚙️ Installation & Setup

Follow these steps to set up the project locally.

### Prerequisites

Install the following tools:

- Node.js (LTS recommended).
- npm.
- Git.
- Visual Studio Code (recommended).

Verify installations:

```bash
node -v
npm -v
git --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/amolpawar24/upl-frontend.git
```

### 2. Navigate to the Project

```bash
cd upl-frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

---

## 📦 Dependencies

The following packages are intended for the frontend architecture.

### Core Dependencies

```bash
npm install react-router-dom sass
```

### State Management

```bash
npm install @reduxjs/toolkit react-redux
```

### API Integration

```bash
npm install axios
```

### Icons and Animations

```bash
npm install react-icons framer-motion
```

### Real-Time Communication

```bash
npm install socket.io-client
```

> Install only the packages required by the features being implemented. The commands above are not a replacement for the project's existing `package.json`.

---

## 🔐 Environment Configuration

Create a `.env` file in the project root.

Example configuration:

```env
VITE_API_BASE_URL=your_backend_api_url
VITE_SOCKET_URL=your_socket_server_url
```

For team development, maintain a `.env.example` file:

```env
VITE_API_BASE_URL=
VITE_SOCKET_URL=
```

### Important Security Practices

- Never commit private credentials.
- Never expose private API keys.
- Keep `.env` files out of Git.
- Only use `VITE_` variables for values safe to expose to the browser.
- Perform sensitive operations and authorization checks on the backend.

---

## ▶️ Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run preview` | Previews the production build |
| `npm run lint` | Runs ESLint |

---

## 🏗️ Production Build

Generate the optimized production build:

```bash
npm run build
```

The generated production files are stored in:

```text
dist/
```

Preview the production build locally:

```bash
npm run preview
```

---

## 🚀 Deployment

The application can be deployed using Vercel or another static hosting platform that supports Vite applications.

### Deployment Workflow

```text
Local Development
       |
       v
      Git
       |
       v
     GitHub
       |
       v
   Deployment
       |
       v
   Production
```

### Deployment Checklist

Before deployment:

```bash
npm run lint
npm run build
```

Ensure that:

- All required environment variables are configured.
- Production API URLs are correct.
- Application routes work after refreshing.
- Assets load correctly.
- Responsive layouts are tested.
- No sensitive information is included in the frontend bundle.

---

## 🔐 Security Considerations

The application should follow standard frontend security practices.

- Protect administrative routes.
- Implement proper authentication.
- Use role-based access control where required.
- Validate user inputs.
- Validate API responses.
- Avoid exposing sensitive information.
- Never trust client-side authorization.
- Handle authentication tokens securely.
- Sanitize user-generated content where necessary.

Backend authorization must remain the source of truth for protected operations.

---

## ⚡ Performance Optimization

The application should follow modern frontend performance practices.

- Reusable React components.
- Efficient state management.
- Lazy loading of feature routes.
- Optimized images.
- Code splitting.
- Minimized unnecessary re-renders.
- Efficient API requests.
- Debounced search operations.
- Optimized production builds.
- Responsive asset handling.

---

## 🧪 Testing Strategy

The application can introduce testing at different levels as development progresses.

```text
Unit Testing
     |
     v
Component Testing
     |
     v
Integration Testing
     |
     v
API Testing
     |
     v
End-to-End Testing
```

### Important Areas to Test

- Reusable components.
- Forms and validations.
- Team management.
- Player management.
- Match information.
- Score calculations.
- Points table calculations.
- Auction operations.
- Authentication.
- Responsive layouts.

---

## 🌿 Git Workflow

Follow a feature-based Git workflow to maintain clean version history.

### Create a Feature Branch

```bash
git checkout -b feature/team-module
```

### Check Working Changes

```bash
git status
```

### Stage Changes

```bash
git add .
```

### Commit Changes

```bash
git commit -m "Add team management module"
```

### Push Changes

```bash
git push -u origin feature/team-module
```

### Recommended Branch Naming

| Branch | Purpose |
|---|---|
| `main` | Stable production code |
| `develop` | Development integration |
| `feature/*` | New feature development |
| `fix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |

---

## 📋 Development Standards

### Code Organization

- Follow consistent folder naming.
- Keep components focused on specific responsibilities.
- Separate API logic from UI components.
- Maintain centralized TypeScript definitions.
- Avoid unnecessary code duplication.

### React Development

- Prefer functional components.
- Use React hooks appropriately.
- Keep components reusable.
- Use stable keys when rendering lists.
- Avoid unnecessary state.
- Use appropriate memoization when beneficial.

### TypeScript Development

- Define interfaces and types for application data.
- Avoid unnecessary use of `any`.
- Type component props.
- Type API responses.
- Maintain consistent naming conventions.

### Styling Standards

- Use SCSS modules or the established SCSS organization consistently.
- Avoid unnecessary global styles.
- Use shared variables and mixins.
- Maintain responsive layouts.
- Follow a consistent design system.

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Complete tournament administration.
- Advanced team and player management.
- Player registration.
- Match scheduling and management.
- Live score updates.
- Ball-by-ball commentary.
- Advanced auction functionality.
- Player statistics and rankings.
- Tournament analytics.
- Points table automation.
- Role-based admin dashboard.
- Real-time notifications.
- Match highlights and media gallery.
- Progressive Web App support.

---

## 📊 Project Information

| Category | Details |
|---|---|
| Project Name | UPL Official |
| Project Type | Cricket Tournament League |
| Location | Bhalwani |
| Repository | upl-frontend |
| Frontend Framework | React |
| Language | TypeScript |
| Build Tool | Vite |
| Styling | SCSS |
| Routing | React Router DOM |
| State Management | Redux Toolkit |
| API Integration | Axios |
| Real-Time Communication | Socket.IO Client |
| Version Control | Git |
| Code Hosting | GitHub |

---

## 🤝 Contributing

Contributions and improvements should follow the project's development standards.

### Development Process

1. Create or select a feature branch.
2. Understand the feature requirements.
3. Implement the functionality.
4. Follow the existing architecture.
5. Test the implementation.
6. Run ESLint.
7. Verify the production build.
8. Commit the changes.
9. Push the branch.
10. Create a pull request when required.

---

## 📄 License

This project is maintained as a dedicated cricket tournament application.

No open-source license has been assigned. All rights and usage permissions remain with the respective project owner unless otherwise specified.

---

## 🏏 UPL Official

**Bhalwani Cricket Tournament League**

Bringing cricket teams, players, and enthusiasts together through a modern digital tournament platform.

**Built with React, TypeScript, Vite, SCSS, and modern frontend technologies.**