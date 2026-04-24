# 02/09/2026 - Introductions
1. Introductions of teammates
2. Presentation Overview
        - Mock presentation walkthrough
3. Team Roles
4. Project Vision
5. Problem Overview & Proposed Solution
6. Core Requirements & Functionality
7. Technology Stack & Database
8. Timeline & Sprints
9. Target Audience, Value, and Impact
10. Presentation Logistics

---
---
##
# 02/11/2026 - Project Kickoff Presentation Planning
1. Recap Week 0 / pre-kickoff activities
2. Project vision and problem overview
        - Review revisions of presentation slides
        - Assign presentation speaking roles
3. Run through presentation for wording, timing and flow
4. Core requirements & functionality
5. Technology stack & database considerations
6. Timeline & sprint planning
7. Agree on initial project scope and features
8. Discuss project workflow (daily check-ins, GitHub usage, sprints)

---
---
##
# 02/16/2026 - Getting Started
1. Discuss Presentation outcomes
2. GitHub Workflow Discussion - Assignment Experience
3. GitHub Branching Strategy
4. Google Doc Structure
5. GitHub Documentation / where and how
6. Clarification on Software Requirement Analysis assignment
7. Feature Planning Must Haves
8. Discuss each role and needs for next class to begin project
        - Front End
        - Back End
        - Architecture
        - Data / AI
        - QA
---
---
##
# 02/23/2026 - Front-End Progress Review, Backend Setup & SRS Work Session
## Role-Based Project Status Review
### Frontend Developer (Emily)
- What did you complete?
- What are you working on next?
- Any blockers?

### Backend Developer (Aaron)
- Completed?
- Next tasks?
- Blockers?

### Data/AI Team (Kameela, Zach)
- Progress on pricing model?
- Data cleaning status?

### Software Architect (Sarah)
- Architecture issues?
- Integration planning?

### QA (Tim, Zach)
- Bugs found?
- Testing coverage?

## Software Requirement Specification Review 
- Review the SRS forms to be submitted through Google docs
- Make changes as needed
- Load into Github (Carrie and Tim)
- Submit assignment according to directions (Carrie)

---
---
##
# 03/02/2026
## Technical Review
- Review shipping auto-calculation feature
- Review backend login logic
- Review updated architecture diagram
- Confirm SQL database structure
- Finalize API direction and endpoint alignment
- Confirm SRS submission status

## Role-Based Project Status Review
### Frontend Developer - Emily
- What was completed this week?
- What are you working on next?
- Are there any blockers?

### Backend Developer - Aaron
- What was completed?
- What are the next development tasks?
- Any blockers or integration issues?

### Data/AI Team - Kameela & Zach
- Progress on pricing model implementation
- Data cleaning and preparation status
- Any data dependency issues?

### Software Architect - Sarah
- Architecture updates or concerns
- Backend–frontend integration planning
- Any structural risks?

### QA - Tim & Zach
- Bugs identified
- Current testing coverage
- Areas needing additional validation

## Questions from Check-in
### Help needed from someone?  (Who / what)
- Tim to check in on how the dashboard looks
- Anyone who can help with GitHub
- Emily, can at the meeting for frontend integration check

### Questions, Comments or Concerns
- I'm slightly concerned for the state of our general project task list (backlog). We don't seem to really have a set task assignment other than reaching our general goal for the week?
- Should be able to have a complete diagram by the end of the week
- Backend foundations are solid

# Project Presentation 2 (03/31/26)

---
---
##
# 03/09/2026
## Technical Review
- Frontend–Backend Integration: Confirm API communication and UI connections
- Database Functionality: Verify account creation, login, and profile updates are correctly stored and retrieved
- External API Connection: Test resale platform data retrieval (e.g., eBay API)
- GitHub Status: Check branch integration, pending merges, and development environment setup
- Development Verification: Confirm system builds and runs without major errors

<img width="891" height="106" alt="image" src="https://github.com/user-attachments/assets/fe2cff90-8ddf-48e2-8ac3-951a996fd117" />

## Sprint 1 Requirement Verification (SRS Review)
### Functional Requirements
- FR1 – User Account Registration:
        - User can create an account
        - Data saved in database
        - Form validation working
- FR2 – User Login:
        - Login with credentials
        - Authentication verified
        - Database connection works
- FR4 – Connect External Resale Platforms:
        - API connection established
        - Data retrieval working
- FR5 – Unified Dashboard Display:
        - Dashboard loads user-specific data
        - Listings or resale information displayed
- FR11 – Sold Item Notification:
        - System identifies sold items
        - Notification/alert works
- FR12 – Manual Data Refresh:
        - User can refresh listing data manually
- FR14 – User Profile Update:
        - Users can edit and update account information

### Non-Functional Requirements
- NFR1 – Security:
        - Passwords securely stored (hashing if implemented)
        - Authentication checks functional
- NFR2 – Performance:
        - System loads quickly
        - Dashboard and login respond within acceptable time

## Role-Based Project Status Review
### Frontend – Emily
- Signup/login pages, dashboard UI, form validation
- Frontend-backend API integration
- Current blockers or needed support

### Backend – Aaron
- Authentication and account creation logic
- API endpoints implementation
- Database integration progress
- Backend testing results

### Data & Integration – Kameela and Zach
- External resale platform API connection (production keys, testing)
- Data collection, cleaning, and structuring
- Pricing/recommendation system planning

### Software Architecture – Sarah
- Updated architecture diagram
- System design alignment with SRS
- Identification of any architectural risks

### Quality Assurance – Tim and Zach
- Completed test cases and results
- Bug reports and validation of frontend, dashboard, and database functionality

## Questions, Comments, or Concerns
- Any incomplete Sprint 1 requirements
- Integration or technical blockers
- Demo risks or concerns
- Team feedback on development progress

## Additional Information and Tasks
- Assign remaining Sprint 1 development tasks
- Confirm GitHub task assignments and branch merges
- Plan final testing before Sprint 1 demo
- Confirm who will present each feature during the demo
- Review demo flow to ensure all requirements are demonstrated
- Confirm next meeting date and time

---
---
##
# 03/16/2026 - Sprint 1 tasks updates
## Technological Review
- Quick review of updates posted to the GitHub Wiki
- Confirm everyone has pulled the latest repository changes
- Brief updates from each team member on work completed since March 9

## Sprint 1 Requirement Status Check
### Review the remaining Sprint 1 functional requirements and confirm current status.
### Focus areas:
- FR1 - User Account Registration
        - Progress on validation and error handling
- FR2 - User Login
        - Verify frontend–backend connection
- FR4 - Connect External Resale Platforms
        - Where at
- FR5 - Unified Dashboard Display
        - Completed baseline
- FR7 - Pricing Recommendation
        - Where at
- FR12 - Manual Data Refresh
        - Check functionality and testing
- FR13 - Logout
        - Confirm frontend and backend behavior
- FR14 - User Profile Update
        - Completed
- FR15 - Report an Issue
        - Implemented (Google Form integration)
- NFR1 - Security
        - Where at
- NFR2 - Performance
        - Where at
- NFR4 - Usability
        - Where at

### Determine which requirements are:
- Completed/Closed
- In progress

## Frontend–Backend Integration
### Discuss and test system integration.
### Topics:
- Connecting React frontend to FastAPI backend
- Fixing URL mismatch in platform connection endpoint
- Testing login and registration using real API endpoints
- Ensuring token authentication works across the system

## eBay API Integration and Pricing Feature
### Progress update on marketplace data integration.
### Topics:
- Current status of eBay API connection
- Testing data retrieval from eBay listings
- Confirm example dataset items:
        - AirPods
        - Clothing item (jersey/shoes)
- Verify average price and profit calculation logic

## Database and Data Flow Review
### Confirm database structure supports current features.
### Topics:
- Verify stored fields:
        - Item name
        - Category
        - Listing price
        - Average price
        - Profit estimate
        - eBay listing links
- Test listing data flow from API → database → dashboard.

## Git Workflow Check
### Ensure the team is following the updated workflow.
### Topics:
- Review active feature branches
- Confirm use of pull requests
- Assign reviewers for pending PRs
- Merge approved updates into main branch

## System Testing
### Run basic tests of the integrated system.
### Test scenarios:
- Register a new user
- Log in to the system
- View dashboard listings
- Test listing sorting and image upload
- Test bug reporting form
- Verify logout functionality

## Architecture Diagram Update
### Update on the system architecture diagram, including:
- API key structure
- Platform interaction flow
- Buyer–platform–seller data flow
- Discuss where the diagram will be stored in the project documentation.

## Sprint 1 Presentation Preparation - waiting for information
### Discuss preparation for the March 31 Sprint Review.
### Topics:
- What features will be demonstrated
- Demo workflow
- Who will present each section
- Identify any missing functionality needed for demo

## Action Items and Next Steps
### Assign responsibilities for the upcoming week.
### Possible tasks:
- Finalize registration validation
- Complete API integration testing
- Fix endpoint URL mismatch
- Merge remaining pull requests
- Test pricing recommendation calculations

---
---
##
# 03/23/2026 - Sprint 1 tasks updates
## Technological Review
- Confirm GitHub repository is up to date (pull latest changes) 
- Quick team check-in: progress since March 16 
- Review any blockers or urgent issues 

## Sprint 1 Requirement Status Check
### Review and confirm status of remaining items:
- FR1 – Registration: validation & error handling progress 
- FR12 – Data Refresh: testing + caching approach 
- FR13 – Logout: token handling confirmation 
- NFR2 – Performance: status check 
        - Goal: Identify status

## Frontend–Backend Integration
- Status of React ↔ FastAPI connection 
- Fix endpoint/URL mismatches 
- Test login & registration via API 
- Verify authentication across system 

## eBay API & Pricing Feature
- eBay API connection progress 
- Test listing retrieval (AirPods, clothing items) 
- Verify: 
        - Average price calculations 
        - Profit estimation logic 

## Database & Data Flow Check
- Confirm required fields are stored correctly 
- Test full flow: API → database → dashboard 
- Ensure listing data displays correctly 

## Git Workflow Review
- Check active branches 
- Assign PR reviewers 
- Merge approved changes into main 

## System Testing
### Run key test scenarios:
- User registration & login 
- Dashboard functionality 
- Listing features (sorting, images) 
- Bug report form 
- Logout 

## Architecture Diagram Update
- Finalize system flow (API, data movement) 
- Decide where diagram will be stored 

## Sprint 1 Presentation Prep
- Confirm demo features 
- Outline demo flow 
- Identify any missing pieces 

## Action Items & Next Steps
### Assign tasks for the week:
- Finalize integration 
- Complete API testing 
- Fix endpoint issues 
- Merge PRs 
- Final system testing

---
---
##
# 03/30/2026 - Prototype Run and Recording
## Purpose
To finalize Sprint 1 tasks, ensure the prototype is fully functional (including performance), and record the project demonstration for submission.

## Agenda
### Sprint 1 Task Completion Check 
- Review status of remaining items: 
        - FR12 – Data Refresh 
        - Token integration for logout 
        - Backend-to-frontend connections 
- Confirm all requirements are completed or demo-ready 

### System Integration, Testing & Performance (NFR2) 
- Test full system functionality (frontend, backend, database) 
- Identify and fix any bugs or errors 
- Evaluate NFR2 – Performance: 
        - Dashboard load time 
        - System responsiveness 
        - Backend pricing recommendations connected to frontend 
- Verify all features meet demo expectations 

## eBay Integration Update 
- Confirm developer account setup and credentials 
- Test API functionality (sandbox or live) 
- Address any remaining issues 

## Prototype Final Review 
- Walk through full prototype as a team 
- Ensure all core features work smoothly 
- Make final adjustments before recording 

## Presentation Recording 
- Assign speaking roles 
- Record the demo presentation 
- Review recording for clarity and completeness 

## Submission Plan 
- Confirm submission requirements and deadline (March 30) 
- Carrie will do final upload 

## Expected Outcomes
- Fully functional prototype (including performance requirements) 
- Completed Sprint 1 requirements 
- Recorded and ready-to-submit presentation

---
---
##
# 04/06/2026 - Sprint 1 Finalization, Presentation Prep & Filming Agenda

## Purpose:
- Finalize Sprint 1 functionality, resolve integration issues, prepare for the live demo, and complete presentation recording.

## Opening
- Quick check-in on progress since last meeting 
- Confirm meeting goals and priorities 

## Sprint 1 Progress Review 
- Status updates: 
        - FR12 – eBay Integration 
        - NFR2 – Performance 
- Confirm what is complete vs. in progress 
- Identify blockers 

## eBay Integration & Frontend Fixes 
- “Connect to eBay” button implementation 
- OAuth flow fixes: 
        - Redirect issue (login - dashboard) 
- Frontend - backend connection status 
- Sandbox vs. production data discussion 

## Listings & Data Handling 
- Define eBay listing structure (price, image, size, metadata) 
- Plan for snapshot caching 
- Ensure compatibility with app data model 

## Technical Issues & Setup 
- FastAPI troubleshooting 
- Virtual environment + README improvements 
- Confirm all members can run: 
        - Frontend (React) 
        - Backend (FastAPI) 
- ngrok setup (if needed for demo) 

## Architecture Update 
- Progress on architecture diagram 
- Review: 
        - Adapter Pattern 
        - Factory Pattern 
- Confirm readiness for presentation 

## Final Feature Check 
- Confirm app works end-to-end: 
        - Login 
        - eBay connection (or workaround) 
        - Dashboard functionality 
- Decide: 
        - What WILL be shown 
        - What to skip if not ready 

## Demo Flow Walkthrough 
- Agreed Demo Flow:
        - Login 
        - Dashboard overview 
        - Connect to eBay (or explain if mocked) 
        - View listings/data 
        - Pricing recommendation (if available) 
        - Highlight key features 
- Keep flow simple and smooth

### Assign Speaking Roles 
- Speaker 1: Introduction + purpose 
- Speaker 2: Login + dashboard 
- Speaker 3: eBay integration 
- Speaker 4: Technical overview (architecture) 
- Speaker 5: Conclusion + future plans 

### Script Key Talking Points 
- Problem the app solves 
- Key features 
- Tech stack (React, FastAPI, APIs) 
- Design patterns (Adapter, Factory) 
- Challenges + solutions 

### Practice Run 
- Full timed run-through (goal: 10–13 min) 
- Check: 
        - Timing 
        - Transitions 
        - Clarity 
- Fix issues before recording

### Filming Setup 
- Decide: 
        - Recording platform (Zoom) 
        - Screen sharer 
- Close unnecessary apps/tabs 
- Ensure stable connection 
- Cameras on

### Record Presentation 
- Perform full live demo recording 
- Continue through minor mistakes 
- Restart only if major issues occur 

### Quick Review 
- Check recording: 
        - Audio clarity 
        - Screen visibility 
        - Overall flow 

## To-Do List Review & Task Assignment 
### High Priority:
- Add eBay connect button 
- Fix redirect issue 
- Complete frontend - backend integration 
- Connect pricing recommendation 
### Additional Tasks:
- Finalize architecture diagram 
- Improve setup documentation 
- Remove unsupported platforms 

## Sprint 2 Preview 
- Initial ideas (e.g., Facebook Marketplace) 
- Future improvements 

## Closing 
- Confirm deadlines 
- Set next meeting time 
- Final questions

---
---
##
# 04/13/2026 - Sprint 2, Class/Individual Assignment

## Purpose:
- Diagram questions
- Sprint 2
- Team Project | (Individual Assignment) | Assignment 3 Unit Testing | April 25
- Confirm priorities for Sprint 2
- Quick check-in on individual progress

## Sprint 1 Demo Follow-Up
- Status of demo video
- Was it recorded/edited successfully?
- Any issues with eBay demo or OAuth flow?
- Final adjustments (if needed)
- Submission readiness check

## Progress Updates
- Each member shares updates on assigned tasks:
- Password Reset feature
- Condition Suggestion Tool
- Depop developer setup (account + API keys)
- eBay listing integration progress
- README improvements
- Documentation/diagram updates

## Architectural Diagrams Discussion
- Review current system/structure diagram
- Ensure alignment with:
- Current eBay integration
- Planned Depop integration
- Identify missing components or unclear areas
- Discuss level of detail needed for Sprint 2
- Decide updates for:
- Components (APIs, backend, frontend)
- Data flow between systems
- Assign ownership for diagram updates and documentation

## Depop Integration (Priority Focus)
- Status of setup and API access
- Plan for OAuth connection (compare with eBay)
- Next development steps
- Assign clear responsibilities

## Feature Development Discussion
### A. Scalability
- Strategy for supporting multiple platforms
- Ideas for tracking users/activity logs
### B. Sold Item Tracking
- Decide approach:
- API polling
- Manual refresh
- Simulated “sold” status
- Define realistic implementation plan
### C. Search Improvements
- Extending search to user listings
### D. Sales Dashboard (if time)
- Metrics to include (total sales, performance)

## Constraints & Problem Solving
- Localhost limitations
- Ngrok usage
- eBay developer access issues
- Real-time data challenges

## Sprint 2 Task Planning
- Break down tasks for the week
- Assign responsibilities
- Set small, achievable goals
- Prioritize:
- Depop integration
- Core feature completion

## Timeline Check
- Review deadlines:
- April 20 (next checkpoint)
- April 27 (final meeting)
- April 28 (due date)
- Adjust plan if needed

## Wrap-Up & Next Steps
- Confirm individual responsibilities
- Identify any blockers
- Plan communication before next meeting

---
---
##
# 04/20/2026 - Sprint 2 Last Preparations

## Quick Check-In
- Attendance 
- Any urgent updates or blockers 

## Sprint 2 Progress Updates
- Status updates from each team member 
- Focus areas: 
- Condition Suggestion Tool (frontend connection) 
- Search & Filter Listings 
- Any progress on: 
- Sold Item Notification 
- Sales History View 
- Performance Tracking 
- Identify blockers + support needed 

## Unit Testing Assignment Check
- Confirm: 
- Assigned classes for each member 
- Progress on writing ≥4 tests 
- Ensure: 
- PyTest setup is working 
- Tests follow unit testing principles 
- Separate GitHub branches are being used 
- Questions or issues with: 
- DB testing 
- HTTP response validation 
- Reminder: 
- Screenshots required 

## Depop Integration Setup
- Status of: 
- Developer account creation 
- API credentials 
- Next steps for integration 
- Confirm OAuth flow understanding (similar to eBay) 

## Diagram Updates
- Progress on updating diagrams with frontend/backend connections 
- Team feedback: 
- Any final edits needed before presentation 

## Final Presentation Planning
- Confirm: 
- Recording date/time: Friday, April 24 at 8:30 PM 
- Assign: 
- Speaking roles 
- Sections of presentation 
- Discuss: 
- Slides/demo readiness 
- What still needs to be completed before recording 

## Priorities Before Next Class
- Finalize weekly goals: 
- Complete condition suggestion frontend 
- Continue search/filter feature 
- Begin/continue unit tests 
- Set up Depop 

## Open Discussion / Questions
- Address concerns: 
- Project expectations 
- Testing requirements 
- Quick clarifications before next work session 

## Wrap-Up 
- Confirm action items 
- Next meeting time (if needed) 

---
---
##
# 04/24/2026 - Sprint 2 Recording

## Quick Check-In
- Attendance 
- Any urgent updates or blockers 

## Sprint 2 Progress Updates
- Go through documentation list to make sure everything is covered
- How should Word doc be written
- Discuss if ready to record
- Discuss final information and plans for rest of the semester