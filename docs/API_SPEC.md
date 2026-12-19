# API Specification
Base server entry: server.ts
## Health Endpoint
- GET /api/health: Verify server uptime
## Teacher Endpoints
- POST /api/teacher/ask: Doubt resolution endpoint
- Supports context-aware follow-up questions
## Planner Endpoints
- POST /api/planner/generate: Create study schedule
- Accepts topic list, deadline, and daily hours
## Assessment Endpoints
- POST /api/assessment/quiz: Generate topic quiz
- POST /api/assessment/evaluate: Grade user answers
## Ingestion and Media
- POST /api/ingestion/upload: Parse notes and docs
- GET /api/media/assets: Serve visual learning aids
