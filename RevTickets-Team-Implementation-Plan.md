# RevTickets Brownfield Development - Team Implementation Plan

## 📋 Project Overview

**Project Name:** RevTickets - Enterprise Ticketing System Enhancement  
**Project Type:** Brownfield Development  
**Duration:** 6 Days (Level 1 & Level 2)  
**Team Size:** 5 Members  
**Repository:** https://github.com/Revature/RevTickets  
**Base Branch:** `base-version` (MVP Foundation)

### Project Objectives

This is a **brownfield development project** focused on:
1. Working with an existing enterprise ticketing system codebase
2. Fixing critical bugs systematically (Level 1 & Level 2)
3. Implementing targeted feature enhancements (Level 1 & Level 2)
4. Maintaining code quality and minimal changes
5. Leveraging AI assistance in Cursor IDE for Level 2 tasks
6. Completing both Level 1 and Level 2 within a 6-day timeline

### Technology Stack

**Frontend:**
- Next.js 15
- React with TypeScript
- Tailwind CSS
- Flowbite UI Components

**Backend:**
- FastAPI (Python)
- Beanie ODM
- LangChain (AI Integration)

**Database:**
- MongoDB

**Infrastructure:**
- Docker & Docker Compose

---

## 📊 Project Scope: Level 1 & Level 2

### **Level 1: Critical Bugs & Small Enhancements** (Days 1-3)

**Focus:** Foundation-level bug fixes and essential feature additions  
**Approach:** Manual debugging and structured development practices  
**Base Branch:** `base-version`  
**Validation:** Compare with `level-1-complete` branch

**Level 1 Objectives:**
- ✅ Fix critical bugs affecting core functionality
- ✅ Implement essential enhancements for user experience
- ✅ Establish solid foundation for Level 2 work
- ✅ Practice minimal change approach in brownfield development

**Key Features (Level 1):**
1. **Bug Fixes:**
   - Knowledge Base search failures
   - Authentication token expiration issues
   - Ticket status update UI glitches
   - Category dropdown population issues
   - Comment posting failures
   
2. **Enhancements:**
   - AI-powered ticket summary generation
   - Knowledge Base title search functionality
   - Improved ticket filtering system
   - Enhanced user dashboard with statistics
   - Rich text comment system
   - Ticket assignment workflow

---

### **Level 2: Moderate Complexity Improvements** (Days 4-5)

**Focus:** Advanced bug fixes and moderate feature enhancements  
**Approach:** Leverage Cursor IDE AI assistance for accelerated development  
**Base Branch:** `level-1-complete`  
**Validation:** Compare with `level-2-complete` branch

**Level 2 Objectives:**
- ✅ Resolve harder-to-reproduce bugs (race conditions, caching issues)
- ✅ Implement moderate complexity feature upgrades
- ✅ Optimize performance and improve error handling
- ✅ Enhance UI responsiveness and user experience
- ✅ Use Cursor IDE's AI features effectively (explain code, suggest fixes, generate changes)

**Key Features (Level 2):**
1. **Advanced Bug Fixes:**
   - Race conditions in async requests
   - Caching mismatch issues
   - Performance bottlenecks in ticket listing
   - Cross-browser compatibility issues
   - Complex validation edge cases
   
2. **Improvements:**
   - Optimized database queries for better performance
   - Advanced error handling and user feedback
   - Enhanced search functionality with filters
   - Improved UI responsiveness and loading states
   - Better state management across components
   - Advanced AI features integration

---

## 👥 Team Structure & Role Assignments

### Team Member Roles (5-Person Team)

#### **Member 1: Team Lead / Full-Stack Developer**
**Primary Responsibilities:**
- Overall project coordination and timeline management
- Architecture decisions and code review
- Integration between frontend and backend
- Git workflow management and merge conflict resolution
- Documentation oversight

**Technical Focus:**
- System architecture understanding
- Critical bug prioritization
- Cross-module integration
- Team unblocking

---

#### **Member 2: Frontend Lead**
**Primary Responsibilities:**
- Frontend bug fixes and enhancements
- UI/UX consistency enforcement
- Component library management
- Frontend testing and validation

**Technical Focus:**
- Next.js pages and components
- React hooks and context management
- API integration (frontend side)
- Responsive design implementation

---

#### **Member 3: Backend Lead**
**Primary Responsibilities:**
- Backend bug fixes and enhancements
- API endpoint development and fixes
- Database operations and optimization
- Service layer implementation

**Technical Focus:**
- FastAPI routes and services
- MongoDB/Beanie ODM operations
- Authentication and authorization
- Backend validation and error handling

---

#### **Member 4: Full-Stack Developer (Frontend-Heavy)**
**Primary Responsibilities:**
- Supporting frontend development
- Feature enhancement implementation
- Component development and refinement
- Testing and QA support

**Technical Focus:**
- UI component development
- Form handling and validation
- State management
- User experience improvements

---

#### **Member 5: Full-Stack Developer (Backend-Heavy)**
**Primary Responsibilities:**
- Supporting backend development
- AI integration and enhancement
- Database operations
- API documentation

**Technical Focus:**
- LangChain integration
- Service layer enhancements
- Data model improvements
- API testing and validation

---

## 📅 Timeline & Milestones

### **6-Day Accelerated Timeline: Level 1 & Level 2**

This implementation plan is designed to complete both Level 1 and Level 2 within a 6-day sprint:
- **Days 1-3:** Level 1 (Setup, Bug Fixes, Essential Enhancements)
- **Days 4-5:** Level 2 (Advanced Bugs, Moderate Improvements with AI Assistance)
- **Day 6:** Integration, Testing, and Presentation

---

================================================================================
## 🎯 LEVEL 1 IMPLEMENTATION (Days 1-3)
================================================================================

### **Day 1: Project Setup & Level 1 Analysis** (Foundation Day)

#### Morning Session (3-4 hours)
**All Team Members:**
- [ ] Clone repository and verify access
- [ ] Checkout `base-version` branch
- [ ] Set up local development environment
- [ ] Run `docker-compose up --build` and verify system works
- [ ] Test demo login credentials (both users and agents)
- [ ] Explore frontend at http://localhost:3000
- [ ] Explore API docs at http://localhost:8000/docs

**Team Lead:**
- [ ] Set up team communication channels (Slack/Discord/Teams)
- [ ] Create project board (GitHub Projects/Trello/Jira)
- [ ] Establish daily standup schedule (15 mins)
- [ ] Review Git branching strategy with team

#### Afternoon Session (3-4 hours)
**Team Activities:**
- [ ] Team walkthrough of system architecture (documents 4 & 5)
- [ ] Review reusable components and libraries (documents 6 & 7)
- [ ] Analyze Level 1 bugs and enhancements (document 8)
- [ ] Team discussion: Identify dependencies between tasks
- [ ] Create feature branches for each bug/enhancement

**Individual Tasks:**
- **Frontend Lead & Developer 4:** Map frontend components and pages
- **Backend Lead & Developer 5:** Map backend services and routes
- **Team Lead:** Document task assignments and create tracking board

#### Evening (Optional - 1-2 hours)
- [ ] Read through reference branches (`bug-l1-*`, `enhancement-l1-*`)
- [ ] Set up IDE preferences and extensions
- [ ] Familiarize with codebase using Cursor Chat

**Day 1 Deliverables:**
- ✅ Working local development environment for all members
- ✅ Task breakdown and assignment document
- ✅ Git branching strategy defined
- ✅ Project tracking board set up

---

### **Day 2: Level 1 Bug Fixes & Start Enhancements** (L1 Development Day 1)

#### Morning Standup (15 mins)
- Yesterday's progress review
- Today's goals alignment
- Blocker identification

#### Development Sessions (6-7 hours)

**Bug Fix Strategy:**
1. Create individual branch: `bug-l1-[bug-name]-[your-name]`
2. Reproduce bug locally
3. Identify root cause (minimum code change approach)
4. Implement fix
5. Test thoroughly
6. Commit with clear message: `fix: [bug description]`
7. Push and create PR to `dev` branch

---

### **🎯 INDEPENDENT TASK ALLOCATION (Minimal Conflicts)**

Each member owns specific tasks with dedicated files to avoid merge conflicts:

---

#### **Member 1: Team Lead (Backend Auth & Assignment)**

**Branch:** `bug-l1-auth-token-member1`

**Tasks:**
- [ ] 🐛 **Bug L1-1:** Authentication token expiration issues
  - **Files:** `backend/src/utils/security.py`, `backend/src/api/v1/routes/auth.py`
  - **Issue:** Users randomly logged out, token refresh not working
  - **Priority:** Critical
  
- [ ] ✨ **Enhancement L1-1:** Ticket Assignment Workflow (Part 1 - Backend)
  - **Files:** `backend/src/api/v1/routes/tickets.py`, `backend/src/services/ticket_service.py`
  - **Tasks:** Add assignment endpoint, validation, assignment history
  - **Priority:** Medium

**Why No Conflicts:** Auth system is isolated; ticket_service work done first (Day 2 morning) before Member 5

**Merge Order:** #4 (after Member 2, 4, 3)

---

#### **Member 2: Frontend Lead (UI Components & Dashboard)**

**Branch:** `bug-l1-ui-components-member2`

**Tasks:**
- [ ] 🐛 **Bug L1-2:** Ticket status update UI glitches
  - **Files:** `frontend/src/app/features/tickets/components/TicketStatusDropdown.tsx`
  - **Issue:** Status dropdown doesn't update visually after selection
  - **Priority:** Medium
  
- [ ] 🐛 **Bug L1-3:** Category dropdown not populating
  - **Files:** `frontend/src/app/features/tickets/components/CategoryDropdown.tsx`
  - **Issue:** Category dropdown empty on ticket creation form
  - **Priority:** High

- [ ] ✨ **Enhancement L1-2:** User Dashboard Improvements
  - **Files:** `frontend/src/app/dashboard/page.tsx`, `frontend/src/app/dashboard/components/`
  - **Tasks:** Statistics widgets, recent activity feed, quick action buttons
  - **Priority:** Low

**Why No Conflicts:** All frontend UI components, completely separate files

**Merge Order:** #1 (First - no dependencies)

---

#### **Member 3: Backend Lead (Comments & AI Features)**

**Branch:** `bug-l1-comments-ai-member3`

**Tasks:**
- [ ] 🐛 **Bug L1-4:** Comment posting failures
  - **Files:** `backend/src/api/v1/routes/comments.py`, `backend/src/services/comment_service.py`, `backend/src/schemas/comment.py`
  - **Issue:** Comments fail to post with vague error messages
  - **Priority:** High

- [ ] ✨ **Enhancement L1-3:** AI Ticket Summary Generation
  - **Files:** `backend/src/langchain_app/chains/summary_chain.py`, `backend/src/services/ai_service.py`
  - **Tasks:** Create summary generation chain, add API endpoint, error handling
  - **Priority:** High

- [ ] ✨ **Enhancement L1-4:** Enhanced Comment System (Backend)
  - **Files:** `backend/src/api/v1/routes/comments.py` (edit/delete endpoints)
  - **Tasks:** Edit endpoint, delete endpoint (soft delete), validation
  - **Priority:** Medium

**Why No Conflicts:** AI and comment services completely separate from other backend work

**Merge Order:** #3 (after Member 2 and 4)

---

#### **Member 4: Full-Stack Developer (KB Search & Comment Frontend)**

**Branch:** `bug-l1-kb-search-member4`

**Tasks:**
- [ ] 🐛 **Bug L1-5:** Knowledge Base search failures
  - **Files:** 
    - Frontend: `frontend/src/app/features/articles/components/ArticleSearch.tsx`
    - Backend: `backend/src/services/article_service.py`
  - **Issue:** KB search returns no results even when matching articles exist
  - **Priority:** High

- [ ] ✨ **Enhancement L1-5:** Knowledge Base Title Search
  - **Files:** Same as above (builds on bug fix)
  - **Tasks:** Add search input, implement backend search, display results
  - **Priority:** Medium

- [ ] ✨ **Enhancement L1-6:** Enhanced Comment System (Frontend)
  - **Files:** `frontend/src/app/features/tickets/components/CommentEditor.tsx`
  - **Tasks:** Rich text editor integration, edit mode UI, relative timestamps
  - **Priority:** Medium

**Why No Conflicts:** KB/articles area is isolated; comment frontend separate from Member 3's backend

**Merge Order:** #2 (after Member 2, before Member 3)

---

#### **Member 5: Full-Stack Developer (Ticket Filtering)**

**Branch:** `enhancement-l1-filtering-member5`

**Tasks:**
- [ ] ✨ **Enhancement L1-7:** Improved Ticket Filtering
  - **Files:**
    - Frontend: `frontend/src/app/features/tickets/components/TicketFilters.tsx`
    - Backend: `backend/src/services/ticket_service.py` (query filtering logic)
  - **Tasks:** Multi-select filters, filter state management, clear filters, backend query support
  - **Priority:** Medium

**Why Minimal Conflicts:** 
- Frontend filtering component is NEW (no conflicts)
- Backend ticket_service.py - work on this AFTER Member 1 finishes (Day 2 afternoon/Day 3)
- OR: Do frontend first (Day 2), backend after Member 1 merges (Day 3)

**Merge Order:** #5 (Last - depends on Member 1's ticket_service work being merged first)

---

### **🔄 Merge Sequence to Avoid Conflicts:**

**Day 2 Evening / Day 3:**

1. **Member 2** → `dev` (First - no dependencies)
2. **Member 4** → `dev` (Independent KB/articles work)
3. **Member 3** → `dev` (Independent comments/AI work)
4. **Member 1** → `dev` (Includes ticket_service.py changes)
5. **Member 5** → `dev` (Last - depends on Member 1's ticket_service)

#### Code Review Session (1-2 hours - End of Day)
- [ ] All members review each other's PRs
- [ ] Team Lead approves and merges bug fixes
- [ ] Update project tracking board

---

### **📊 Day 2-3 Progress Tracking**

**Each Member Works Independently:**
- Create your branch from `base-version`
- Work on YOUR assigned tasks only
- Commit frequently with clear messages
- Push to team repo regularly
- Create PR when complete
- Review others' PRs

**Communication:**
- Quick daily standup (15 mins) - share progress, blockers
- Async updates in team chat
- Ask for help if blocked - don't wait!

**Day 2 Deliverables (Each Member):**
- ✅ At least 1-2 tasks completed
- ✅ Code committed and pushed
- ✅ Self-tested (no obvious bugs)

---

### **Day 3: Complete Level 1 & Integration** (L1 Finalization Day)

#### Morning Standup (15 mins)
- Each member shares: What's done, what's remaining, any blockers
- Team Lead coordinates merge sequence
- Set goal: ALL L1 work done by EOD

#### Morning/Afternoon Sessions (6-7 hours)
**Each Member: Finish YOUR Assigned Tasks**

- [ ] Complete any remaining bugs/enhancements from Day 2
- [ ] Self-test thoroughly (manual testing)
- [ ] Write clear PR description
- [ ] Push final commits
- [ ] Mark PR as "Ready for Review"

#### Afternoon: Code Review & Merging (2-3 hours)

**All Members:**
- [ ] Review each other's PRs (at least 2 PRs per person)
- [ ] Check for code quality, test coverage, clear commits
- [ ] Approve or request changes

**Team Lead: Sequential Merging**
- [ ] Merge in sequence to avoid conflicts:
  1. Member 2 (UI components)
  2. Member 4 (KB search)
  3. Member 3 (Comments/AI)
  4. Member 1 (Auth/Assignment)
  5. Member 5 (Filtering - last)
- [ ] Resolve any small conflicts that arise
- [ ] Test integration after each merge

#### End of Day 3: Validation (1-2 hours)

**All Team Members:**
- [ ] Pull latest `feature-l1-changes` branch
- [ ] Run full system: `docker-compose up --build`
- [ ] Integration testing of all Level 1 features together
- [ ] Test user journeys: Regular user + Agent workflows
- [ ] Document any critical bugs found

**Team Lead:**
- [ ] Tag the branch: `git tag level-1-complete`
- [ ] Push tag: `git push myteam level-1-complete`
- [ ] Compare with reference: `git fetch revature level-1-complete`
- [ ] Create comparison document (what matches, what differs, why)

**Day 3 Deliverables:**
- ✅ ALL Level 1 bugs fixed and merged to `feature-l1-changes`
- ✅ ALL Level 1 enhancements completed and merged to `feature-l1-changes`
- ✅ System works end-to-end for Level 1 scope
- ✅ `level-1-complete` tag created and pushed
- ✅ Validation against Revature's `level-1-complete` reference done
- ✅ Ready to start Level 2 on Day 4

---

================================================================================
## 🚀 LEVEL 2 IMPLEMENTATION (Days 4-5)
================================================================================

### **Day 4: Level 2 Advanced Bugs & Improvements** (L2 Development Day 1)

**Base Branch:** `feature-l1-changes` (contains all Level 1 work)  
**Integration Branch:** `feature-l2-changes` (created by Team Lead)  
**Approach:** Leverage Cursor IDE AI features (Composer, Chat, Inline suggestions)  
**Branch Convention:** `bug-l2-[name]-[member-name]` or `improvement-l2-[name]-[member-name]`

#### Morning Standup & L2 Planning (30 mins)
- [ ] Celebrate Level 1 completion!
- [ ] Team Lead creates `feature-l2-changes` branch from `feature-l1-changes`
- [ ] All members pull latest `feature-l1-changes` branch
- [ ] Review Level 2 requirements documentation
- [ ] Confirm Level 2 task assignments (below)
- [ ] Discuss AI assistance strategies in Cursor IDE
  - Use **Cursor Chat** for complex analysis
  - Use **"Explain Code"** for understanding
  - Use **"Fix with AI"** for suggestions
  - Always validate AI suggestions!

---

### **🎯 LEVEL 2 INDEPENDENT TASK ALLOCATION**

Each member owns specific L2 tasks with minimal file overlap:

---

#### **Member 1: Team Lead (Race Conditions & State Management)**

**Branch:** `bug-l2-race-condition-member1`

**Tasks:**
- [ ] 🐛 **Bug L2-1:** Race Condition in Async Ticket Updates
  - **Files:** `backend/src/services/ticket_service.py`, `backend/src/models/ticket.py`
  - **Issue:** Concurrent ticket updates causing data inconsistency
  - **Tasks:**
    - Use Cursor to analyze async patterns
    - Implement optimistic locking or transactions
    - Test with concurrent requests (10+ simultaneous updates)
    - Add proper error handling
  - **Priority:** Critical

- [ ] ✨ **Improvement L2-1:** Better State Management (Frontend)
  - **Files:** `frontend/src/contexts/TicketContext.tsx`, `frontend/src/hooks/useTickets.ts`
  - **Tasks:**
    - Refactor complex state logic with AI suggestions
    - Implement proper context structure
    - Add state persistence where needed
    - Optimize re-renders
  - **Priority:** Medium

**Why No Conflicts:** Backend concurrency is isolated; frontend state management in dedicated context files

**Merge Order:** #3 or #4

---

#### **Member 2: Frontend Lead (Error Handling & UI Loading)**

**Branch:** `improvement-l2-error-ui-member2`

**Tasks:**
- [ ] ✨ **Improvement L2-2:** Advanced Error Handling & User Feedback
  - **Files:**
    - `frontend/src/components/ErrorBoundary.tsx` (new)
    - `frontend/src/lib/api/errorHandler.ts` (new)
    - `frontend/src/components/Toast.tsx` (new)
  - **Tasks:**
    - Implement global error boundary (React)
    - Add toast notifications for user actions
    - Improve error messages (user-friendly)
    - Add retry logic for failed requests
  - **Priority:** High

- [ ] ✨ **Improvement L2-3:** Improved UI Responsiveness & Loading States
  - **Files:**
    - `frontend/src/components/SkeletonLoader.tsx` (new)
    - Various page components for loading states
  - **Tasks:**
    - Add skeleton loaders for all async operations
    - Implement optimistic UI updates
    - Add loading indicators for buttons
    - Test on various screen sizes
  - **Priority:** Medium

**Why No Conflicts:** All NEW frontend components for error handling and loading

**Merge Order:** #1 (First - no dependencies)

---

#### **Member 3: Backend Lead (Performance & Database Optimization)**

**Branch:** `bug-l2-performance-member3`

**Tasks:**
- [ ] 🐛 **Bug L2-2:** Performance Bottleneck in Ticket Listing
  - **Files:**
    - `backend/src/services/ticket_service.py` (query optimization)
    - `backend/src/models/ticket.py` (add indexes)
  - **Issue:** Slow ticket list loading with large datasets (100+ tickets)
  - **Tasks:**
    - Use Cursor AI to analyze slow queries
    - Implement pagination improvements
    - Add MongoDB indexes
    - Optimize N+1 query problems
    - Benchmark: before/after performance
  - **Priority:** Critical

- [ ] ✨ **Improvement L2-4:** Optimized Database Queries
  - **Files:** `backend/src/services/` (various service files)
  - **Tasks:**
    - Implement MongoDB aggregation pipelines
    - Add proper indexing strategy
    - Use projection to limit returned fields
    - Document query optimizations
  - **Priority:** High

**Why No Conflicts:** Backend performance work isolated to service layer

**Merge Order:** #5 (After Member 1 ticket_service changes)

---

#### **Member 4: Full-Stack (Caching & Advanced Search)**

**Branch:** `bug-l2-caching-search-member4`

**Tasks:**
- [ ] 🐛 **Bug L2-3:** Caching Mismatch Issues
  - **Files:**
    - `frontend/src/lib/cache/cacheManager.ts` (new)
    - React Query configurations
  - **Issue:** Stale data showing after updates due to improper cache invalidation
  - **Tasks:**
    - Use Cursor to trace cache usage patterns
    - Implement proper cache refresh strategy
    - Test cache behavior across scenarios
    - Add cache debugging tools
  - **Priority:** High

- [ ] ✨ **Improvement L2-5:** Enhanced Search with Advanced Filters
  - **Files:**
    - `frontend/src/app/features/articles/components/AdvancedSearch.tsx`
    - `backend/src/services/article_service.py` (advanced queries)
  - **Tasks:**
    - Add date range filtering
    - Implement fuzzy search (backend)
    - Add search history/suggestions (frontend)
    - Improve search performance
  - **Priority:** Medium

**Why No Conflicts:** Caching is NEW system; search builds on Member 4's L1 KB work

**Merge Order:** #2 (after Member 2)

---

#### **Member 5: Backend-Heavy (Advanced AI Features)**

**Branch:** `improvement-l2-ai-features-member5`

**Tasks:**
- [ ] ✨ **Improvement L2-6:** Advanced AI Features Integration
  - **Files:**
    - `backend/src/langchain_app/chains/category_recommendation.py` (new)
    - `backend/src/langchain_app/chains/smart_reply.py` (new)
    - `backend/src/services/ai_service.py` (enhance existing)
  - **Tasks:**
    - Enhance AI summary with more context
    - Add AI-suggested category/priority recommendations
    - Implement smart reply suggestions for agents
    - Add AI-powered ticket routing logic
    - Test AI features thoroughly
  - **Priority:** Medium

**Why No Conflicts:** AI features build on L1 AI work, no overlap with others

**Merge Order:** #6 (Can work independently, merge anytime)

---

### **🔄 Merge Sequence (Day 4-5):**

1. **Member 2** → `feature-l2-changes` (Error handling, UI loading - no dependencies)
2. **Member 4** → `feature-l2-changes` (Caching, search - independent)
3. **Member 1** → `feature-l2-changes` (Race conditions - ticket_service changes)
4. **Member 3** → `feature-l2-changes` (Performance optimization - after Member 1)
5. **Member 5** → `feature-l2-changes` (AI features - independent, anytime)

---

**Day 4 Deliverables (Each Member):**
- ✅ At least 1 major L2 task completed
- ✅ Code using AI assistance documented
- ✅ Self-tested and pushed
- ✅ PR created for review

---

### **Day 5: Complete Level 2 & Validation** (L2 Finalization Day)

#### Morning Standup (15 mins)
- Each member shares L2 progress
- Identify what's remaining to complete
- Coordinate merge sequence
- Set goal: ALL L2 work done by afternoon

#### Morning/Midday Sessions (4-5 hours)
**Each Member: Finish YOUR Assigned L2 Tasks**

- [ ] Complete any remaining L2 bugs/improvements from Day 4
- [ ] Self-test thoroughly with Cursor AI assistance
- [ ] Document how you used AI (what worked, what didn't)
- [ ] Write clear PR descriptions
- [ ] Push final commits
- [ ] Mark PR as "Ready for Review"

#### Afternoon: Code Review & Merging (2-3 hours)

**All Members:**
- [ ] Review each other's L2 PRs (focus on AI-generated code quality)
- [ ] Check for performance improvements, error handling
- [ ] Approve or request changes

**Team Lead: Sequential Merging**
- [ ] Merge L2 PRs in sequence:
  1. Member 2 (Error handling, loading states)
  2. Member 4 (Caching, advanced search)
  3. Member 1 (Race conditions, state management)
  4. Member 3 (Performance optimizations)
  5. Member 5 (AI features)
- [ ] Resolve any conflicts
- [ ] Test after each merge

#### End of Day 5: Level 2 Validation & Testing (2-3 hours)

**All Team Members Together:**

**Integration Testing:**
- [ ] Pull latest `feature-l2-changes` branch
- [ ] Run full system: `docker-compose up --build`
- [ ] Test ALL features (L1 + L2) together

**Performance Testing:**
- [ ] Test ticket listing with 100+ tickets
- [ ] Measure page load times (document before/after)
- [ ] Test concurrent user scenarios (5 users simultaneously)
- [ ] Verify caching improvements work
- [ ] Document performance gains

**Comprehensive Feature Testing:**
- [ ] Test all Level 2 bug fixes thoroughly
- [ ] Test advanced error handling (trigger errors intentionally)
- [ ] Test improved search functionality
- [ ] Test new AI features
- [ ] Test UI loading states and responsiveness
- [ ] Cross-browser check (Chrome, Firefox, Edge)

**Team Lead: Validation & Tagging**
- [ ] Tag the branch: `git tag level-2-complete`
- [ ] Push branch and tag: 
  ```bash
  git push myteam feature-l2-changes
  git push myteam level-2-complete
  ```
- [ ] Compare with reference: `git fetch revature level-2-complete`
- [ ] Document comparison:
  - What matches Revature's `level-2-complete` reference?
  - What differs and why?
  - Any features we added beyond reference?
  - Any features we didn't implement?

**Bug Documentation:**
- [ ] Document any critical bugs found
- [ ] Create list of minor issues (if any)
- [ ] Plan quick fixes for Day 6 morning

**Code Quality Check:**
- [ ] Remove all console.logs, debug statements
- [ ] Verify consistent code formatting
- [ ] Check all error handling is in place
- [ ] Verify AI-generated code is well-documented

**Day 5 Deliverables:**
- ✅ ALL Level 2 bugs fixed and merged
- ✅ ALL Level 2 improvements completed and merged
- ✅ System tested end-to-end (L1 + L2)
- ✅ Performance benchmarks documented
- ✅ `level-2-complete` tag created
- ✅ Validation against reference branch done
- ✅ AI assistance effectiveness documented
- ✅ Ready for final integration on Day 6

---

### **Day 6: Final Integration, Testing & Presentation** (Delivery Day)

**Focus:** Complete integration of Level 1 & Level 2, final testing, documentation, and presentation

#### Morning Standup (15 mins)
- Level 1 & Level 2 completion status
- Critical bug fixes remaining
- Final integration strategy
- Presentation assignments

#### Morning Session (3-4 hours): Final Integration & Critical Fixes

**Final Integration:**
- [ ] Verify all L2 work is merged to `feature-l2-changes`
- [ ] Resolve any remaining merge conflicts carefully
- [ ] Full regression testing (ALL features L1 + L2)
- [ ] Verify Docker deployment works: `docker-compose up --build`
- [ ] Test complete system in Docker environment
- [ ] Merge `feature-l2-changes` to `main` for final delivery

**Critical Bug Fixes (If Any):**
- [ ] Fix any P0/P1 bugs found yesterday
- [ ] Quick fixes for UI/UX issues
- [ ] Address any broken integrations
- [ ] Verify all fixes don't introduce regressions

**Performance & Load Testing:**
- [ ] Test with realistic data volumes (100+ tickets, 50+ users)
- [ ] Measure page load times
- [ ] Test concurrent user scenarios (5-10 users)
- [ ] Verify database query performance
- [ ] Check memory and resource usage

#### Mid-Day Session (2 hours): Documentation & Deployment Prep

**Documentation Updates:**
- [ ] Update main README with all L1 + L2 features
- [ ] Document new API endpoints (if any)
- [ ] Create user guide for new features
- [ ] Document environment setup (step-by-step)
- [ ] List known issues/limitations
- [ ] Document AI assistance techniques used

**Deployment Package:**
- [ ] Deployment checklist
- [ ] Environment variables template (.env.example)
- [ ] Database setup instructions
- [ ] Docker deployment guide
- [ ] Rollback plan (if production deployment)

#### Afternoon Session (2-3 hours): Presentation Preparation

**Presentation Structure (40-50 minutes total):**

**Slide Deck Creation (20-25 slides):**

1. **Introduction** (Member 1 - Team Lead) - 5 mins
   - [ ] Project overview and objectives
   - [ ] Team structure and roles
   - [ ] Brownfield development approach
   - [ ] 6-day accelerated timeline

2. **Level 1: Foundation** (Members 2 & 3) - 10 mins
   - [ ] Bug fixes completed (with examples)
   - [ ] Essential enhancements implemented
   - [ ] Technical challenges and solutions
   - [ ] Demo: L1 features (AI summary, KB search, filtering)

3. **Level 2: Advanced Work** (Members 1 & 4) - 10 mins
   - [ ] Complex bug fixes (race conditions, caching, performance)
   - [ ] Moderate improvements (error handling, UI, state management)
   - [ ] AI-assisted development approach with Cursor
   - [ ] Performance improvements (before/after metrics)
   - [ ] Demo: L2 features (optimizations, advanced error handling)

4. **Testing & Quality** (Member 5) - 5 mins
   - [ ] Testing strategy and coverage
   - [ ] Performance benchmarks
   - [ ] Quality metrics
   - [ ] Validation against reference branches

5. **Technical Deep Dive** (Member 3) - 7 mins
   - [ ] Architecture decisions
   - [ ] Key code changes (before/after)
   - [ ] AI integration enhancements
   - [ ] Database optimization techniques

6. **Lessons Learned & Q&A** (All Members) - 8 mins
   - [ ] Brownfield development insights
   - [ ] AI-assisted development effectiveness
   - [ ] Team collaboration lessons
   - [ ] Challenges overcome
   - [ ] Q&A preparation

**Live Demo Preparation:**
- [ ] Set up clean demo environment
- [ ] Seed database with realistic demo data
- [ ] Create demo user accounts (regular user + agent)
- [ ] Prepare demo script with specific user journeys:
  1. User creates ticket → AI summary → Agent response
  2. KB search with filters (show L1 feature)
  3. Ticket listing performance (show L2 optimization)
  4. Error handling examples (show L2 improvement)
- [ ] Test demo flow multiple times
- [ ] Record backup demo video (in case live demo fails)
- [ ] Prepare fallback screenshots

**Presentation Practice:**
- [ ] Full dry-run presentation (45 mins)
- [ ] Time each section strictly
- [ ] Practice transitions between speakers
- [ ] Test screen sharing and demo switching
- [ ] Get team feedback and refine
- [ ] Prepare answers to likely questions

#### Final Deliverables Package:
- [ ] **Source Code:** All branches (Level 1 & Level 2)
- [ ] **Documentation:**
  - Comprehensive README
  - API documentation
  - User guide
  - Setup/Deployment guide
- [ ] **Presentation Materials:**
  - Slide deck (PDF + PPT)
  - Demo video (backup)
  - Demo script
- [ ] **Project Artifacts:**
  - Level 1 vs Level 2 comparison document
  - Performance benchmarks
  - Lessons learned document
  - AI assistance effectiveness report

**Day 6 Deliverables:**
- ✅ Fully integrated system (L1 + L2)
- ✅ All critical bugs resolved
- ✅ Docker deployment validated
- ✅ Complete documentation package
- ✅ Professional presentation ready
- ✅ Live demo tested and backup created
- ✅ Team ready for delivery and Q&A

---

## 🌳 Git Workflow & Branching Strategy

### **Spec-Compliant Branching Structure**

To maximize parallel work and minimize merge conflicts while following spec requirements:

```
base-version (starting point - from Revature/RevTickets)
    ↓
├── bug-l1-[feature]-[member-name]         (Level 1 - individual work)
├── enhancement-l1-[feature]-[member-name]
    ↓
feature-l1-changes (Level 1 team integration)
    ↓
level-1-complete (tag for validation)
    ↓
├── bug-l2-[feature]-[member-name]         (Level 2 - individual work)
├── improvement-l2-[feature]-[member-name]
    ↓
feature-l2-changes (Level 2 team integration)
    ↓
level-2-complete (tag for validation)
    ↓
main (final delivery after Day 6)
```

### **Key Principles:**

1. **Independent Work:** Each member owns specific bugs/enhancements with minimal file overlap
2. **Integration Branches:** `feature-l1-changes` for L1, `feature-l2-changes` for L2
3. **Sequential Merging:** Merge in order to avoid the one potential conflict area
4. **Validation Checkpoints:** Tag and compare with Revature's `level-1-complete` and `level-2-complete` reference branches

### **Workflow Steps:**

#### **Day 1: Setup**
```bash
# All members: Get the base code
git clone https://github.com/Revature/RevTickets.git
cd RevTickets
git checkout base-version

# Add your team repo as remote
git remote add myteam https://github.com/fly2safa/RevTickets.git

# Team Lead creates L1 integration branch
git checkout -b feature-l1-changes
git push myteam feature-l1-changes
```

#### **Day 2-3: Level 1 Development (Parallel Work)**
```bash
# Each member creates their own branch from base-version
git checkout base-version
git checkout -b bug-l1-[your-task]-[your-name]

# Work independently on your assigned tasks
# Commit frequently with clear messages
git add [your-files-only]
git commit -m "fix: [description]"

# Push to team repo
git push myteam bug-l1-[your-task]-[your-name]

# Create Pull Request to feature-l1-changes branch
# Team Lead reviews and merges
```

#### **End of Day 3: Level 1 Integration & Validation**
```bash
# Team Lead: Merge all L1 PRs to feature-l1-changes in sequence
git checkout feature-l1-changes

# Merge in order (to minimize conflicts)
git merge bug-l1-ui-components-member2
git merge bug-l1-kb-search-member4
git merge bug-l1-comments-ai-member3
git merge bug-l1-auth-token-member1
git merge enhancement-l1-filtering-member5

# Tag as level-1-complete
git tag level-1-complete
git push myteam feature-l1-changes
git push myteam level-1-complete

# Compare with reference
git remote add revature https://github.com/Revature/RevTickets.git
git fetch revature level-1-complete
# Review differences between your level-1-complete and revature/level-1-complete
```

#### **Day 4-5: Level 2 Development (Parallel Work)**
```bash
# All members start from completed Level 1
git checkout feature-l1-changes
git pull myteam feature-l1-changes

# Team Lead creates L2 integration branch
git checkout -b feature-l2-changes
git push myteam feature-l2-changes

# Each member creates L2 branch from L1 work
git checkout feature-l1-changes
git checkout -b bug-l2-[your-task]-[your-name]

# Work independently, commit, push
git push myteam bug-l2-[your-task]-[your-name]

# Create Pull Request to feature-l2-changes
```

#### **End of Day 5: Level 2 Integration & Validation**
```bash
# Team Lead: Merge all L2 PRs to feature-l2-changes in sequence
git checkout feature-l2-changes

# Merge in order
git merge improvement-l2-error-ui-member2
git merge bug-l2-caching-search-member4
git merge bug-l2-race-condition-member1
git merge bug-l2-performance-member3
git merge improvement-l2-ai-features-member5

# Tag as level-2-complete
git tag level-2-complete
git push myteam feature-l2-changes
git push myteam level-2-complete

# Compare with reference
git fetch revature level-2-complete
# Review differences between your level-2-complete and revature/level-2-complete
```

#### **Day 6: Final Delivery**
```bash
# After all testing and documentation
git checkout main
git merge feature-l2-changes
git push myteam main
```

---

## 🔧 Technical Setup Guide

### Initial Setup (Day 1 - All Members)

#### 1. Clone Repository
```bash
cd C:\Users\fly2s\Documents\ASU\MyAIcourse\MyProjects\MyRepoSandbox\brownfield
git clone https://github.com/Revature/RevTickets.git
cd RevTickets
```

#### 2. Checkout Base Branch
```bash
git checkout base-version
git pull origin base-version
```

#### 3. Start Development Environment
```bash
# Start all services
docker-compose up --build

# This will start:
# - MongoDB on port 27017
# - Backend API on port 8000
# - Frontend on port 3000
```

#### 4. Verify Installation
- Frontend: http://localhost:3000
- API Docs: http://localhost:8000/docs
- Test login with: john.doe@company.com / password123

#### 5. Explore Reference Branches
```bash
# List all branches
git branch -a

# Check out reference branches (read-only, for learning)
git checkout bug-l1-kb-search
git checkout enhancement-l1-ai-summary
git checkout level-1-complete

# Return to your working branch
git checkout base-version
```

---

## 📝 Commit Message Guidelines

### Commit Message Format

Use clear, conventional commit messages:

**Bug Fixes:**
```
fix: [clear description of what was fixed]

Examples:
fix: resolve KB search failing with special characters
fix: correct ticket status update API endpoint
fix: handle race condition in ticket updates
```

**Features/Enhancements:**
```
feat: [clear description of feature added]

Examples:
feat: add AI-powered ticket summary generation
feat: implement advanced ticket filtering
feat: add global error boundary for better UX
```

**Improvements:**
```
improvement: [description of improvement]

Examples:
improvement: optimize database queries for ticket listing
improvement: add skeleton loaders for better perceived performance
improvement: implement caching strategy for articles
```

**Other Types:**
```
docs: update API documentation for ticket endpoints
style: format code according to style guide
refactor: restructure comment service for maintainability
test: add unit tests for ticket creation
perf: improve query performance with indexes
```

### Commit Best Practices

✅ **Good Commits:**
- Clear, descriptive message
- One logical change per commit
- Include "why" in commit body if needed
- Reference issue/task numbers

❌ **Avoid:**
- "fixed stuff", "updates", "changes"
- Mixing multiple unrelated changes
- Huge commits with many files

---

## 📝 Level 1 - Detailed Task Breakdown

### Bugs to Fix (Level 1)

#### Bug 1: Knowledge Base Search Failures
**Priority:** High  
**Owner:** Frontend Lead (Member 2)  
**Branch:** `bug-l1-kb-search-fix`

**Description:**
KB search returns no results even when matching articles exist.

**Root Cause Analysis:**
- Check: Is the search query being sent correctly to backend?
- Check: Is the backend search logic using the right field?
- Check: Are there encoding issues with special characters?

**Files Likely Involved:**
- Frontend: `src/app/features/articles/` (search component)
- Backend: `src/services/article_service.py` (search function)

**Fix Strategy:**
1. Reproduce the bug by searching for known article titles
2. Add console.log/print statements to trace request
3. Verify MongoDB query syntax
4. Test with various search inputs

**Testing:**
- Search with exact title match
- Search with partial title
- Search with special characters
- Search with empty string

---

#### Bug 2: Authentication Token Expiration Issues
**Priority:** Critical  
**Owner:** Backend Lead (Member 3)

**Description:**
Users randomly logged out, token refresh not working properly.

**Root Cause Analysis:**
- Check: JWT expiration time configuration
- Check: Token refresh logic
- Check: Frontend token storage and refresh handling

**Files Likely Involved:**
- Backend: `src/utils/security.py` (JWT handling)
- Backend: `src/api/v1/routes/auth.py`
- Frontend: `src/contexts/AuthContext.tsx`

**Fix Strategy:**
1. Review JWT token generation logic
2. Check token expiration settings
3. Verify refresh token endpoint
4. Test frontend token refresh mechanism

---

#### Bug 3: Ticket Status Update UI Glitches
**Priority:** Medium  
**Owner:** Developer 4

**Description:**
Status dropdown doesn't update visually after selection.

**Root Cause Analysis:**
- Check: State update logic in React component
- Check: API response handling
- Check: Component re-rendering

**Files Likely Involved:**
- Frontend: `src/app/features/tickets/` (ticket detail/list components)

**Fix Strategy:**
1. Reproduce by changing ticket status
2. Check React state management
3. Verify API call completes successfully
4. Ensure proper state updates trigger re-render

---

#### Bug 4: Category Dropdown Not Populating
**Priority:** High  
**Owner:** Frontend Lead (Member 2)

**Description:**
Category dropdown is empty on ticket creation form.

**Root Cause Analysis:**
- Check: API call to fetch categories
- Check: Categories endpoint availability
- Check: Data transformation in frontend
- Check: Component mounting lifecycle

**Files Likely Involved:**
- Frontend: `src/app/features/tickets/` (creation form)
- Frontend: `src/lib/api/categories.ts`

---

#### Bug 5: Comment Posting Failures
**Priority:** High  
**Owner:** Developer 5

**Description:**
Comments fail to post with vague error messages.

**Root Cause Analysis:**
- Check: Request payload validation
- Check: Backend schema validation (Pydantic)
- Check: Database write permissions
- Check: Required fields missing

**Files Likely Involved:**
- Backend: `src/api/v1/routes/comments.py`
- Backend: `src/services/comment_service.py`
- Backend: `src/schemas/comment.py`

---

### Enhancements to Implement (Level 1)

#### Enhancement 1: AI Ticket Summary Generation
**Priority:** High  
**Owner:** Backend Lead (Member 3) + Developer 5  
**Branch:** `enhancement-l1-ai-summary`

**Requirements:**
- Generate intelligent summaries of tickets using LangChain
- Summary should include: main issue, key points, suggested category
- Add "Generate Summary" button on ticket detail page
- Display summary in a dedicated section
- Handle AI API failures gracefully

**Implementation Plan:**

**Backend Tasks:**
1. Create summary generation chain in `src/langchain_app/chains/`
2. Add summary service method in `src/services/ai_service.py`
3. Create API endpoint: `POST /api/v1/tickets/{ticket_id}/summary`
4. Implement error handling and fallbacks
5. Add rate limiting (e.g., 10 summaries per user per hour)

**Frontend Tasks:**
1. Add "Generate Summary" button in ticket detail page
2. Create summary display component
3. Add loading state during generation
4. Handle and display errors
5. Store summary in ticket state

**Files to Create/Modify:**
- Backend:
  - `src/langchain_app/chains/summary_chain.py` (new)
  - `src/services/ai_service.py` (modify)
  - `src/api/v1/routes/tickets.py` (modify - add endpoint)
  - `src/schemas/summary.py` (modify/verify)
  
- Frontend:
  - `src/app/features/tickets/components/TicketSummary.tsx` (new)
  - `src/app/features/tickets/[id]/page.tsx` (modify)
  - `src/lib/api/tickets.ts` (modify - add summary API call)

**Testing Checklist:**
- [ ] Summary generates for simple tickets
- [ ] Summary generates for complex, long tickets
- [ ] Error handling works when AI API fails
- [ ] Rate limiting prevents abuse
- [ ] Summary displays correctly in UI
- [ ] Loading state shows during generation

---

#### Enhancement 2: Knowledge Base Title Search
**Priority:** Medium  
**Owner:** Frontend Lead (Member 2) + Backend Lead (Member 3)  
**Branch:** `enhancement-l1-kb-search`

**Requirements:**
- Add search functionality in Knowledge Base page
- Search by article titles (case-insensitive)
- Display search results with highlighting
- Show "No results" message when appropriate
- Clear search functionality

**Implementation Plan:**

**Backend Tasks:**
1. Add text search capability to article service
2. Create/modify endpoint: `GET /api/v1/articles/search?q={query}`
3. Implement MongoDB text search or regex search
4. Return relevant results with ranking

**Frontend Tasks:**
1. Add search input component to KB page
2. Implement debounced search (wait 300ms after typing)
3. Display search results
4. Highlight matching text in results
5. Add clear search button

**Files to Modify:**
- Backend:
  - `src/services/article_service.py`
  - `src/api/v1/routes/articles.py`
  
- Frontend:
  - `src/app/features/articles/page.tsx`
  - `src/app/features/articles/components/ArticleSearch.tsx` (new)
  - `src/lib/api/articles.ts`

**Testing Checklist:**
- [ ] Search returns relevant results
- [ ] Search is case-insensitive
- [ ] Special characters handled properly
- [ ] Empty search shows all articles
- [ ] Clear button resets search
- [ ] Debouncing prevents excessive API calls

---

#### Enhancement 3: Improved Ticket Filtering
**Priority:** Medium  
**Owner:** Developer 4 + Team Lead (Member 1)  
**Branch:** `enhancement-l1-ticket-filter`

**Requirements:**
- Multi-select filters for: Status, Priority, Category, Assigned Agent
- Filter combinations work together (AND logic)
- "Clear All Filters" button
- Filter state persists during session
- Show active filter count

**Implementation Plan:**

**Backend Tasks:**
1. Ensure ticket list endpoint supports multiple query parameters
2. Add filtering logic to ticket service
3. Test query combinations

**Frontend Tasks:**
1. Create filter component with multiple dropdowns
2. Implement filter state management
3. Add "Clear Filters" functionality
4. Show active filter badges
5. Apply filters to ticket list API call
6. Update URL params with filters (optional)

**Files to Modify:**
- Backend:
  - `src/services/ticket_service.py` (verify filtering logic)
  
- Frontend:
  - `src/app/features/tickets/page.tsx`
  - `src/app/features/tickets/components/TicketFilters.tsx` (new)
  - `src/lib/api/tickets.ts`

**Testing Checklist:**
- [ ] Single filter works correctly
- [ ] Multiple filters work together
- [ ] Clear all resets filters
- [ ] Filter state persists during navigation
- [ ] No results message shows when appropriate
- [ ] Filter combinations are performant

---

#### Enhancement 4: User Dashboard Improvements
**Priority:** Low  
**Owner:** Frontend Lead (Member 2) + Developer 4  
**Branch:** `enhancement-l1-dashboard`

**Requirements:**
- Add statistics widgets (total tickets, open, closed, pending)
- Recent activity feed (last 5 tickets updated)
- Quick action buttons (Create Ticket, View KB, etc.)
- Role-based widgets (agents see different data)
- Performance metrics for agents

**Implementation Plan:**

**Backend Tasks:**
1. Create dashboard statistics endpoint
2. Implement efficient queries for stats
3. Add recent activity endpoint

**Frontend Tasks:**
1. Create dashboard page layout
2. Add statistics cards/widgets
3. Implement recent activity feed
4. Add quick action buttons
5. Implement role-based rendering

**Files to Create/Modify:**
- Backend:
  - `src/api/v1/routes/dashboard.py` (new)
  - `src/services/dashboard_service.py` (new)
  
- Frontend:
  - `src/app/dashboard/page.tsx` (modify/create)
  - `src/app/features/dashboard/components/` (new components)

---

#### Enhancement 5: Enhanced Comment System
**Priority:** Medium  
**Owner:** Backend Lead (Member 3) + Developer 5  
**Branch:** `enhancement-l1-comments`

**Requirements:**
- Rich text support for comments (bold, italic, lists)
- Edit comment functionality (within 5 minutes of posting)
- Delete comment (soft delete)
- Comment timestamps with relative time ("2 hours ago")
- Agent badge on agent comments

**Implementation Plan:**

**Backend Tasks:**
1. Add edit endpoint: `PUT /api/v1/comments/{comment_id}`
2. Add delete endpoint: `DELETE /api/v1/comments/{comment_id}` (soft delete)
3. Add validation: only author can edit/delete
4. Add time window check for editing (5 minutes)

**Frontend Tasks:**
1. Integrate rich text editor (TipTap or similar)
2. Add edit/delete buttons on own comments
3. Implement edit mode UI
4. Add confirmation dialog for delete
5. Display timestamps with relative time

---

#### Enhancement 6: Ticket Assignment Workflow
**Priority:** Medium  
**Owner:** Team Lead (Member 1) + Developer 5  
**Branch:** `enhancement-l1-assignment`

**Requirements:**
- Agents can assign tickets to themselves or other agents
- Show assigned agent on ticket list and detail
- Assignment history tracking
- Notifications for assignment (future: email/push)
- Unassign functionality

**Implementation Plan:**

**Backend Tasks:**
1. Add assignment field to ticket model (if not exists)
2. Create assignment endpoint: `POST /api/v1/tickets/{ticket_id}/assign`
3. Add validation: only agents can assign
4. Track assignment history

**Frontend Tasks:**
1. Add agent dropdown in ticket detail (for agents only)
2. Show assigned agent badge
3. Add assignment history section
4. Implement assignment API calls

---

## 🎯 Best Practices & Guidelines

### Brownfield Development Principles

#### 1. Minimal Change Approach
- **Only modify files directly related to the bug/feature**
- Don't refactor unrelated code
- Don't change working features
- Document why each file was changed

#### 2. Understand Before Changing
- Read the existing code thoroughly
- Trace the data flow
- Check related components
- Review similar implementations in codebase

#### 3. Test Thoroughly
- Test the specific fix/feature
- Test related functionality (regression testing)
- Test edge cases
- Test with different user roles

#### 4. Document Your Changes
- Clear commit messages
- Add code comments for complex logic
- Update README if adding new features
- Document known limitations

### Code Quality Standards

#### Frontend (TypeScript/React)
```typescript
// ✅ Good: Clear component with proper typing
interface TicketCardProps {
  ticket: Ticket;
  onUpdate: (ticket: Ticket) => void;
}

export const TicketCard: React.FC<TicketCardProps> = ({ ticket, onUpdate }) => {
  // Component logic
};

// ❌ Bad: No types, unclear props
export const TicketCard = ({ ticket, onUpdate }) => {
  // Component logic
};
```

#### Backend (Python/FastAPI)
```python
# ✅ Good: Clear service method with error handling
async def create_ticket(self, ticket_data: TicketCreate) -> Ticket:
    """
    Create a new support ticket.
    
    Args:
        ticket_data: Ticket creation data
        
    Returns:
        Created ticket object
        
    Raises:
        ValueError: If validation fails
    """
    try:
        ticket = Ticket(**ticket_data.dict())
        await ticket.insert()
        return ticket
    except Exception as e:
        logger.error(f"Ticket creation failed: {e}")
        raise

# ❌ Bad: No error handling, no documentation
async def create_ticket(self, ticket_data):
    ticket = Ticket(**ticket_data.dict())
    await ticket.insert()
    return ticket
```

### Git Commit Best Practices

**Good Commits:**
```bash
fix: resolve KB search returning empty results for partial matches

- Updated search query to use regex for partial matching
- Added case-insensitive search option
- Fixed encoding issues with special characters
- Added unit tests for search functionality

Fixes #42
```

**Bad Commits:**
```bash
fixed stuff
updated files
changes
```

### Code Review Checklist

**For Reviewers:**
- [ ] Does the code solve the stated problem?
- [ ] Are only necessary files modified?
- [ ] Is the code readable and maintainable?
- [ ] Are there appropriate error handling?
- [ ] Are edge cases considered?
- [ ] Is there proper testing?
- [ ] Does it follow existing code patterns?
- [ ] Are there any security concerns?

**For Authors:**
- [ ] I tested this locally
- [ ] I followed the style guide
- [ ] I added/updated documentation
- [ ] I handled errors appropriately
- [ ] I considered edge cases
- [ ] I didn't break existing functionality

---

## 🚨 Common Pitfalls & How to Avoid Them

### Pitfall 1: Over-Engineering
**Problem:** Adding unnecessary features or complex solutions.  
**Solution:** Stick to requirements. If not specified, don't add it.

### Pitfall 2: Breaking Existing Features
**Problem:** Fixing one bug introduces new bugs.  
**Solution:** Always run full application after changes. Test related features.

### Pitfall 3: Poor Communication
**Problem:** Team members working on conflicting changes.  
**Solution:** Daily standups, clear task assignments, regular check-ins.

### Pitfall 4: Ignoring Reference Branches
**Problem:** Reinventing the wheel or missing the intended solution.  
**Solution:** Review `bug-l1-*` and `enhancement-l1-*` branches when stuck.

### Pitfall 5: Merge Conflicts
**Problem:** Multiple people editing same files.  
**Solution:** 
- Pull from base frequently
- Communicate who's working on what
- Merge often, don't let branches diverge

### Pitfall 6: Not Testing with Different Roles
**Problem:** Feature works for agents but breaks for regular users.  
**Solution:** Test with all user roles specified in project.

---

## 📞 Daily Standup Template

**Time:** 15 minutes (maximum)  
**Format:** Each member answers 3 questions

### Questions:
1. **What did I complete yesterday?**
   - List specific tasks/PRs completed
   
2. **What am I working on today?**
   - List specific tasks planned
   
3. **Are there any blockers?**
   - Technical issues
   - Waiting on someone else
   - Unclear requirements

### Team Lead Responsibilities:
- Keep standup on time
- Note blockers and help resolve
- Identify dependencies
- Adjust plan if needed

---

## 📊 Progress Tracking

### Daily Tracking Metrics

**Track in Project Board:**
- [ ] Number of bugs fixed vs. total
- [ ] Number of enhancements completed vs. total
- [ ] Number of open PRs
- [ ] Number of blockers
- [ ] Test coverage status

### Project Board Columns:
1. **Backlog** - Not started
2. **In Progress** - Currently being worked on
3. **In Review** - PR submitted, waiting for review
4. **Testing** - Merged, being tested
5. **Done** - Tested and validated

### Definition of Done:
A task is "Done" when:
- [ ] Code is written and works locally
- [ ] Code is reviewed and approved
- [ ] Code is merged to integration branch
- [ ] Feature/fix is tested manually
- [ ] No regressions introduced
- [ ] Documentation is updated

---

## 🎓 Learning Objectives

By completing this project, team members will:

### Technical Skills:
- ✅ Work with existing codebases (brownfield development)
- ✅ Fix bugs systematically using debugging techniques
- ✅ Implement features without over-engineering
- ✅ Use FastAPI and Next.js in production-like setting
- ✅ Work with MongoDB and ODM (Beanie)
- ✅ Integrate AI features (LangChain)
- ✅ Use Docker for development

### Soft Skills:
- ✅ Team collaboration and communication
- ✅ Code review practices
- ✅ Git workflow in team environment
- ✅ Task estimation and time management
- ✅ Technical documentation
- ✅ Presentation and demo skills

### Professional Skills:
- ✅ Following established patterns and conventions
- ✅ Minimal change approach (important for brownfield)
- ✅ Systematic testing methodology
- ✅ Working with reference implementations
- ✅ Balancing speed vs. quality

---

## 📚 Additional Resources

### Documentation:
- **Next.js Docs:** https://nextjs.org/docs
- **FastAPI Docs:** https://fastapi.tiangolo.com/
- **MongoDB Docs:** https://docs.mongodb.com/
- **LangChain Docs:** https://python.langchain.com/docs/
- **Beanie ODM:** https://beanie-odm.dev/

### Project-Specific:
- **Project Wiki:** https://github.com/Revature/RevTickets/wiki
- **Enhancements & Bugs:** https://github.com/Revature/RevTickets/wiki/Enhancements-&-Bugs

### Tools:
- **Cursor IDE:** Use Cursor Chat to explore codebase
- **Postman/Thunder Client:** For API testing
- **MongoDB Compass:** For database inspection

---

## 🎉 Success Criteria

The project is successful when:

### Functionality (40%):
- ✅ All Level 1 bugs are fixed
- ✅ All Level 1 enhancements are implemented
- ✅ System works end-to-end without errors
- ✅ All features tested and validated

### Code Quality (30%):
- ✅ Code follows existing patterns
- ✅ Minimal and focused changes
- ✅ Proper error handling
- ✅ Clean commit history
- ✅ Documentation updated

### Team Process (20%):
- ✅ Good communication and collaboration
- ✅ Regular standups and check-ins
- ✅ Effective code reviews
- ✅ Task tracking and updates

### Presentation (10%):
- ✅ Clear demonstration of features
- ✅ Good explanation of approach
- ✅ Lessons learned documented
- ✅ Professional delivery

---

## 📝 Appendix

### Demo User Accounts

**Regular Users:**
- Email: john.doe@company.com | Password: password123
- Email: jane.smith@company.com | Password: password123
- Email: mike.johnson@company.com | Password: password123

**Agents (Full Access):**
- Email: sarah.wilson@company.com | Password: password123
- Email: david.brown@company.com | Password: password123
- Email: lisa.davis@company.com | Password: password123

### URLs:
- **Frontend:** http://localhost:3000
- **Backend API Docs:** http://localhost:8000/docs
- **MongoDB:** mongodb://localhost:27017

### Project Structure Reference:
```
RevTickets/
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── features/
│   │   │   │   ├── tickets/
│   │   │   │   ├── categories/
│   │   │   │   └── articles/
│   │   │   └── shared/
│   │   │       ├── components/
│   │   │       ├── hooks/
│   │   │       └── types/
│   │   ├── contexts/
│   │   ├── lib/
│   │   │   ├── api/
│   │   │   └── utils/
│   │   └── constants/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── api/
│   │   │   └── v1/
│   │   │       └── routes/
│   │   ├── services/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── langchain_app/
│   │   │   ├── chains/
│   │   │   └── tools/
│   │   ├── core/
│   │   ├── db/
│   │   └── utils/
│   └── requirements.txt
│
├── docker-compose.yml
└── README.md
```

---

## 🤝 Team Communication Template

### Slack/Discord Channel Structure:
- **#general** - General team discussion
- **#standup** - Daily standup posts
- **#bugs** - Bug reports and discussions
- **#code-review** - PR reviews and feedback
- **#questions** - Technical questions and help
- **#resources** - Useful links and documentation

### Communication Best Practices:
1. **Be Responsive:** Check messages at least 3x per day
2. **Be Clear:** Provide context and details
3. **Be Helpful:** Share solutions and learnings
4. **Be Professional:** Respectful and constructive
5. **Be Proactive:** Ask questions early, don't wait

---

---

## 📊 Quick Reference: Task Allocation Matrix

### **Level 1 Task Ownership (Days 2-3)**

| Member | Branch | Bugs | Enhancements | Files (Primary) | Conflicts? |
|--------|--------|------|--------------|-----------------|------------|
| **Member 1** | `bug-l1-auth-token-member1` | Auth token expiration | Ticket assignment (backend) | `security.py`, `auth.py`, `ticket_service.py` | ⚠️ ticket_service (do first) |
| **Member 2** | `bug-l1-ui-components-member2` | Status UI, Category dropdown | User dashboard | `TicketStatusDropdown.tsx`, `CategoryDropdown.tsx`, `dashboard/` | ✅ None |
| **Member 3** | `bug-l1-comments-ai-member3` | Comment posting failures | AI summary, Comment edit/delete | `comments.py`, `comment_service.py`, `ai_service.py`, `langchain_app/` | ✅ None |
| **Member 4** | `bug-l1-kb-search-member4` | KB search failures | KB title search, Comment frontend | `ArticleSearch.tsx`, `article_service.py`, `CommentEditor.tsx` | ✅ None |
| **Member 5** | `enhancement-l1-filtering-member5` | - | Ticket filtering | `TicketFilters.tsx`, `ticket_service.py` | ⚠️ ticket_service (do after M1) |

**Merge Order:** Member 2 → Member 4 → Member 3 → Member 1 → Member 5

---

### **Level 2 Task Ownership (Days 4-5)**

| Member | Branch | Bugs | Improvements | Files (Primary) | Conflicts? |
|--------|--------|------|--------------|-----------------|------------|
| **Member 1** | `bug-l2-race-condition-member1` | Race conditions | State management | `ticket_service.py`, `TicketContext.tsx` | ⚠️ ticket_service (do before M3) |
| **Member 2** | `improvement-l2-error-ui-member2` | - | Error handling, Loading states | `ErrorBoundary.tsx`, `Toast.tsx`, `SkeletonLoader.tsx` (all new) | ✅ None |
| **Member 3** | `bug-l2-performance-member3` | Performance bottlenecks | DB query optimization | `ticket_service.py`, `ticket.py`, service files | ⚠️ After Member 1 |
| **Member 4** | `bug-l2-caching-search-member4` | Caching mismatches | Advanced search | `cacheManager.ts` (new), `AdvancedSearch.tsx`, `article_service.py` | ✅ None |
| **Member 5** | `improvement-l2-ai-features-member5` | - | Advanced AI features | `category_recommendation.py` (new), `smart_reply.py` (new), `ai_service.py` | ✅ None |

**Merge Order:** Member 2 → Member 4 → Member 1 → Member 3 → Member 5 (anytime)

---

## 🎯 Success Metrics

### **Level 1 Completion Criteria:**
- ✅ All 5 bugs fixed (auth, UI, comments, KB search, status)
- ✅ All 7 enhancements implemented (AI summary, KB search, filtering, dashboard, comment system, assignment)
- ✅ Zero critical bugs in integration testing
- ✅ All features validated against user workflows
- ✅ Compared with `level-1-complete` reference branch

### **Level 2 Completion Criteria:**
- ✅ All 3 complex bugs fixed (race conditions, caching, performance)
- ✅ All 6 improvements implemented (error handling, loading states, state management, DB optimization, search, AI features)
- ✅ Performance improvement measurable (50%+ faster ticket listing)
- ✅ AI assistance documented and effective
- ✅ Compared with `level-2-complete` reference branch

### **Final Delivery Criteria (Day 6):**
- ✅ Fully integrated system (L1 + L2)
- ✅ All tests passing
- ✅ Complete documentation
- ✅ Professional presentation ready
- ✅ Merged to `main` branch

---

**Document Version:** 2.0 (Updated for Independent Work Strategy)  
**Last Updated:** Project Planning Phase  
**Maintained By:** Team Lead (Member 1)

---

## Quick Reference Commands

```bash
# Start project
docker-compose up --build

# Stop project
docker-compose down

# Create L1 feature branch
git checkout base-version
git checkout -b bug-l1-your-feature-yourname

# Create L2 feature branch
git checkout feature-l1-changes
git checkout -b bug-l2-your-feature-yourname

# Check status
git status

# Commit changes
git add [specific-files]
git commit -m "fix: description"

# Push changes
git push myteam your-branch-name

# Pull latest integration branch
git pull myteam feature-l1-changes  # for L1 work
git pull myteam feature-l2-changes  # for L2 work

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Compare with reference branches
git fetch revature level-1-complete
git fetch revature level-2-complete
```

---

**Good luck, team! Remember: Focus on systematic, minimal changes. Test thoroughly. Communicate often. You've got this! 🚀**

