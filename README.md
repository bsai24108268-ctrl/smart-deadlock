# Smart Deadlock Detection and Avoidance Simulator

## Architecture

- **`backend/core/`** — Pure Python 3.11+ OS simulation engine with zero web dependencies:
  - `models.py`: `ResourceType`, `Process`, `SimulationEvent`, `SystemState` with invariant validation (`Allocation <= Max`, `Max <= total_instances`, `sum(Allocation) <= total_instances`, non-negative integers).
  - `banker.py`: Banker's Safety Algorithm (`Work`/`Finish` trace, optional all-safe-sequences enumeration with limit) and Resource-Request Algorithm (reject `> Need`, wait `> Available`, tentative allocation + safety check + rollback if unsafe).
  - `detector.py`: Resource Allocation Graph (RAG), Wait-For Graph (WFG), DFS cycle detection for single-instance resources, matrix-based detection for multi-instance resources (never reporting a cycle alone as deadlock), and transparent heuristic `compute_deadlock_risk()`.
  - `recovery.py`: `TERMINATE_ALL`, `TERMINATE_ONE_BY_ONE`, and `PREEMPT_RESOURCES` (with rollback) using configurable weighted victim selection (`priority`, `resources_held`, `work_completed`, `remaining_need`, `times_preempted` anti-starvation).
  - `simulator.py`: Discrete-event simulator with `NO_HANDLING`, `PREVENTION` (`RESOURCE_ORDERING`, `HOLD_AND_WAIT`, `PREEMPTION`), `AVOIDANCE`, `DETECTION_AND_RECOVERY`, seeded workload generator, `play`/`pause`/`step_forward`/`step_back`/`reset`, metrics, and `compare_modes()`.
- **`backend/api/`** — FastAPI REST + WebSocket (`WS /ws/simulations/{sim_id}`) layer with Pydantic v2 schemas and structured `422`/`404`/`400` error responses.
- **`frontend/`** — React + TypeScript + Vite + Tailwind CSS dashboard featuring dark/light themes, editable matrices with inline validation, animated React Flow RAG with cycle highlighting, Banker's step-through, simulation controls & speed slider, metrics & mode comparison charts, heuristic risk indicator, "Explain this" panel, what-if analysis, JSON save/load, and PDF report export.

## Running Locally

### Backend
```bash
python -m pytest -v
uvicorn backend.api.app:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm test
npm run dev
```
