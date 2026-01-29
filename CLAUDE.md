# CLAUDE.md - AI Assistant Guide for crwn-clothing

## Project Overview

**crwn-clothing** is a React e-commerce frontend application for a clothing store. The project is in its early development stage, built with Create React App (CRA), and serves as a teaching/learning codebase with lesson-based branching.

**Current State**: Initial category structure with placeholder components. No routing, state management, or backend integration yet.

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 17.0.2 | UI library |
| React DOM | 17.0.2 | DOM rendering |
| React Scripts | 5.0.0 | Build tooling (CRA) |
| Jest | (via CRA) | Test runner |
| React Testing Library | 12.1.2 | Component testing |
| web-vitals | 2.1.4 | Performance monitoring |

## Project Structure

```
itmon/
├── public/                  # Static assets
│   ├── index.html          # HTML entry point (root div)
│   ├── manifest.json       # PWA configuration
│   ├── favicon.ico         # Browser icon
│   └── robots.txt          # SEO configuration
├── src/                     # React source code
│   ├── App.js              # Main component (product categories)
│   ├── App.test.js         # App component tests
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles
│   ├── reportWebVitals.js  # Performance metrics
│   └── setupTests.js       # Jest configuration
├── package.json            # Dependencies and scripts
├── package-lock.json       # Locked dependencies
├── README.md               # Forking/setup instructions
└── CLAUDE.md               # This file
```

## Development Commands

```bash
# Install dependencies (run first after cloning)
npm install
# or
yarn

# Start development server (port 3000)
npm start

# Run tests in watch mode
npm test

# Create production build
npm run build

# Eject CRA config (irreversible - avoid unless necessary)
npm run eject
```

## Code Conventions

### Component Patterns

- **Functional components** with arrow function syntax
- **No class components** - use hooks when state is needed
- Export default at the end of file

```javascript
const ComponentName = () => {
  return (
    <div>...</div>
  );
};

export default ComponentName;
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `App`, `CategoryItem` |
| Files | camelCase | `reportWebVitals.js` |
| CSS classes | kebab-case | `categories-container` |
| Variables/functions | camelCase | `handleClick` |

### CSS Patterns

- **Plain CSS** (no Sass, CSS-in-JS, or Tailwind)
- **BEM-like naming**: `block-container`, `block-body-container`
- Global styles in `src/index.css`
- Component styles should be colocated with components

### JSX Guidelines

- Use single quotes for string literals in JSX attributes
- Semantic HTML elements where appropriate
- Self-closing tags for elements without children

## Testing

### Framework

- Jest (via react-scripts) for test running
- React Testing Library for component testing
- `@testing-library/jest-dom` for DOM matchers

### Running Tests

```bash
npm test              # Interactive watch mode
npm test -- --coverage # With coverage report
```

### Test File Naming

- Place tests alongside components: `Component.test.js`
- Or in `__tests__` directory

### Current Test Status

The existing `App.test.js` contains CRA boilerplate that doesn't match current implementation and will fail. Tests need updating when modifying the App component.

## Key Files Reference

| File | Purpose |
|------|---------|
| `src/App.js` | Main application component with 5 category placeholders (Hats, Jackets, Sneakers, Womens, Mens) |
| `src/index.js` | React entry point with StrictMode |
| `src/index.css` | Base body/font styles |
| `package.json` | Project config, dependencies, npm scripts |
| `public/index.html` | HTML template with root mounting point |

## Architecture Notes

### Current Implementation

- Single `App` component with hardcoded category structure
- No component hierarchy beyond App
- No routing (React Router not installed)
- No state management (no Context API or Redux)
- No backend/API integration
- Placeholder image comments in JSX

### Planned Features (per README)

- Firebase integration for backend
- Product catalog with images
- Shopping functionality

## Important Notes for AI Assistants

### Do's

- Follow existing code style (functional components, arrow functions)
- Use kebab-case for CSS class names
- Keep components simple and focused
- Use React Testing Library for new tests
- Install new dependencies sparingly (this is a teaching project)

### Don'ts

- Don't add unnecessary abstractions or complexity
- Don't eject from CRA without explicit request
- Don't add TypeScript (project uses JavaScript)
- Don't refactor working code without being asked
- Don't add state management libraries without discussion

### Common Tasks

**Adding a new component:**
1. Create `ComponentName.js` in `src/`
2. Use functional component with arrow function
3. Add corresponding CSS if needed
4. Export default the component
5. Import and use in parent component

**Adding styles:**
1. Add CSS classes to `src/index.css` for global styles
2. Or create component-specific CSS file and import it

**Updating tests:**
1. Use React Testing Library patterns
2. Focus on user behavior, not implementation details
3. Run `npm test` to verify

## ESLint Configuration

The project extends CRA's ESLint rules:
- `react-app` - React-specific rules
- `react-app/jest` - Jest testing rules

ESLint runs automatically during development and build.

## Browser Support

**Production:** >0.2% market share, excluding dead browsers and Opera Mini
**Development:** Latest Chrome, Firefox, and Safari

## Git Workflow

- Main development happens on feature branches
- Lesson branches exist for course checkpoints (e.g., `lesson-15`)
- Commit messages should be descriptive
- The README contains forking/cloning instructions for students
