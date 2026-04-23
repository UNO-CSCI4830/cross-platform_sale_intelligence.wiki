# I am not sure if this is what is needed???

# Product Log – Resale Intelligence Project
### Project Overview: A web-based platform designed to simplify online selling by allowing users to manage listings across platforms, receive pricing recommendations, and track performance through a centralized dashboard.

# Product Backlog (Features & Requirements)
## Sprint 1 (Completed / Near Completion)
| ID | Feature | Description | Priority | Status |
| --- | --- | --- | --- | --- |
| FR1 | User Registration | Create account with email, username, password (bcrypt secured) | High | Completed |
| FR2 | User Login | Authenticate users via FastAPI + JWT | High | Completed |
| FR3 | Seller Dashboard | View listings with sorting, totals, UI features | High |	Completed |
| FR4 | Listing Creation | Add listings with title, price, category, condition, weight | High |	Completed |
| FR5 | Edit/Delete Listing | Modify or remove listings | High | Completed |
| FR6 | Shipping Calculation | Auto-calculate shipping based on weight | Medium |	Completed |
| FR12 | Manual Data Refresh | Refresh listing data manually | Medium | Partial |
| FR13 | Logout | End session (token handling partial) | Low | Functional |
| FR14 | User Profile Update | Update account information | Medium | Completed |
| FR15 | Report Issue | Google Form bug reporting | Low | Completed |

---

# Sprint 2 (In Progress / Planned)
| ID | Feature | Description | Priority | Status |
| --- | --- | --- | --- | --- |
| FR6 | Search & Filter Listings | Search and filter listings in dashboard | High | In Progress |
| FR8 | Condition Suggestion Tool | Suggest item condition based on inputs |	Medium | Backend Done |
| FR9 | Sales Performance Tracking | Display revenue and analytics | Medium | Not Started |
| FR10 | Sales History View | Show previously sold items | Medium | Not Started |
| FR11 | Sold Item Notification | Notify user when item sells | Low | Not Started |

---

# Non-Functional Requirements
| ID | Feature | Description | Status |
| --- | --- | --- | --- |
| NFR1 | Security | bcrypt hashing, JWT authentication | Completed |
| NFR2 | Performance | Fast load times, responsive UI | Completed (basic) |
| NFR3 | Availability | Local system (not 24/7) | Accepted limitation |
| NFR4 | Usability | Clean, intuitive UI | Completed |
| NFR5 | Scalability | Multi-platform support (adapter pattern) | Partial |

---

# Product Progress Log (Chronological)
## February 2026 – Planning & Setup
- Defined project vision and scope 
- Finalized presentation and proposal 
- Chose tech stack: React, FastAPI, SQLite, eBay API 
- Created GitHub repository and workflow 
- Began wireframes and architecture diagrams 

## Late February – Early Development
- React dashboard wireframe created 
- FastAPI backend initialized 
- GitHub workflow established (branches, commits) 
- SRS document written and finalized 
- Defined core features and requirements 

## March 2026 – Sprint 1 Development
- Implemented authentication (login/register) 
- Built dashboard UI and listing features 
- Added shipping calculation and image upload 
- Integrated SQLite database 
- Connected frontend and backend 
- Implemented eBay API (sandbox) 
- Built pricing recommendation prototype 

## Late March – Sprint 1 Completion
- Completed working prototype 
- Fixed integration issues 
- Added eBay OAuth connection 
- Cleaned up unsupported platforms (removed Poshmark, Mercari) 
- Prepared demo and recorded presentation 

## April 2026 – Sprint 2 Development
- Added password reset feature 
- Implemented manual data refresh logic 
- Started condition suggestion tool 
- Began search/filter functionality 
- Attempted Depop API integration (blocked – no access) 
- Updated architecture diagrams (Adapter + Factory patterns) 
- Began unit testing using PyTest 

## Current Status (Late April 2026)
- Core system fully functional (Sprint 1 goals met) 
- eBay integration working 
- Sprint 2 features partially implemented 
- Unit testing in progress 
- Preparing for final presentation and submission 

## Key Decisions & Constraints
- Focus on eBay only due to API limitations 
- System runs locally (no cloud hosting) 
- Advanced features moved to Sprint 2 
- Depop integration documented but not implemented 
- Manual refresh used instead of real-time updates 

## Next Steps
- Complete remaining Sprint 2 features (FR9–FR11) 
- Finalize unit tests (minimum 4 per member) 
- Clean up codebase and documentation 
- Update diagrams and README 
- Prepare final presentation/demo