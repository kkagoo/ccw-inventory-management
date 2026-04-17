# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo — full-stack app with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database). Built for a Claude Code workshop.

## Critical Tool Usage Rules

### Subagents

Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills

- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools

- **ALWAYS use GitHub MCP tools** (`mcp__github__`*) for ALL GitHub operations
  - Exception: Local branches only — use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__`*) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Commands

```bash
# One-command startup (macOS/Linux)
./scripts/start.sh          # starts both servers
./scripts/stop.sh           # stops both servers

# Backend (manual)
cd server
uv venv && uv sync          # first-time setup
uv run python main.py       # http://localhost:8001, docs at /docs

# Frontend (manual)
cd client
npm install                 # first-time setup
npm run dev                 # http://localhost:3000
npm run build               # output: client/dist/

# Tests
cd tests
uv run pytest -v                                                          # all tests
uv run pytest backend/test_inventory.py -v                               # single file
uv run pytest backend/test_inventory.py::TestInventoryEndpoints -v       # single class
uv run pytest backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory -v  # single test
```

## Stack

- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded into memory at startup via `server/mock_data.py`

Sub-directory guidance: `server/CLAUDE.md` (FastAPI patterns), `client/CLAUDE.md` (Vue 3 patterns).

## Architecture & Key Patterns

**Filter System**: 4 filters (Time Period, Warehouse, Category, Order Status) shared via `useFilters()` composable. Filters flow as query params to every API call. Not all endpoints support all filters — inventory has no month dimension.

**Month filter** supports both direct month (`2025-01`) and quarters (`Q1-2025`) via `QUARTER_MAP` in `mock_data.py`.

**Data Flow**: `useFilters()` composable → `client/src/api.js` (skips `'all'` params) → FastAPI `apply_filters()` → Pydantic validation → Vue computed properties

**Reactivity pattern** used across all views:

- Raw data in `ref()` (`allOrders`, `inventoryItems`, etc.)
- Filtered/derived data in `computed()`
- `onMounted()` loads initial data; `watch()` on filter refs triggers reload

**Charts**: All charts are custom inline SVG — no chart library dependency. See `Dashboard.vue` for donut, line, and bar chart examples.

**i18n**: `useI18n()` composable supports en/ja locales.

## API Endpoints


| Endpoint                                                    | Filters supported                  |
| ----------------------------------------------------------- | ---------------------------------- |
| `GET /api/inventory`                                        | warehouse, category                |
| `GET /api/inventory/{id}`                                   | —                                  |
| `GET /api/orders`                                           | warehouse, category, status, month |
| `GET /api/orders/{id}`                                      | —                                  |
| `GET /api/dashboard/summary`                                | warehouse, category, status, month |
| `GET /api/demand`                                           | —                                  |
| `GET /api/backlog`                                          | —                                  |
| `GET /api/spending/summary|monthly|categories|transactions` | —                                  |
| `GET /api/reports/quarterly|monthly-trends`                 | —                                  |
| `POST /api/purchase-orders`                                 | stub (not fully implemented)       |


## Common Issues

1. Use unique keys in `v-for` (not `index`) — use `sku`, `id`, `month`, etc.
2. Validate dates before `.getMonth()` calls — mock data may have nulls
3. Update Pydantic models in `server/main.py` when changing JSON data structure in `server/data/`
4. Inventory endpoint does not support `month` filter (no time dimension in inventory data)
5. Revenue goals: $800K/month single warehouse, $9.6M YTD all months

## Design System

- Colors: Slate/gray (`#0f172a` bg, `#64748b` muted, `#e2e8f0` text)
- Status badges: green/blue/yellow/red
- Layouts: CSS Grid
- No emojis in UI

