# HR Workflow Designer – Tredence Case Study

A fully functional HR Workflow Designer prototype built with React + React Flow concepts, demonstrating visual workflow authoring, configurable node forms, mock API integration, and workflow simulation.

---

## How to Run

```bash
# Option 1: Open directly
open index.html   # macOS
# or double-click index.html in your file manager

# Option 2: Serve locally (recommended to avoid CORS issues)
npx serve .
# or
python3 -m http.server 8080
```

No build step required. Dependencies are loaded via CDN (React 18, Babel standalone).

> For a production build: `npm create vite@latest hr-workflow -- --template react-ts`

---

## Architecture

```
hr-workflow-designer/
├── index.html              # Single-file prototype (all-in-one for submission)
│
src/ (production structure)
├── components/
│   ├── canvas/
│   │   ├── WorkflowCanvas.tsx     # Main canvas, DnD, pan/zoom
│   │   ├── EdgeLayer.tsx          # SVG bezier edge rendering
│   │   └── WorkflowNode.tsx       # Individual draggable node
│   ├── forms/
│   │   ├── NodeForm.tsx           # Form dispatcher by node type
│   │   ├── StartForm.tsx
│   │   ├── TaskForm.tsx
│   │   ├── ApprovalForm.tsx
│   │   ├── AutomatedForm.tsx
│   │   └── EndForm.tsx
│   ├── panels/
│   │   ├── Sidebar.tsx            # Node palette
│   │   ├── PropertiesPanel.tsx    # Right-side config panel
│   │   └── SandboxPanel.tsx       # Simulation output
│   └── shared/
│       ├── KVEditor.tsx           # Reusable key-value editor
│       └── Toggle.tsx             # Boolean toggle control
├── state/
│   ├── graphReducer.ts            # All graph mutations (add/move/connect/delete)
│   └── types.ts                   # TypeScript interfaces for nodes/edges/data
├── api/
│   └── mockApi.ts                 # GET /automations, POST /simulate
└── hooks/
    ├── useDragDrop.ts             # Canvas DnD logic
    └── useConnect.ts              # Edge connection state machine
```

### Key Design Decisions

**Reducer-based graph state** — All canvas mutations go through a single `graphReducer`. This makes state predictable, enables undo/redo (future), and keeps components pure. The reducer handles: `ADD_NODE`, `MOVE_NODE`, `UPDATE_NODE_DATA`, `DELETE_NODE`, `ADD_EDGE`, `DELETE_EDGE`, `SELECT_NODE`.

**Node type registry** — `NODE_TYPES` maps each type to its visual config (color, label). `DEFAULT_DATA` provides safe initial values. Adding a new node type is a single object addition — the form dispatcher and canvas rendering automatically pick it up.

**Mock API layer** — `MockAPI` is a clean module with `getAutomations()` and `simulate()` returning Promises. Swapping to a real backend requires only replacing this module — all consumers use async/await and don't know it's mocked.

**Dynamic forms** — `NodeForm` acts as a dispatcher. Each sub-form is a controlled component driven entirely by node data. The `KVEditor` component is reusable across `meta` (Start) and `customFields` (Task). The Automated Step form dynamically renders param inputs based on the selected action's `params` array from the API.

**Simulation logic** — `/simulate` validates structural constraints (no Start, no End, isolated nodes) then walks the graph via DFS from the Start node, producing a step-by-step execution log.

---

## Completed Features

- [x] Drag-and-drop node placement from sidebar palette
- [x] 5 node types: Start, Task, Approval, Automated Step, End
- [x] Node connection via handle dragging
- [x] Edge deletion (click edge)
- [x] Node deletion (hover × button)
- [x] Per-type configuration forms with controlled components
  - [x] Start: title, metadata key-value pairs
  - [x] Task: title, description, assignee, due date, custom fields
  - [x] Approval: title, approver role (select), auto-approve threshold
  - [x] Automated Step: title, action picker (from mock API), dynamic param inputs
  - [x] End: message, summary flag toggle
- [x] Mock API — `GET /automations` (Automated Step form)
- [x] Mock API — `POST /simulate` (Sandbox panel)
- [x] Workflow validation (missing Start, missing End, isolated nodes)
- [x] Step-by-step execution log in Sandbox panel
- [x] Live validation indicators in toolbar
- [x] Export workflow as JSON (modal + clipboard copy)
- [x] Pre-loaded sample onboarding workflow for demonstration

## What I'd Add With More Time

- **React Flow integration** — Replace custom canvas with `@xyflow/react` for proper pan/zoom, minimap, and edge routing
- **TypeScript** — Full typing via `src/state/types.ts` (interfaces drafted in architecture above)
- **Undo/Redo** — `useReducer` + history stack (trivial to add with current architecture)
- **Backend persistence** — Replace `MockAPI` with `fetch` calls to FastAPI endpoints
- **Cycle detection** — DFS-based cycle detection in simulation for complex graphs
- **Visual validation** — Error badges on nodes with missing required fields
- **Node templates** — Pre-built workflow starters (Onboarding, Leave Approval, etc.)
- **Auto-layout** — Dagre-based automatic node positioning
- **Tests** — Jest unit tests for `graphReducer`, RTL component tests for forms, Cypress E2E

---

## Assumptions

1. "React Flow" refers to the conceptual pattern of a flow-based editor; the single-file prototype implements the core mechanics from scratch to avoid CDN restrictions. A production build would use `@xyflow/react`.
2. No auth or persistence required per spec.
3. Mock API responses are synchronous with a 600ms artificial delay to simulate network latency.
4. Bezier curves are used for edges (cubic spline, control points at ±50% of horizontal distance).

---

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| UI | React 18 + Hooks | Specified in JD |
| State | `useReducer` | Predictable, scalable, undo-ready |
| Canvas | Custom DnD + SVG | No CDN restrictions in demo; production → @xyflow/react |
| Styling | CSS custom properties | Dark theme, no build step needed |
| API | In-memory mock | Spec requires mock, no backend |
| Types | (JS prototype) | Production → TypeScript as per JD |