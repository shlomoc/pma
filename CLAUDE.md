# CLAUDE.md - AI Assistant Guide for Kanban Board Project

**Last Updated**: 2025-12-04
**Project**: Kanban Board - Beautiful Project Management App
**Version**: 0.1.0

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Tech Stack](#architecture--tech-stack)
3. [Codebase Structure](#codebase-structure)
4. [Key Conventions & Patterns](#key-conventions--patterns)
5. [State Management](#state-management)
6. [Styling & Theming](#styling--theming)
7. [Development Workflow](#development-workflow)
8. [Testing Strategy](#testing-strategy)
9. [API Integration](#api-integration)
10. [Common Tasks](#common-tasks)
11. [Important Notes for AI Assistants](#important-notes-for-ai-assistants)
12. [Future Roadmap](#future-roadmap)

---

## Project Overview

### What is This?

A stunning, fully-featured Kanban board application built with modern web technologies. The app provides beautiful drag-and-drop task management with smooth animations, localStorage persistence, and AI-powered prompt generation.

### Key Features

- **Kanban Board**: Default columns (TODO, In Progress, Completed) with custom column support
- **Task Management**: Add, edit, delete tasks with titles and descriptions
- **Drag & Drop**: Smooth @dnd-kit powered drag-and-drop between columns
- **LocalStorage Persistence**: Automatic save/restore of board state
- **Dark Mode**: Full light/dark theme support with toggle
- **AI Integration**: Generate Claude Code prompts from tasks using Anthropic API
- **Responsive Design**: Mobile-first design (280px to desktop)
- **Beautiful UI**: Framer Motion animations, Tailwind CSS styling

### Target Users

- Individual developers organizing coding projects
- Small teams managing tasks collaboratively
- Anyone who loves beautiful, performant UIs

---

## Architecture & Tech Stack

### Core Technologies

```json
{
  "framework": "Next.js 15 (App Router)",
  "language": "TypeScript 5.3",
  "ui": "React 19 RC",
  "styling": "Tailwind CSS 3.4",
  "state": "Zustand 4.5 with persist middleware",
  "dragDrop": "@dnd-kit 6.1 (core + sortable + utilities)",
  "animations": "Framer Motion 11.0",
  "icons": "lucide-react 0.344",
  "ai": "@anthropic-ai/sdk 0.68",
  "testing": "Playwright 1.56"
}
```

### Why These Choices?

- **Next.js 15 App Router**: Server components, automatic code splitting, great DX
- **TypeScript**: Type safety prevents runtime errors, excellent IDE support
- **Zustand**: Lightweight (1KB), simple API, built-in persistence
- **@dnd-kit**: Modern, accessible, performant drag-and-drop (better than react-beautiful-dnd)
- **Tailwind CSS**: Utility-first, fast styling, excellent dark mode support
- **Framer Motion**: Declarative animations, great performance

### Project Structure

```
/home/user/pma/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── api/
│   │   │   └── generate-prompt/     # AI prompt generation API route
│   │   │       └── route.ts         # POST /api/generate-prompt
│   │   ├── layout.tsx               # Root layout (metadata, ThemeProvider)
│   │   ├── page.tsx                 # Home page (Board wrapper)
│   │   └── globals.css              # Global styles + Tailwind imports
│   │
│   ├── components/
│   │   ├── kanban/                  # Kanban-specific components
│   │   │   ├── Board.tsx            # Main board (DndContext, state orchestration)
│   │   │   ├── Column.tsx           # Column container (droppable, tasks list)
│   │   │   ├── TaskCard.tsx         # Individual task card (draggable)
│   │   │   ├── AddTaskModal.tsx     # Modal for adding/editing tasks
│   │   │   ├── AddColumnModal.tsx   # Modal for creating columns
│   │   │   └── AIPromptModal.tsx    # Modal for displaying AI-generated prompts
│   │   │
│   │   ├── ui/                      # Reusable UI primitives
│   │   │   ├── Button.tsx           # Primary, secondary, danger variants
│   │   │   ├── Input.tsx            # Text input with consistent styling
│   │   │   ├── Textarea.tsx         # Multi-line text input
│   │   │   └── Modal.tsx            # Base modal with overlay + animations
│   │   │
│   │   ├── ThemeProvider.tsx        # Applies theme class to <html>
│   │   └── ThemeToggle.tsx          # Sun/Moon toggle button
│   │
│   ├── stores/
│   │   ├── kanbanStore.ts           # Zustand store for board state
│   │   └── themeStore.ts            # Zustand store for theme state
│   │
│   ├── types/
│   │   └── kanban.ts                # TypeScript interfaces (Task, Column, Board)
│   │
│   └── lib/
│       └── utils.ts                 # Utility functions (cn for classnames)
│
├── tests/                            # Playwright E2E tests
│   ├── kanban.spec.ts               # Core kanban functionality tests
│   ├── drag-drop-comprehensive.spec.ts
│   ├── ai-feature.spec.ts           # AI prompt generation tests
│   └── ...                          # Performance, QA, visual tests
│
├── docs/
│   └── FINAL_QA_REPORT.md          # QA testing report (9.4/10 rating)
│
├── package.json                     # Dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
├── tailwind.config.ts               # Tailwind customization (colors, animations)
├── next.config.js                   # Next.js configuration
├── playwright.config.ts             # Playwright test configuration
├── .env.example                     # Environment variables template
├── ROADMAP.md                       # Comprehensive product roadmap
└── README.md                        # User-facing documentation
```

---

## Codebase Structure

### File Organization Principles

1. **Component Location**:
   - Domain-specific components → `src/components/kanban/`
   - Reusable UI primitives → `src/components/ui/`
   - Layout components → `src/components/` (root)

2. **Colocation**:
   - Keep related code close (e.g., all kanban components together)
   - Tests in `/tests` directory (not colocated with components)

3. **Imports**:
   - Use `@/` alias for absolute imports (configured in tsconfig.json)
   - Example: `import { useKanbanStore } from '@/stores/kanbanStore'`

### Key Files & Responsibilities

#### `src/stores/kanbanStore.ts`
**Purpose**: Central state management for kanban board

**State Shape**:
```typescript
{
  columns: Column[],      // Array of column objects
  tasks: Task[],          // Array of task objects
  // ... methods below
}
```

**Key Methods**:
- `addColumn(title)`: Create new column
- `deleteColumn(id)`: Remove column and its tasks
- `renameColumn(id, title)`: Update column title
- `addTask(title, description, columnId)`: Create new task
- `updateTask(id, updates)`: Partial update of task
- `deleteTask(id)`: Remove task
- `reorderTasks(tasks)`: Update entire task array (for drag-drop)
- `initialize()`: Ensure default columns exist (called on mount)

**Persistence**: Automatically saved to localStorage as `kanban-storage`

#### `src/components/kanban/Board.tsx`
**Purpose**: Main orchestrator for kanban functionality

**Responsibilities**:
- Wraps entire board in `DndContext` from @dnd-kit
- Manages drag-and-drop events (`onDragStart`, `onDragOver`, `onDragEnd`)
- Handles modal state (task modal, column modal, AI modal)
- Connects UI to Zustand store actions
- Renders columns and "Add Column" button

**Important Logic**:
- `handleDragOver`: Updates task `columnId` when dragging between columns
- `handleDragOver`: Reorders tasks when dragging within same column
- `getTasksByColumn`: Filters and sorts tasks for each column

#### `src/components/kanban/Column.tsx`
**Purpose**: Renders a single column with its tasks

**Features**:
- Uses `useDroppable` from @dnd-kit to make column a drop target
- Maps through tasks and renders `TaskCard` components
- Uses `SortableContext` for within-column reordering
- Shows task count badge
- Delete button for custom columns (not default columns)

#### `src/components/kanban/TaskCard.tsx`
**Purpose**: Individual task card with drag capability

**Features**:
- Uses `useSortable` from @dnd-kit for drag-and-drop
- Edit, delete, and AI prompt generation actions
- Displays title and truncated description
- Framer Motion animations on hover
- Transforms during drag (opacity, scale)

#### `src/app/api/generate-prompt/route.ts`
**Purpose**: API endpoint for AI prompt generation

**Flow**:
1. Receives POST request with `{ title, description }`
2. Validates `ANTHROPIC_API_KEY` environment variable
3. Calls Anthropic API with Claude Haiku 4.5 model
4. Returns generated prompt as JSON: `{ prompt: "..." }`

**Error Handling**:
- Returns 500 if API key missing
- Returns 400 if title missing
- Returns Anthropic error status codes on API errors

---

## Key Conventions & Patterns

### TypeScript Patterns

#### Interface Definitions
All data types defined in `src/types/kanban.ts`:

```typescript
export interface Task {
  id: string          // UUID v4
  title: string       // Required
  description: string // Can be empty string
  columnId: string    // Foreign key to column
  order: number       // For sorting within column
  createdAt: number   // Unix timestamp
}

export interface Column {
  id: string   // 'todo', 'in-progress', 'completed', or UUID for custom
  title: string
  order: number // For column ordering
}
```

#### Component Props Typing
Always explicitly type props:

```typescript
interface ColumnProps {
  column: Column
  tasks: Task[]
  onAddTask: () => void
  onEditTask: (task: Task) => void
  onDeleteTask: (id: string) => void
  onDeleteColumn: (id: string) => void
  onGenerateAIPrompt: (task: Task) => void
}

const Column: React.FC<ColumnProps> = ({ column, tasks, ... }) => {
  // ...
}
```

### React Patterns

#### Client Components
All components with state/hooks must use `'use client'` directive:

```typescript
'use client'

import { useState } from 'react'
// ...
```

#### useCallback for Stable References
Wrap callback props in `useCallback` to prevent unnecessary re-renders:

```typescript
const handleAddTask = useCallback((columnId: string) => {
  setSelectedColumnId(columnId)
  setTaskModalOpen(true)
}, [])
```

#### Suspense Boundaries
Main page uses Suspense for hydration handling:

```typescript
<Suspense fallback={<LoadingFallback />}>
  <BoardContent />
</Suspense>
```

### Naming Conventions

- **Components**: PascalCase (`TaskCard.tsx`, `Board.tsx`)
- **Hooks**: camelCase with `use` prefix (`useKanbanStore`, `useThemeStore`)
- **Event Handlers**: `handle` prefix (`handleDragStart`, `handleSaveTask`)
- **Callback Props**: `on` prefix (`onAddTask`, `onDeleteColumn`)
- **Boolean Variables**: `is` or `has` prefix (`isOpen`, `hasError`)
- **Files**: Match component name exactly (`TaskCard.tsx` exports `TaskCard`)

### Code Organization

#### Import Order
1. React imports
2. Third-party libraries
3. Internal components
4. Stores/hooks
5. Types
6. Utilities

```typescript
'use client'

import React, { useState } from 'react'
import { motion } from 'framer-motion'
import { DndContext } from '@dnd-kit/core'
import Column from './Column'
import { useKanbanStore } from '@/stores/kanbanStore'
import { Task, Column as ColumnType } from '@/types/kanban'
import { cn } from '@/lib/utils'
```

#### Function Organization Within Components
1. Zustand store hooks
2. Local state (`useState`)
3. Effects (`useEffect`)
4. Event handlers
5. Utility functions
6. Return JSX

---

## State Management

### Zustand Store Pattern

Both stores (`kanbanStore` and `themeStore`) follow the same pattern:

```typescript
export const useKanbanStore = create<KanbanState>()(
  persist(
    (set, get) => ({
      // Initial state
      columns: defaultColumns,
      tasks: [],

      // Actions
      addTask: (title, description, columnId) => {
        const newTask = { /* ... */ }
        set((state) => ({
          tasks: [...state.tasks, newTask]
        }))
      },

      // Can access current state with get()
      someAction: () => {
        const currentState = get()
        // ...
      }
    }),
    {
      name: 'kanban-storage',  // localStorage key
      version: 1,               // For migration support
    }
  )
)
```

### Using Stores in Components

**Select Specific Values** (prevents unnecessary re-renders):
```typescript
const columns = useKanbanStore((state) => state.columns)
const addTask = useKanbanStore((state) => state.addTask)
```

**Select Multiple Values**:
```typescript
const { columns, tasks, addTask, deleteTask } = useKanbanStore()
```

### Store Hydration

Zustand persist middleware has hydration delay. Handle with:

```typescript
useEffect(() => {
  initialize() // Ensures default columns exist after hydration
}, [initialize])
```

### State Update Patterns

**Add Item**:
```typescript
set((state) => ({
  tasks: [...state.tasks, newTask]
}))
```

**Update Item**:
```typescript
set((state) => ({
  tasks: state.tasks.map(task =>
    task.id === id ? { ...task, ...updates } : task
  )
}))
```

**Delete Item**:
```typescript
set((state) => ({
  tasks: state.tasks.filter(task => task.id !== id)
}))
```

**Replace Array** (for reordering):
```typescript
set({ tasks: newOrderedTasks })
```

---

## Styling & Theming

### Tailwind CSS Configuration

**Custom Theme Extensions** (`tailwind.config.ts`):

```typescript
theme: {
  extend: {
    colors: {
      primary: '#2563eb',   // Blue
      secondary: '#10b981', // Green
      accent: '#f97316',    // Orange
    },
    animation: {
      'fade-in': 'fadeIn 0.3s ease-in-out',
      'slide-up': 'slideUp 0.3s ease-out',
    }
  }
}
```

### Dark Mode Implementation

**Tailwind Config**:
```typescript
darkMode: 'class'  // Uses .dark class on <html>
```

**Theme Provider** (`src/components/ThemeProvider.tsx`):
- Reads theme from Zustand store
- Adds/removes `dark` class on `<html>` element
- Persisted to localStorage as `theme-storage`

**Using Dark Mode in Components**:
```typescript
<div className="bg-white dark:bg-gray-800">
  <h1 className="text-gray-900 dark:text-gray-100">Title</h1>
</div>
```

### Component Styling Patterns

#### Button Variants
Defined in `src/components/ui/Button.tsx`:

```typescript
variant: 'primary' | 'secondary' | 'danger'
size: 'sm' | 'md' | 'lg'
```

**Usage**:
```typescript
<Button variant="primary" size="lg" onClick={handleClick}>
  Add Task
</Button>
```

#### Utility Function: `cn()`
From `src/lib/utils.ts` - combines Tailwind classes:

```typescript
import { cn } from '@/lib/utils'

<div className={cn(
  "base-class",
  isActive && "active-class",
  className  // Allow overrides
)}>
```

### Framer Motion Animations

**Common Patterns**:

```typescript
// Fade in on mount
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.3 }}
>

// Staggered children
<motion.div
  variants={{
    hidden: { opacity: 0 },
    show: { opacity: 1, transition: { staggerChildren: 0.1 } }
  }}
  initial="hidden"
  animate="show"
>
  {items.map(item => (
    <motion.div variants={itemVariants} key={item.id} />
  ))}
</motion.div>

// Exit animations
<AnimatePresence>
  {isOpen && (
    <motion.div
      initial={{ opacity: 0, scale: 0.95 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.95 }}
    />
  )}
</AnimatePresence>
```

### Responsive Design

**Breakpoints** (Tailwind default):
- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px

**Column Width Strategy**:
```css
min-w-[280px] sm:min-w-[320px] lg:min-w-[350px]
```

Mobile → Tablet → Desktop progression.

---

## Development Workflow

### Available Scripts

```bash
# Development server (http://localhost:3000)
npm run dev

# Production build
npm run build

# Start production server
npm start

# Run linter
npm run lint

# Run Playwright tests
npx playwright test

# Run specific test file
npx playwright test tests/kanban.spec.ts

# Run tests in UI mode (interactive)
npx playwright test --ui

# Generate test report
npx playwright show-report
```

### Environment Variables

Create `.env` file (see `.env.example`):

```bash
# Required for AI prompt generation feature
ANTHROPIC_API_KEY=sk-ant-...
```

**Where to get**:
- Anthropic API Key: https://console.anthropic.com/

**Note**: API key is only required for AI prompt generation. Rest of app works without it.

### Local Development Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Set up environment**:
   ```bash
   cp .env.example .env
   # Edit .env and add ANTHROPIC_API_KEY (optional)
   ```

3. **Start dev server**:
   ```bash
   npm run dev
   ```

4. **Open browser**:
   ```
   http://localhost:3000
   ```

### Hot Reload Behavior

- **Component changes**: Instant hot reload
- **Store changes**: May require full page refresh
- **Config changes**: Requires dev server restart
- **Environment variables**: Requires dev server restart

### TypeScript Compilation

- **Type checking**: `next build` runs full type check
- **IDE integration**: VS Code with TypeScript extension recommended
- **Strict mode**: Enabled (`strict: true` in tsconfig.json)

### Common Development Issues

#### "Hydration mismatch" errors
**Cause**: Server-rendered HTML differs from client render
**Solution**: Ensure no browser-specific code runs on server
**Example**: localStorage access must be in `useEffect`

#### Dark mode not persisting
**Cause**: Zustand persist middleware hydration delay
**Solution**: Use `useEffect` to apply theme after mount

#### Drag-and-drop not working
**Cause**: `sensors` not properly configured
**Solution**: Check `activationConstraint` in Board.tsx

---

## Testing Strategy

### Playwright Configuration

**Location**: `playwright.config.ts`

**Key Settings**:
- `testDir: './tests'`
- `fullyParallel: false` - Tests run sequentially (avoid race conditions)
- `workers: 1` - Single worker for localStorage consistency
- `baseURL: 'http://localhost:3000'`
- `screenshot: 'on'` - Screenshots captured for debugging
- `video: 'retain-on-failure'` - Videos only on test failures

### Test Organization

```
tests/
├── kanban.spec.ts                    # Core CRUD operations
├── drag-drop-comprehensive.spec.ts   # Drag-and-drop functionality
├── ai-feature.spec.ts                # AI prompt generation
├── performance-test.spec.ts          # Load time, responsiveness
├── final-qa-test.spec.ts            # Comprehensive QA suite
└── ...
```

### Running Tests

**Prerequisites**:
1. Start dev server in separate terminal:
   ```bash
   npm run dev
   ```

2. Run tests:
   ```bash
   npx playwright test
   ```

### Writing New Tests

**Basic Structure**:
```typescript
import { test, expect } from '@playwright/test'

test.describe('Feature Name', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/')
    // Clear localStorage for clean state
    await page.evaluate(() => localStorage.clear())
    await page.reload()
  })

  test('should do something', async ({ page }) => {
    // Arrange
    await page.click('button:has-text("Add Task")')

    // Act
    await page.fill('input[placeholder="Task title"]', 'Test Task')
    await page.click('button:has-text("Add Task")')

    // Assert
    await expect(page.locator('text=Test Task')).toBeVisible()
  })
})
```

### Test Patterns

**Wait for localStorage updates**:
```typescript
await page.waitForTimeout(100) // Allow debounce/save
```

**Check localStorage state**:
```typescript
const stored = await page.evaluate(() =>
  localStorage.getItem('kanban-storage')
)
const data = JSON.parse(stored)
expect(data.state.tasks).toHaveLength(3)
```

**Drag and drop**:
```typescript
await page.locator('[data-task-id="task-1"]').dragTo(
  page.locator('[data-column-id="completed"]')
)
```

### QA Standards

According to `docs/FINAL_QA_REPORT.md`, the app has achieved:
- **Overall Score**: 9.4/10
- **Core Functionality**: ✅ All features working
- **Performance**: Sub-1 second load times
- **Accessibility**: Keyboard navigation supported
- **Responsive**: Works 280px to desktop

---

## API Integration

### Anthropic Claude Integration

**Endpoint**: `POST /api/generate-prompt`

**Purpose**: Generate detailed Claude Code prompts from task titles/descriptions

**Request Body**:
```typescript
{
  title: string       // Required: Task title
  description?: string // Optional: Task description
}
```

**Response**:
```typescript
{
  prompt: string  // Generated prompt text
}
```

**Error Responses**:
- `400`: Missing title
- `500`: Missing API key or API error

**Usage in Frontend** (`Board.tsx`):
```typescript
const handleGenerateAIPrompt = async (task: Task) => {
  const response = await fetch('/api/generate-prompt', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      title: task.title,
      description: task.description,
    }),
  })

  const data = await response.json()
  setAiPrompt(data.prompt)
}
```

### API Implementation Details

**Model Used**: `claude-haiku-4-5-20251001`
**Max Tokens**: 500
**System Prompt**: Instructs Claude to create actionable prompts for Claude Code

**Cost Considerations**:
- Haiku is cheapest model (appropriate for this use case)
- 500 token limit keeps costs minimal
- No caching implemented (consider for production)

### Error Handling Pattern

```typescript
try {
  const response = await fetch(...)
  if (!response.ok) {
    const errorData = await response.json()
    // Display error to user
    setAiPrompt(`Error: ${errorData.error}`)
    return
  }
  // Handle success
} catch (error) {
  // Handle network errors
  console.error('Error:', error)
  setAiPrompt(`Error: ${error.message}`)
}
```

---

## Common Tasks

### Adding a New UI Component

1. **Create component file**:
   ```bash
   # For reusable UI: src/components/ui/NewComponent.tsx
   # For kanban-specific: src/components/kanban/NewComponent.tsx
   ```

2. **Component template**:
   ```typescript
   'use client'

   import React from 'react'
   import { motion } from 'framer-motion'

   interface NewComponentProps {
     title: string
     onClick?: () => void
   }

   const NewComponent: React.FC<NewComponentProps> = ({ title, onClick }) => {
     return (
       <motion.div
         className="p-4 bg-white dark:bg-gray-800 rounded-lg"
         whileHover={{ scale: 1.02 }}
       >
         <h3 className="text-lg font-semibold text-gray-900 dark:text-gray-100">
           {title}
         </h3>
       </motion.div>
     )
   }

   export default NewComponent
   ```

3. **Import and use**:
   ```typescript
   import NewComponent from '@/components/ui/NewComponent'

   <NewComponent title="Hello" onClick={handleClick} />
   ```

### Adding a New Store Action

1. **Define action in store interface**:
   ```typescript
   interface KanbanState {
     // ... existing state
     markTaskComplete: (id: string) => void
   }
   ```

2. **Implement action**:
   ```typescript
   markTaskComplete: (id: string) => {
     set((state) => ({
       tasks: state.tasks.map(task =>
         task.id === id
           ? { ...task, columnId: 'completed' }
           : task
       )
     }))
   }
   ```

3. **Use in component**:
   ```typescript
   const markTaskComplete = useKanbanStore(state => state.markTaskComplete)

   <button onClick={() => markTaskComplete(task.id)}>
     Mark Complete
   </button>
   ```

### Adding a New Field to Task

1. **Update type** (`src/types/kanban.ts`):
   ```typescript
   export interface Task {
     id: string
     title: string
     description: string
     columnId: string
     order: number
     createdAt: number
     dueDate?: number  // NEW FIELD
   }
   ```

2. **Update store** (`addTask`, `updateTask` methods):
   ```typescript
   addTask: (title, description, columnId, dueDate?) => {
     const newTask: Task = {
       // ... existing fields
       dueDate: dueDate || undefined
     }
   }
   ```

3. **Update UI** (TaskCard, AddTaskModal):
   - Add input field to modal
   - Display due date in card
   - Pass dueDate to addTask action

4. **Update localStorage version** (if needed):
   ```typescript
   persist(
     (set, get) => ({ ... }),
     {
       name: 'kanban-storage',
       version: 2,  // Increment version
       migrate: (persistedState: any, version: number) => {
         if (version === 1) {
           // Add dueDate to existing tasks
           return {
             ...persistedState,
             tasks: persistedState.tasks.map(t => ({
               ...t,
               dueDate: undefined
             }))
           }
         }
         return persistedState
       }
     }
   )
   ```

### Adding a New API Route

1. **Create route file**:
   ```bash
   src/app/api/new-endpoint/route.ts
   ```

2. **Implement handler**:
   ```typescript
   import { NextRequest, NextResponse } from 'next/server'

   export async function POST(request: NextRequest) {
     try {
       const body = await request.json()

       // Validate
       if (!body.requiredField) {
         return NextResponse.json(
           { error: 'Missing required field' },
           { status: 400 }
         )
       }

       // Process
       const result = await someProcessing(body)

       return NextResponse.json({ result })
     } catch (error) {
       return NextResponse.json(
         { error: 'Internal server error' },
         { status: 500 }
       )
     }
   }
   ```

3. **Call from frontend**:
   ```typescript
   const response = await fetch('/api/new-endpoint', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({ requiredField: 'value' })
   })
   const data = await response.json()
   ```

### Creating a Playwright Test

1. **Create test file**:
   ```bash
   tests/new-feature.spec.ts
   ```

2. **Write test**:
   ```typescript
   import { test, expect } from '@playwright/test'

   test.describe('New Feature', () => {
     test.beforeEach(async ({ page }) => {
       await page.goto('/')
       await page.evaluate(() => localStorage.clear())
       await page.reload()
     })

     test('should perform action', async ({ page }) => {
       // Test implementation
     })
   })
   ```

3. **Run test**:
   ```bash
   npx playwright test tests/new-feature.spec.ts
   ```

---

## Important Notes for AI Assistants

### Code Quality Standards

1. **TypeScript Strictness**:
   - Always use explicit types for function parameters
   - Avoid `any` type - use `unknown` or proper types
   - Enable all strict compiler options

2. **Component Patterns**:
   - Functional components only (no class components)
   - Use `React.FC<Props>` for component typing
   - Extract complex logic into custom hooks
   - Keep components under 300 lines (split if larger)

3. **Performance Considerations**:
   - Wrap callbacks in `useCallback` when passed as props
   - Memoize expensive computations with `useMemo`
   - Use `React.memo` for expensive pure components
   - Avoid inline object/array creation in render

4. **Accessibility**:
   - Use semantic HTML (`<button>` not `<div onClick>`)
   - Include `aria-label` for icon-only buttons
   - Ensure keyboard navigation works
   - Maintain focus management in modals

### What NOT to Do

❌ **Don't modify localStorage directly**:
```typescript
// BAD
localStorage.setItem('kanban-storage', JSON.stringify(data))

// GOOD
useKanbanStore.getState().addTask(title, description, columnId)
```

❌ **Don't use inline styles**:
```typescript
// BAD
<div style={{ color: 'red' }}>

// GOOD
<div className="text-red-500 dark:text-red-400">
```

❌ **Don't forget dark mode**:
```typescript
// BAD
<div className="bg-white text-gray-900">

// GOOD
<div className="bg-white dark:bg-gray-800 text-gray-900 dark:text-gray-100">
```

❌ **Don't mutate state directly**:
```typescript
// BAD
set((state) => {
  state.tasks.push(newTask)
  return state
})

// GOOD
set((state) => ({
  tasks: [...state.tasks, newTask]
}))
```

❌ **Don't skip error handling on API calls**:
```typescript
// BAD
const data = await fetch('/api/endpoint').then(r => r.json())

// GOOD
try {
  const response = await fetch('/api/endpoint')
  if (!response.ok) throw new Error('API error')
  const data = await response.json()
} catch (error) {
  // Handle error
}
```

### When Making Changes

1. **Before editing any component**:
   - Read the component file first
   - Check for existing patterns
   - Understand the data flow
   - Review related types

2. **When adding features**:
   - Check ROADMAP.md for planned features
   - Ensure consistency with existing UX
   - Add dark mode support
   - Update types if needed
   - Add tests for critical paths

3. **When refactoring**:
   - Don't change functionality without explicit request
   - Maintain backwards compatibility
   - Run tests after refactoring
   - Update documentation if needed

4. **When fixing bugs**:
   - Understand root cause before fixing
   - Add test case that reproduces bug
   - Fix and verify test passes
   - Check for similar issues elsewhere

### Code Review Checklist

Before suggesting code, verify:

- ✅ TypeScript types are explicit and correct
- ✅ Dark mode classes included (`dark:*`)
- ✅ Responsive classes for mobile/tablet/desktop
- ✅ `'use client'` directive if using state/hooks
- ✅ Imports use `@/` alias
- ✅ Component follows naming conventions
- ✅ Error handling for async operations
- ✅ Accessibility attributes where needed
- ✅ No console.log statements (except in error handlers)
- ✅ Framer Motion animations for new UI elements
- ✅ Consistent with existing patterns

### Understanding the Data Flow

```
User Interaction
    ↓
Event Handler (Board.tsx)
    ↓
Zustand Action (kanbanStore.ts)
    ↓
State Update (immutable)
    ↓
localStorage Sync (automatic via persist middleware)
    ↓
Component Re-render (via Zustand subscription)
    ↓
UI Update (with Framer Motion animations)
```

### Common Debugging Steps

1. **State not updating?**
   - Check if you're mutating state directly
   - Verify Zustand action is called
   - Check browser console for errors
   - Inspect localStorage in DevTools

2. **Drag-drop not working?**
   - Verify `DndContext` wraps droppables
   - Check `useSortable` / `useDroppable` hooks
   - Ensure unique IDs for items
   - Check `activationConstraint` in sensors

3. **Dark mode issues?**
   - Verify `dark:` classes present
   - Check ThemeProvider is in layout
   - Inspect `<html>` element for `dark` class
   - Clear localStorage and retry

4. **API errors?**
   - Check `.env` file exists and has API key
   - Verify dev server restarted after env changes
   - Check network tab for request/response
   - Review error response body

---

## Future Roadmap

The project has an extensive roadmap documented in `ROADMAP.md`. Key upcoming features:

### Phase 1: Foundation (Months 1-2)
- User authentication & cloud sync
- Multiple boards & workspaces
- Due dates & reminders
- Task priority & labels
- Search & filtering

### Phase 2: Collaboration (Months 3-4)
- Board sharing & invitations
- Real-time collaboration
- Comments & activity feed
- Task assignment
- Board templates

### Phase 3: Enterprise (Months 5-6)
- Workspaces & team management
- File attachments & rich media
- Advanced reporting & analytics
- Automation & rules
- Import/export & integrations

### Phase 4: AI & Differentiation (Months 7-12+)
- AI-powered smart suggestions
- Time tracking & estimates
- Mobile apps (iOS & Android)
- Calendar view & timeline
- Templates marketplace
- Custom fields & views

**Strategic Goals**:
- 60%+ day-30 retention
- Viral coefficient 0.5+
- $8-15/user/month ARPU
- Competitive alternative to Trello/Asana

### Tech Stack Evolution

**Current** (Phase 0):
- Next.js 15 + React 19
- Zustand + localStorage
- Tailwind CSS + Framer Motion

**Phase 1-2**:
- Add Supabase (auth, database, real-time)
- PostgreSQL backend
- OAuth providers

**Phase 3-4**:
- Consider tRPC for API layer
- Add Redis caching
- Implement queue system (Bull)
- Mobile: React Native
- Analytics: Mixpanel/Amplitude

---

## Quick Reference

### File Paths Cheat Sheet

```
Components:     src/components/kanban/*.tsx
                src/components/ui/*.tsx
Stores:         src/stores/*.ts
Types:          src/types/kanban.ts
API Routes:     src/app/api/*/route.ts
Pages:          src/app/page.tsx
Tests:          tests/*.spec.ts
Config:         *.config.ts (root)
```

### Import Aliases

```typescript
@/*              → src/*
@/components/*   → src/components/*
@/stores/*       → src/stores/*
@/types/*        → src/types/*
@/lib/*          → src/lib/*
```

### Key Zustand Selectors

```typescript
// Kanban Store
const columns = useKanbanStore(s => s.columns)
const tasks = useKanbanStore(s => s.tasks)
const addTask = useKanbanStore(s => s.addTask)
const updateTask = useKanbanStore(s => s.updateTask)
const deleteTask = useKanbanStore(s => s.deleteTask)
const reorderTasks = useKanbanStore(s => s.reorderTasks)

// Theme Store
const theme = useThemeStore(s => s.theme)
const toggleTheme = useThemeStore(s => s.toggleTheme)
```

### Common Tailwind Patterns

```typescript
// Card
"bg-white dark:bg-gray-800 rounded-lg shadow-md"

// Text
"text-gray-900 dark:text-gray-100"

// Button Primary
"bg-blue-600 hover:bg-blue-700 text-white"

// Button Secondary
"bg-gray-200 dark:bg-gray-700 hover:bg-gray-300 dark:hover:bg-gray-600"

// Input
"border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800"

// Responsive Column
"min-w-[280px] sm:min-w-[320px] lg:min-w-[350px]"
```

### Framer Motion Presets

```typescript
// Fade in
initial={{ opacity: 0 }}
animate={{ opacity: 1 }}
transition={{ duration: 0.3 }}

// Slide up
initial={{ opacity: 0, y: 10 }}
animate={{ opacity: 1, y: 0 }}

// Scale on hover
whileHover={{ scale: 1.02 }}

// Exit animation
exit={{ opacity: 0, scale: 0.95 }}
```

---

## Support & Resources

### External Documentation

- **Next.js**: https://nextjs.org/docs
- **React**: https://react.dev
- **TypeScript**: https://www.typescriptlang.org/docs
- **Tailwind CSS**: https://tailwindcss.com/docs
- **Zustand**: https://zustand.docs.pmnd.rs
- **@dnd-kit**: https://docs.dndkit.com
- **Framer Motion**: https://www.framer.com/motion
- **Playwright**: https://playwright.dev
- **Anthropic API**: https://docs.anthropic.com

### Project Documentation

- **README.md**: User-facing documentation
- **ROADMAP.md**: Product roadmap and feature planning
- **docs/FINAL_QA_REPORT.md**: QA testing results
- **.env.example**: Environment variable template

### Contact & Issues

- **GitHub Issues**: (Add repository link)
- **Documentation Updates**: Update this file when architecture changes

---

**Last Updated**: 2025-12-04
**Document Version**: 1.0
**Maintained By**: Project Contributors

---

## Changelog

### v1.0 (2025-12-04)
- Initial comprehensive documentation
- Covered all major aspects of codebase
- Included development workflow and testing
- Added common tasks and AI assistant guidelines
