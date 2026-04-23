# Scrum Project Log with Weekly Assignments
## Scrum Team Roles
- Project Manager / Product Owner: Carrie Pratt 
- Frontend Developer: Emily Pratt 
- Backend Developer: Aaron Hoover 
- Data / AI Developers: Kameela Lawbaugh, Zach Logan 
- Software Architect: Sarah Nakamura 
- QA & Documentation: Tim Anglen 

---

## Product Vision
### Create a web-based platform that simplifies selling across multiple marketplaces by providing:
- A centralized listing dashboard 
- Pricing recommendations 
- Analytics and insights 
- Platform integration (starting with eBay) 

---

## Product Backlog (High-Level)
### Core Features (Sprint 1 Priority)
- FR1–FR2: User Authentication – User registration & login using JWT and bcrypt 
- FR3: Seller Dashboard – View, manage, and organize listings 
- FR4: Listing Creation – Manual listing creation (title, price, category, etc.) 
- FR5: Listing Management – Edit and delete existing listings 
- FR6: Shipping Cost Calculation – Weight-based shipping cost estimation 
- FR12: Manual Data Updates – Ability to update listing data manually 
- Database Management – Basic SQLite database for storing user and listing data 
- Frontend–Backend Integration – React frontend connected to FastAPI backend 
- eBay API Integration – OAuth connection to eBay API (basic functionality) 
- Pricing Recommendation – Initial system for suggesting listing prices 

---

## Sprint 2 Features
- Search & filter listings (FR6) 
- Condition suggestion tool (FR8) 
- Sales performance tracking (FR9) 
- Sales history view (FR10) 
- Sold item notifications (FR11) 
- Depop integration (scalability goal)

---

## Sprint 0 (Feb 9 – Feb 16) — Project Kickoff Presentation Planning
### Sprint Goal: Define scope, finalize presentation, and align on tools and workflow.
## Weekly Assignments & Contributions
- Carrie Pratt
	- Led meetings and documentation 
	- Updated presentation and timeline 
	- Contacted instructor for scheduling 
	- Converted documents to PowerPoint 
- Emily Pratt
	- Contributed to presentation edits 
	- Helped define frontend direction 
- Aaron Hoover
	- Reviewed backend feasibility and tech stack 
- Kameela Lawbaugh
	- Provided input on data/AI feasibility 
	- Reviewed pricing feature ideas
- Zach Logan
	- Provided input on data/AI feasibility 
	- Reviewed pricing feature ideas
- Sarah Nakamura
	- Helped define system structure and workflow ideas
	- Clarify “connect listings” feature 
- Tim Anglen
	- Reviewed project plan and provided QA perspective 

## Deliverables
- Finalized presentation 
- Defined tech stack 
- GitHub repository created 

---

# Sprint 1 (Feb 16 – March 31) — Core Functionality
## Sprint Goal: Deliver a working prototype with core seller functionality.

### Sprint 1 Backlog (Key Items)
- FR1: User Registration 
- FR2: User Login 
- FR3: Seller Dashboard 
- FR4: Listing Creation 
- FR5: Edit/Delete Listings 
- FR6: Shipping Cost Calculation 
- FR12: Manual Data Updates 
- eBay API integration (basic) 
- Frontend–backend connection 

---

## Weekly Progress Highlights
### Week 1–2 (Feb 16 – Feb 23) - Getting Started
- React wireframe created 
- FastAPI backend initialized 
- GitHub workflow defined (branching, PRs) 
- SRS document started 
### Assignments
- Emily Pratt
	- Created React wireframe 
	- Designed dashboard layout
	- Share GitHub repo 
- Aaron Hoover
	- Initialized FastAPI backend 
- Kameela Lawbaugh
	- Drafted condition rating system 
	- Began database documentation setup 
- Zach Logan
	- Began data structure planning 
- Sarah Nakamura
	- Define branching workflow 
	- Created architecture diagram draft 
- Tim Anglen
	- Reviewed wireframes
	- QA feedback 
- Carrie Pratt
	- Organized SRS document 
	- Set up team collaboration structure
	- Create check-in system 

---

## Week 3 (Feb 23 – March 2) - Front-End Progress Review, Backend Setup & SRS Work Session 
- Dashboard UI functional 
- Backend authentication started 
- eBay API research initiated 
- Architecture diagrams drafted 

### Assignments
- Emily Pratt
	- Built dashboard UI (React) 
	- Added listing features (title, price, sorting, shipping, image) 
- Aaron Hoover
	- Implemented backend authentication setup 
	- Began password hashing (bcrypt) 
- Kameela Lawbaugh
	- Worked on backend merge issues 
	- Continued API research 
- Zach Logan
	- Researched eBay API (Buying API focus) 
- Sarah Nakamura
	- Expanded system architecture diagram 
- Tim Anglen
	- Attempted local testing 
	- Identified environment limitations 
	- Test frontend
- Carrie Pratt
	- Drafted SRS requirements
	- Submit SRS 
	- Coordinated documentation formatting 

---

## Week 4 (March 2 – March 9) - Introductions
- Login/signup working (backend + partial frontend) 
- SQLite database implemented 
- API sandbox connected (eBay) 
- Integration issues identified 
### Assignments
- Emily Pratt
	- Built login/signup UI 
	- Fixed frontend branch issues
	- Connect frontend/backend  
- Aaron Hoover
	- Implemented SQLite database 
	- Completed login/signup backend logic
	- Connect frontend/backend  
- Kameela Lawbaugh
	- Worked on eBay API integration (Selling API) 
- Zach Logan
	- Pulled sample pricing data from eBay API 
- Sarah Nakamura
	- Continued refining architecture diagram 
- Tim Anglen
	- Verified NPM setup and testing process 
- Carrie Pratt
	- Updated Sprint tracking in SRS 
	- Organized backlog into Sprint 1 vs Sprint 2 

---

## Week 5 (March 9 – March 16) - SRS Work Session Results
- Frontend features expanded (image upload, sorting, logout) 
- Backend endpoints completed 
- Pricing recommendation logic prototyped 
- Git workflow improved (PR reviews required) 
### Assignments
- Emily Pratt
	- Added image upload 
	- Implemented sorting & logout UI 
	- Improved listing features 
- Aaron Hoover
	- Finalized authentication endpoints 
	- Implemented token-based login 
- Kameela Lawbaugh
	- Continued API integration + merge fixes 
- Zach Logan
	- Developed pricing recommendation logic 
- Sarah Nakamura
	- Designed API/system interaction diagrams 
- Tim Anglen
	- Began QA testing planning 
- Carrie Pratt
	- Managed SRS finalization 
	- Submitted assignment 

---

## Week 6 (March 16 – March 23) - SRS Work Session Results
- Frontend features expanded (image upload, sorting, logout) 
- Backend endpoints completed 
- Pricing recommendation logic prototyped 
- Git workflow improved (PR reviews required) 
### Assignments
- Emily Pratt
	- Connected frontend features to backend 
	- Improved UI functionality 
	- Complete integration
- Aaron Hoover
	- Debugged backend integration issues
	- Complete integration 
- Kameela Lawbaugh
	- Worked on API authentication
- Zach Logan
	- Finalized pricing feature dataset
	- Tokens 
- Sarah Nakamura
	- Refined architecture diagrams 
- Tim Anglen
	- Tested system behavior and usability 
- Carrie Pratt
	- Coordinated integration progress 
	- Prepared for demo 

---

## Final Week (March 23 – March 31)  - Finalizing SRS before Presentation
- eBay OAuth integration working 
- Frontend button + flow issues identified 
- Full system integration nearly complete 
- Demo delayed for stability 
### Assignments
- Emily Pratt
	- Added eBay connect button (frontend) 
	- Worked on redirect flow 
	- UI fixes
- Aaron Hoover
	- Supported OAuth backend flow 
- Kameela Lawbaugh
	- Configured eBay developer credentials 
- Zach Logan
	- Helped map eBay data to system fields 
- Sarah Nakamura
	- Finalized architecture documentation 
- Tim Anglen
	- Tested performance and usability 
- Carrie Pratt
	- Organized presentation/demo plan 
	- Managed final checklist 

---

## 3/30/2026 – Final Sprint 1 Review
### Focus: Demo preparation
## Assignments
- Emily
	- Add eBay connect button 
- Aaron
	- Fix backend flow 
- Kameela
	- API credentials 
- Zach
	- Data mapping 
- Sarah
	- Final diagrams 
- Tim
	- System testing 
- Carrie
	- Presentation coordination

---

## Sprint 1 Outcome
- Functional login/signup
- Dashboard + listing system
- Database integration
- eBay OAuth working (partially integrated UI)
- Pricing tool prototype

## Sprint 1 Challenges
- Frontend–backend integration delays 
- API limitations (sandbox vs production) 
- Local-only environment (no hosting) 
- Git merge conflicts early on 

## Definition of Done (Sprint 1)
- User can: 
	- Create account 
	- Log in 
	- Create listing 
- Frontend ↔ Backend ↔ Database connected 
- Basic system works end-to-end

## Overall Contribution Summary
- Carrie Pratt
	- Project coordination, documentation, SRS, presentations 
- Emily Pratt
	- Frontend development (React UI, dashboard, integration) 
- Aaron Hoover
	- Backend development (FastAPI, authentication, database) 
- Kameela Lawbaugh
	- API integration, backend support, condition logic 
- Zach Logan
	- Pricing tool, API data, AI logic 
- Sarah Nakamura
	- System architecture and diagrams 
- Tim Anglen
	- QA testing, feedback, documentation support