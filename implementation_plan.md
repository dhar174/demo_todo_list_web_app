# FastAPI Todo List Web App

Build a visually polished, single-page todo list application using **Python / FastAPI** for the backend and **vanilla HTML + CSS + JS** for the frontend. The app will be served entirely from FastAPI (no separate frontend build step).

## Proposed Changes

### Project Structure

```
demo_todo_list_web_app/
├── main.py              # FastAPI app, API routes, static file mounting
├── static/
│   ├── index.html       # Single-page frontend
│   ├── style.css        # Premium dark-theme stylesheet
│   └── app.js           # Client-side logic (fetch-based CRUD)
└── requirements.txt     # fastapi, uvicorn
```

---

### Backend — FastAPI (`main.py`)

#### [NEW] [main.py](file:///c:/Users/darf3/Documents/demo_todo_list_web_app/main.py)

**Data model** — Each todo is a Pydantic `BaseModel`:

```python
class Todo(BaseModel):
    id: str            # UUID4, auto-generated
    title: str         # 1–200 chars, stripped of leading/trailing whitespace
    completed: bool    # defaults to False on creation
    created_at: str    # ISO-8601 timestamp, auto-generated
```

**In-memory store** — A Python `dict[str, Todo]` keyed by UUID. Simple and sufficient for a demo — no database dependency. Data resets on server restart (acceptable for this scope).

**REST API endpoints**:

| Method | Path | Request Body | Response | Status |
|--------|------|-------------|----------|--------|
| `GET` | `/api/todos` | — | `Todo[]` sorted by `created_at` desc | `200` |
| `POST` | `/api/todos` | `{ "title": str }` | Created `Todo` | `201` |
| `PATCH` | `/api/todos/{id}` | `{ "title"?: str, "completed"?: bool }` | Updated `Todo` | `200` |
| `DELETE` | `/api/todos/{id}` | — | `{ "ok": true }` | `200` |

**Input validation & error handling**:

| Scenario | Behavior |
|----------|----------|
| `POST` with empty or whitespace-only `title` | Return `422` with clear error message |
| `POST` with `title` longer than 200 chars | Return `422` with clear error message |
| `PATCH` / `DELETE` with non-existent `id` | Return `404` with `{ "detail": "Todo not found" }` |
| `PATCH` with empty `title` (when provided) | Return `422` with clear error message |
| Malformed JSON body | FastAPI default `422` response |

**Static file serving**:
- Mount `./static` directory at `/static` path using `StaticFiles`.
- Add a root `GET /` route that returns `index.html` via `FileResponse`.
- This avoids CORS entirely — frontend and API share the same origin.

**Startup**: Uvicorn on `0.0.0.0:8000` with `--reload` for development.

---

### Frontend — HTML / CSS / JS

#### [NEW] [index.html](file:///c:/Users/darf3/Documents/demo_todo_list_web_app/static/index.html)

**Structure**:
```
<body>
  <main>
    <header>
      <h1>My Todos</h1>
      <p class="subtitle">Stay organized, one task at a time</p>
    </header>
    <section class="todo-form">
      <input id="todo-input" placeholder="What needs to be done?" maxlength="200">
      <button id="add-btn">Add</button>
    </section>
    <section class="todo-stats">
      <span id="todo-count">0 items</span>
      <span id="completed-count">0 completed</span>
    </section>
    <ul id="todo-list">
      <!-- dynamically populated -->
    </ul>
    <div id="empty-state" hidden>
      <span class="empty-icon">📝</span>
      <p>No todos yet — add one above!</p>
    </div>
  </main>
</body>
```

**SEO & meta tags**:
- `<title>Todo List — Stay Organized</title>`
- `<meta name="description" content="A minimal, elegant todo list app…">`
- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- Single `<h1>` per page.

**External resources**:
- Google Fonts: *Outfit* (700) + *DM Sans* (400, 500).

**Unique IDs for testing** (all interactive elements get deterministic IDs):

| Element | ID |
|---------|-----|
| Text input | `todo-input` |
| Add button | `add-btn` |
| Todo list container | `todo-list` |
| Empty state message | `empty-state` |
| Item count | `todo-count` |
| Completed count | `completed-count` |
| Each todo `<li>` | `todo-{uuid}` |
| Each checkbox | `check-{uuid}` |
| Each delete button | `delete-{uuid}` |

---

#### [NEW] [style.css](file:///c:/Users/darf3/Documents/demo_todo_list_web_app/static/style.css)

**Aesthetic direction — "Midnight Glass"**: A sleek dark theme with frosted-glass panels, subtle gradient accents, and smooth micro-animations.

**Design tokens** (CSS custom properties):

```css
:root {
    --bg-primary:     #0d0d0d;
    --bg-secondary:   #1a1a2e;
    --glass-bg:       rgba(255, 255, 255, 0.04);
    --glass-border:   rgba(255, 255, 255, 0.08);
    --accent-start:   #00d2ff;    /* teal */
    --accent-end:     #3a7bd5;    /* blue */
    --danger:         #ff6b6b;    /* coral */
    --danger-hover:   #ff5252;
    --text-primary:   #f0f0f0;
    --text-secondary: #8a8a9a;
    --text-completed: #555566;
    --radius:         12px;
    --transition:     0.25s cubic-bezier(0.4, 0, 0.2, 1);
    --font-display:   'Outfit', sans-serif;
    --font-body:      'DM Sans', sans-serif;
}
```

**Key styling details**:

| Component | Style Treatment |
|-----------|----------------|
| **Page background** | Linear gradient `var(--bg-primary)` → `var(--bg-secondary)`, fixed, full viewport. A subtle radial glow (`var(--accent-start)` at 5% opacity) positioned top-center for depth. |
| **Main container** | Max-width `560px`, centered. Glassmorphic card: `var(--glass-bg)` background, `backdrop-filter: blur(16px)`, 1px `var(--glass-border)` border, `var(--radius)` corners, generous padding (`2rem 2.5rem`). Box shadow with layered depths. |
| **Input field** | Full-width, transparent background with subtle bottom border. On focus: bottom border animates to accent gradient, faint glow shadow appears. Font size `1rem`, `var(--font-body)`. |
| **Add button** | Gradient background (`var(--accent-start)` → `var(--accent-end)`). Rounded corners, bold text. Hover: `scale(1.04)` + brighter shadow. Active: `scale(0.97)`. Disabled state with reduced opacity. |
| **Todo item (`<li>`)** | Flex row (checkbox · text · delete button). Glassmorphic sub-card with lighter glass background. Hover: subtle border brightness increase + slight translateY lift. |
| **Checkbox** | Custom-styled `<input type="checkbox">`: rounded square, accent gradient fill when checked, animated checkmark via CSS `::after` pseudo-element, pulse animation on check (`@keyframes pulse`). |
| **Todo text** | `var(--font-body)` at `0.95rem`. When completed: `text-decoration: line-through`, color fades to `var(--text-completed)`, opacity drops to `0.6`. Transition on all properties. |
| **Delete button** | Icon-only (`×`), transparent by default, `var(--danger)` on hover, scale bump on hover. Only fully visible on `<li>:hover` (opacity 0 → 1 on parent hover). |
| **Stats bar** | Flex row between input and list. Small text, `var(--text-secondary)`, counts update live. |
| **Empty state** | Centered, faded text + emoji icon, gentle float animation (`@keyframes float`: translateY ±6px over 3s). |

**Animations & keyframes**:

| Animation | Usage | Definition |
|-----------|-------|------------|
| `slideUp` | New todo entry | `from { opacity: 0; transform: translateY(12px) }` → `to { opacity: 1; transform: translateY(0) }`, 0.3s ease-out. Staggered via `animation-delay` on each `<li>`. |
| `fadeOut` | Todo deletion | `to { opacity: 0; transform: translateX(20px); height: 0; padding: 0; margin: 0 }`, 0.3s ease-in. Applied via JS class before DOM removal. |
| `pulse` | Checkbox toggle | Brief `scale(1.3)` → `scale(1)` on the checkbox, 0.2s. |
| `float` | Empty state icon | Looping `translateY(0)` → `translateY(-6px)` → `translateY(0)`, 3s ease-in-out infinite. |
| `glow` | Input focus | Looping subtle shadow intensity change, 2s. |

**Responsive design**:
- Below `600px`: reduce padding to `1.5rem 1rem`, font sizes scale down slightly.
- Touch targets: minimum `44px × 44px` for buttons and checkboxes (WCAG 2.5.5).

---

#### [NEW] [app.js](file:///c:/Users/darf3/Documents/demo_todo_list_web_app/static/app.js)

**Core functions**:

| Function | Behavior |
|----------|----------|
| `fetchTodos()` | `GET /api/todos` → parse JSON → call `renderTodos(todos)`. Called on page load. |
| `addTodo()` | Read `#todo-input` value, trim it. If empty, shake the input (CSS class `shake` for 0.5s) and return. `POST /api/todos` with `{ title }` → clear input → `fetchTodos()`. |
| `toggleTodo(id)` | `PATCH /api/todos/{id}` with `{ completed: !current }` → `fetchTodos()`. |
| `deleteTodo(id)` | Add `fade-out` CSS class to `#todo-{id}`. After 300ms animation: `DELETE /api/todos/{id}` → `fetchTodos()`. |
| `renderTodos(todos)` | Clear `#todo-list`. For each todo, create `<li>` with checkbox, text span, delete button. Apply staggered `slideUp` animation delay (`index * 50ms`). Toggle `#empty-state` visibility. Update `#todo-count` and `#completed-count` text. |

**Event bindings**:
- `#add-btn` click → `addTodo()`.
- `#todo-input` `keydown` (Enter) → `addTodo()`.
- Delegated click on `#todo-list` → detect checkbox clicks (`toggleTodo`) and delete button clicks (`deleteTodo`).
- `DOMContentLoaded` → `fetchTodos()`.

**Error handling**:
- Wrap all `fetch` calls in try/catch.
- On API error (non-2xx): log to console, show a brief toast-style notification at the top (auto-dismisses after 3s).
- On network failure: show "Unable to reach server" toast.

**UX polish**:
- Disable `#add-btn` while a request is in-flight (prevent double-submit).
- After adding, return focus to `#todo-input`.
- Input `shake` animation on empty submit attempt.

---

### Dependencies

#### [NEW] [requirements.txt](file:///c:/Users/darf3/Documents/demo_todo_list_web_app/requirements.txt)

```
fastapi
uvicorn[standard]
```

---

## Verification Plan

### Step 1 — Server startup

1. Install dependencies: `pip install -r requirements.txt`
2. Start server: `uvicorn main:app --reload --host 0.0.0.0 --port 8000`
3. Verify the server responds: navigate to `http://localhost:8000` and confirm the page loads.

### Step 2 — Add a todo (browser test)

1. Open `http://localhost:8000` in the browser.
2. Take a screenshot to confirm the "Midnight Glass" dark UI renders correctly.
3. Type `"Buy groceries"` into `#todo-input`.
4. Click `#add-btn` (or press Enter).
5. **Assert**: `#todo-list` now contains an `<li>` with text "Buy groceries".
6. **Assert**: `#todo-count` shows "1 item".
7. **Assert**: `#empty-state` is hidden.

### Step 3 — Complete a todo (browser test)

1. Click the checkbox for "Buy groceries" (`#check-{id}`).
2. **Assert**: The todo text shows a strikethrough style.
3. **Assert**: `#completed-count` shows "1 completed".
4. Click the checkbox again to un-complete.
5. **Assert**: Strikethrough is removed, count returns to "0 completed".

### Step 4 — Delete a todo (browser test)

1. Click the delete button (`#delete-{id}`) for "Buy groceries".
2. Wait 300ms for the fade-out animation.
3. **Assert**: `#todo-list` is empty (no `<li>` children).
4. **Assert**: `#empty-state` is visible.
5. **Assert**: `#todo-count` shows "0 items".

### Step 5 — Edge cases (browser test)

1. Attempt to add a todo with an empty input → **Assert**: no item is added, input shakes.
2. Add two todos ("Walk the dog", "Read a book") → **Assert**: count shows "2 items".
3. Complete one → **Assert**: completed count shows "1 completed".

### Step 6 — Visual review

1. Take a final screenshot of the fully populated state.
2. Visually confirm: dark background, glass panels, gradient accent on button, correct typography, animations functional.
