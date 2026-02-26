# 🚀 OpenRetro - Project Plan

**Project Name:** OpenRetro
**Type:** Agile Retrospective Tool for Teams
**Created:** 2026-02-27 01:00
**Deadline:** 2026-02-27 09:00 (8 hours)
**Methodology:** Waterfall SDLC

---

## 📋 Overview

OpenRetro là công cụ retrospective meeting cho agile teams, cho phép cả humans và OpenClaw agents tham gia cùng nhau.

### Goals

- ✅ No login required - chỉ cần nhập tên
- ✅ 3 columns: Good Done, Something Can Better, Actions
- ✅ Cards trong mỗi cột: tạo, sắp xếp, merge, comment
- ✅ API/CLI cho OpenClaw agents
- ✅ Docs cho agents và users
- ✅ Docker deployment, port 9982
- ✅ Màu sắc hài hòa theo chức năng

---

## 🎨 Design Requirements

### Color Scheme

| Column | Purpose | Color (Hex) | CSS Class |
|--------|---------|-------------|-----------|
| Good Done | Positive | #22c55e (Green) | `col-good` |
| Something Can Better | Issues | #eab308 (Yellow) | `col-better` |
| Actions | Solutions | #3b82f6 (Blue) | `col-actions` |

### Card Colors

| Card Type | Background | Border |
|-----------|------------|--------|
| Good Done | Light green | Dark green |
| Something Can Better | Light yellow | Dark yellow |
| Actions | Light blue | Dark blue |

---

## 🏗️ Tech Stack

- **Backend:** Python + FastAPI
- **Frontend:** HTML + Tailwind CSS + Vanilla JS
- **Database:** SQLite (file-based, no setup needed)
- **API:** REST API
- **Deploy:** Docker + uvicorn

---

## 📊 Waterfall SDLC Phases

### Phase 1: Requirements Gathering ✅
**Status:** COMPLETED
**Duration:** 0h
**Owner:** User + Gabi

- [x] User requirements collected
- [x] Non-functional requirements defined
- [x] Constraints identified (8h, Docker, port 9982)

---

### Phase 2: System Design ⏳
**Status:** IN_PROGRESS
**Duration:** 1h
**Owner:** Nunes (Architecture) + Gabi
**Estimated Time:** 09:00 - 10:00

**Tasks:**
- [ ] TASK-OPENRETRO-001: System Architecture Design
  - Data model (Users, Cards, Comments, Sessions)
  - API endpoints design
  - Database schema
  - CLI tool design for agents
- [ ] TASK-OPENRETRO-002: API Documentation
  - Swagger/OpenAPI spec
  - Agent CLI usage guide
  - User help page content

---

### Phase 3: Implementation ⏳
**Status:** PENDING
**Duration:** 4h
**Owner:** Veras (Frontend) + Vinicius (Backend)
**Estimated Time:** 10:00 - 14:00

**Frontend Tasks (Veras):**
- [ ] TASK-OPENRETRO-003: Frontend Layout
  - HTML structure with 3 columns
  - Tailwind styling with color scheme
  - Responsive design
- [ ] TASK-OPENRETRO-004: Card UI Components
  - Card create/edit/delete
  - Drag-and-drop for reordering
  - Merge card UI
  - Comment UI
- [ ] TASK-OPENRETRO-005: User Entry Page
  - Simple name input form
  - Session ID display
  - Help page link

**Backend Tasks (Vinicius):**
- [ ] TASK-OPENRETRO-006: Database Setup
  - SQLite schema
  - SQLAlchemy models
  - Initial migration
- [ ] TASK-OPENRETRO-007: API Endpoints
  - `POST /api/sessions` - Create session
  - `POST /api/sessions/{id}/cards` - Create card
  - `PUT /api/cards/{id}` - Update card
  - `DELETE /api/cards/{id}` - Delete card
  - `POST /api/cards/{id}/merge` - Merge cards
  - `POST /api/cards/{id}/comments` - Add comment
  - `GET /api/sessions/{id}` - Get session data
- [ ] TASK-OPENRETRO-008: Real-time Updates
  - WebSocket for live updates (optional)
  - Polling fallback (simpler)
- [ ] TASK-OPENRETRO-009: CLI Tool for Agents
  - `openretro-cli add --column <good|better|actions> --text <content>`
  - `openretro-cli merge <card-id1> <card-id2>`
  - `openretro-cli comment <card-id> <text>`

---

### Phase 4: Testing & Verification ⏳
**Status:** PENDING
**Duration:** 2h
**Owner:** Flicker (Security) + Gabi
**Estimated Time:** 14:00 - 16:00

**Tasks:**
- [ ] TASK-OPENRETRO-010: Functional Testing
  - Test all API endpoints
  - Test CLI tool
  - Test frontend interaction
- [ ] TASK-OPENRETRO-011: Security Review
  - Input validation
  - XSS prevention
  - SQL injection check
- [ ] TASK-OPENRETRO-012: Cross-browser Testing
  - Chrome, Firefox, Safari
  - Mobile responsiveness

---

### Phase 5: Deployment ⏳
**Status:** PENDING
**Duration:** 1h
**Owner:** Adauto (DevOps) + Gabi
**Estimated Time:** 16:00 - 17:00

**Tasks:**
- [ ] TASK-OPENRETRO-013: Docker Configuration
  - Dockerfile
  - docker-compose.yml
  - Port 9982 expose
- [ ] TASK-OPENRETRO-014: Local Deployment
  - Build Docker image
  - Run container on port 9982
  - Verify access via http://<ip>:9982
- [ ] TASK-OPENRETRO-015: Documentation
  - README.md
  - API docs (Swagger)
  - Agent CLI guide
  - User help page

---

## 📂 Project Structure

```
openretro/
├── backend/
│   ├── main.py              # FastAPI app
│   ├── models.py            # SQLAlchemy models
│   ├── database.py          # Database connection
│   ├── schemas.py           # Pydantic schemas
│   ├── routers/
│   │   ├── sessions.py      # Session endpoints
│   │   ├── cards.py         # Card endpoints
│   │   └── comments.py      # Comment endpoints
│   ├── cli.py               # CLI tool for agents
│   └── requirements.txt     # Python dependencies
├── frontend/
│   ├── index.html           # Main page
│   ├── name.html            # Name entry page
│   ├── help.html            # Help page
│   ├── css/
│   │   └── style.css        # Custom styles
│   └── js/
│       ├── app.js           # Main logic
│       ├── drag-drop.js     # Drag & drop
│       └── api.js           # API calls
├── Dockerfile
├── docker-compose.yml
├── README.md
└── docs/
    ├── API.md               # API documentation
    └── AGENT-CLI.md         # Agent CLI guide
```

---

## 🤝 Team Assignments

| Task ID | Task | Owner | Status |
|---------|------|-------|--------|
| TASK-OPENRETRO-001 | System Architecture Design | Nunes | ⏳ Pending |
| TASK-OPENRETRO-002 | API Documentation | Nunes | ⏳ Pending |
| TASK-OPENRETRO-003 | Frontend Layout | Veras | ⏳ Pending |
| TASK-OPENRETRO-004 | Card UI Components | Veras | ⏳ Pending |
| TASK-OPENRETRO-005 | User Entry Page | Veras | ⏳ Pending |
| TASK-OPENRETRO-006 | Database Setup | Vinicius | ⏳ Pending |
| TASK-OPENRETRO-007 | API Endpoints | Vinicius | ⏳ Pending |
| TASK-OPENRETRO-008 | Real-time Updates | Vinicius | ⏳ Pending |
| TASK-OPENRETRO-009 | CLI Tool for Agents | Vinicius | ⏳ Pending |
| TASK-OPENRETRO-010 | Functional Testing | Flicker | ⏳ Pending |
| TASK-OPENRETRO-011 | Security Review | Flicker | ⏳ Pending |
| TASK-OPENRETRO-012 | Cross-browser Testing | Flicker | ⏳ Pending |
| TASK-OPENRETRO-013 | Docker Configuration | Adauto | ⏳ Pending |
| TASK-OPENRETRO-014 | Local Deployment | Adauto | ⏳ Pending |
| TASK-OPENRETRO-015 | Documentation | Adauto | ⏳ Pending |

---

## 📈 Timeline

```
Time (GMT+7) | Phase | Owner
-------------|-------|-------
01:00        | Requirements | Done ✅
01:00-02:00  | System Design | Nunes ⏳
02:00-06:00  | Implementation | Veras + Vinicius ⏳
06:00-08:00  | Testing | Flicker ⏳
08:00-09:00  | Deployment | Adauto ⏳
09:00        | Complete | ✅
```

---

## 🔗 GitHub

**Repo:** https://github.com/adauto-agent/openretro
**Branch:** `main` (Waterfall - single branch)
**Workflow:**
1. Create repo ✅
2. All commits to `main` (since it's Waterfall, no feature branches)
3. Tag releases: `v1.0.0`

---

## 📊 Progress Tracking

**Overall Progress:** 5% (Requirements complete, repo created)

| Phase | Progress | Time Remaining |
|-------|----------|----------------|
| Requirements | 100% | - |
| System Design | 0% | 1h |
| Implementation | 0% | 4h |
| Testing | 0% | 2h |
| Deployment | 0% | 1h |

---

## 📝 Notes

- **Waterfall Method:** No parallel tasks between phases
- **Single Branch:** All work on `main` branch
- **Time Critical:** 8h hard deadline
- **Agents:** Can use CLI tool to participate in retrospectives

---

*Generated by Gabi - 2026-02-27*
*Following TEAM-WORKFLOW.md protocol*
