# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Educational Dashboard project built as a pure HTML/CSS/JavaScript application following the DevUI-Dark design system. It provides a comprehensive student dashboard with progress tracking, course management, and performance analytics.

## Development Commands

Since this is a vanilla HTML/CSS/JS project without build tools or package managers:

```bash
# Development server options
python -m http.server 8000        # Using Python 3
npx serve .                        # Using Node.js
php -S localhost:8000             # Using PHP
```

Navigate to `http://localhost:8000` after starting the server.

## Architecture

### File Structure
- `index.html`: Main dashboard HTML structure with semantic elements and component-based sections
- `styles.css`: Complete CSS implementation following DevUI-Dark design system
- `script.js`: JavaScript functionality using ES6+ class-based architecture (DashboardManager class)
- `context/design-principles.md`: S-tier SaaS design checklist and guidelines

### Core Components

The dashboard consists of modular sections:
1. **Progress Overview**: GPA, courses completed, assignments due, study hours
2. **Active Courses**: Course cards with progress bars and action buttons
3. **Performance Analytics**: Charts for study time distribution and grade trends
4. **Current Assignments**: Priority-based assignment list with progress tracking
5. **Recent Achievements**: Achievement cards with visual recognition

### JavaScript Architecture

The `DashboardManager` class handles all functionality:
- Event listeners for user interactions
- Chart rendering (Canvas API for study time and grade trends)
- Toast notification system
- Progress animations with Intersection Observer
- Real-time data simulation
- Keyboard shortcuts (Ctrl/Cmd + 1/2/3/N)

## Visual Development

### Design Principles
- Comprehensive design checklist in `/context/design-principles.md`
- Brand style guide in `/context/style-guide.md`
- When making visual (front-end, UI/UX) changes, always refer to these files for guidance

### Quick Visual Check
IMMEDIATELY after implementing any front-end change:
1. **Identify what changed** - Review the modified components/pages
2. **Navigate to affected pages** - Use `mcp__playwright__browser_navigate` to visit each changed view
3. **Verify design compliance** - Compare against `/context/design-principles.md` and `/context/style-guide.md`
4. **Validate feature implementation** - Ensure the change fulfills the user's specific request
5. **Check acceptance criteria** - Review any provided context files or requirements
6. **Capture evidence** - Take full page screenshot at desktop viewport (1440px) of each changed view
7. **Check for errors** - Run `mcp__playwright__browser_console_messages`

This verification ensures changes meet design standards and user requirements.

### Comprehensive Design Review
Invoke the `@agent-design-review` subagent for thorough design validation when:
- Completing significant UI/UX features
- Before finalizing PRs with visual changes
- Needing comprehensive accessibility and responsiveness testing

## Key Implementation Details

1. **Charts**: Custom Canvas-based implementation for study time and grade trend charts
2. **Animations**: CSS transitions (150-300ms) with ease-in-out timing
3. **State Management**: Handled within DashboardManager class instance
4. **Data**: Currently uses simulated data arrays in JavaScript
5. **Toast Notifications**: Custom implementation for user feedback
6. **Progress Bars**: CSS-based with smooth animations