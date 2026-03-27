# Cross-Platform Resale Software Proposal
## Context
Online resale is now a real way for people to earn money and shop sustainably through platforms like Poshmark, Depop, Mercari, and eBay. Many sellers use more than one platform, for some resale is a main source of income. Even though resale has grown, the tools that support it have not kept up. Sellers still rely on memory and guesswork to manage listings, prices, and relisting. There is also little help for judging item condition correctly. This project exists because resale now functions like a real business, but the software support is still limited.
## Problem
One major problem is fragmentation. Sellers who use multiple platforms must manage each one separately. There is no single place to view all listings together. This makes tracking performance slow and confusing. Another problem is pricing uncertainty. Platforms give little guidance on how much items should cost or how long they should take to sell, which leads to items being overpriced or underpriced.
A second major problem is incorrect condition labeling. Items are often listed under the wrong condition category. This affects pricing, buyer trust, and seller profit. Buyers may receive items worse than expected, and sellers may lose money on good items. Current platforms do not provide tools to help sellers judge conditions more accurately.
## Solution
The proposed solution is a Cross-Platform Resale Intelligence Platform. The software brings all listings into one dashboard, so users can view items from different platforms in one place. This makes resale easier to manage and understand.
The system also provides pricing guidance and suggests condition categories based on past sales data, photos, and item features. It does not force changes; it only gives support. This helps sellers make better decisions and improves listing quality. The project is feasible because it can be built in stages, starting with basic analytics and expanding later.
## Audience
The main users are online resellers, including casual sellers and small resale businesses. The software is simple to use and does not require technical knowledge. Buyers benefit indirectly through fairer pricing and more accurate listings.
## Technology Stack
The software will be built as a web application using React and Python with FastAPI. PostgreSQL will store data, and Pandas, NumPy, and Scikit-learn will support analytics. Git will manage version control, and the system will be hosted on AWS or Google Cloud.


---

# CSCI4830 Cross Platform Resale - Group Formation
Team Roster with Emails (according to project guide from prof. 5-7 people including team leader):
- Kameela Lawbaugh ([aintgotnodaddy@gmail.com](mailto:aintgotnodaddy@gmail.com), [klawbaugh@unomaha.edu](mailto:klawbaugh@unomaha.edu)) 
- Carrie Pratt ([carriepratt0204@gmail.com](mailto:carriepratt0204@gmail.com)) 
- Tim Anglen ([tim.anglen@ops.org](mailto:tim.anglen@ops.org), [huskers20081977@gmail.com](mailto:huskers20081977@gmail.com))
- Sarah Nakamura ([ms.sarah.satomi@gmail.com](mailto:ms.sarah.satomi@gmail.com)) 
- Aaron Hoover ([aaronhoover@unomaha.edu](mailto:aaronhoover@unomaha.edu), [ahoover749@gmail.com](mailto:ahoover749@gmail.com)) 
- Emily Pratt ([epratt250@gmail.com](mailto:epratt250@gmail.com)) 
- Zach Logan (zlogan@unomaha.edu, [Zachary.logan@gdit.com](mailto:Zachary.logan@gdit.com))

## Final Team Roles:
- Team leader: Kameela Lawbaugh/Carrie Pratt
- Scribe: Carrie Pratt
- Architect: Sarah Nakamura 
- Quality assurance: Tim Anglen, Zach Logan
- Tech support: Emily Pratt
- Software developer: Aaron Hoover, Kameela Lawbaugh, Emily Pratt

## Option for summary:
Buying and selling using online resale platforms is convenient but also frustrating. Sellers are guessing how much their item(s) is worth or what condition label they should use. Buyers worry that what they are purchasing is truly what was listed. Cross-Platform Resale is a web-based app designed to take the guesswork out of reselling on platforms like Poshmark, Depop, Mercari, and eBay. Cross-Platform Resale will offer understandable guidance on pricing and condition selection. The app will help sellers create accurate listings and give buyers confidence that the items they are purchasing are exactly what they wanted.

---

# First Presentation Idea Slides
## Slide 1: Title
- Cross-Platform Resale Intelligence (Carrie Pratt) (Kameela Lawbaugh) Taking the guesswork out of online reselling and buying
 
## Team Members:
- Tim Anglen
- Aaron Hoover
- Kameela Lawbaugh
- Zach Logan
- Sarah Nakamura
- Carrie Pratt
- Emily Pratt
 
## Slide 2: Team Roles & Responsibilities (Carrie Pratt)
- Project Manager / Team Lead: Carrie Pratt - timeline tracking, coordination, overall leadership
- Frontend Developer: Emily Pratt - UI design, dashboards, user experience
- Backend Developer: Aaron Hoover - APIs, database management, platform integration
- Data / AI Developer: Kameela Lawbaugh, Zach Logan - pricing models, condition analysis
- Software Architect: Sarah Nakamura - system design and technical architecture
- Quality Assurance & Documentation: Tim Anglen, Zach Logan - testing, quality checks, user documentation
- Scribe: Carrie Pratt - meeting notes and documentation support
 
## Slide 3: Project Vision (Zach Logan)
- Make online selling easier, faster and more accurate
- Help sellers price items correctly and choose correct condition labels
- Give buyers confidence that listings match what they receive
- Give sellers and buyers communication across multiple platforms when negotiating
 
## Slide 4: Problem Overview (Zach Logan)
- Sellers use multiple platforms separately (Poshmark, Depop, Mercari, eBay)
- No dashboard that manages all listings and performance
- Pricing is based on guesswork instead of data
- Condition labels are inconsistent and often incorrect
 
## Slide 5: Proposed Solution (Tim Anglen)
- Web-based Cross-Platform Resale Intelligence
- Create one dashboard for multi-platform listings
- Data-driven pricing suggestions from past sales data
- Condition guide based on past sales and item features
- Decision support, not forced changes
 
## Slide 6: Core Requirements & Functionalities (Tim Anglen)
- User account and secure login
- Connect listings from multiple resale platforms (large and small)
- Cohesive dashboard showing all items
- Pricing recommendations
- Condition suggestion tool (Excellent, Good, Fair, etc.)
- Basic analytics (views, sales time, price trends)
 
## Slide 7: Platform & Deployment (Emily Pratt)
- Platform: Web Application
- Accessible via desktop and mobile browsers
- Cloud-hosted for scalability
- Potential future expansion into mobile apps
 
## Slide 8: Technology Stack (Aaron Hoover)
- Frontend: React
- Backend: Python (FastAPI)
- Data source: PostgreSQL
- Analytics & AI: Pandas, NumPy, Scikit-learn
- Version Control: Git
- Hosting: AWS or Google Cloud
 
## Slide 9: Weekly Development Timeline (subject to change) (Aaron Hoover)

### Sprint 1
- Week 1: Requirements gathering & system design
- Week 2: Frontend dashboard & UI components
- Week 3: Database setup & backend API development
- Week 4: Database setup & backend API development

### Sprint 2
- Week 5: Pricing analytics & condition logic
- Week 6: Integration, testing, and refinement
- Week 7: Final testing, documentation, 
- Week 8: Presentation
 
## Slide 10: Target Audience (Sarah Nakamura)
- Casual online resellers
- Small resale businesses
- Sellers/buyers managing multiple platforms
- Indirect benefit to buyers through accurate listings
 
## Slide 11: Value & Impact (Sarah Nakamura)
- Saves sellers/buyers time and reduces mistakes
- Improves pricing accuracy with seller and buyer benefits
- Buyer builds trust in resale platforms
- Sustainable shopping practices
 
## Slide 12: Conclusion & Next Steps (Kameela Lawbaugh) (Carrie Pratt)
- Cross-Platform Resale Intelligence treats reselling like a real business
- Starts with analytics, expands to smarter AI features
- Creating a scalable, realistic, and high-impact solution
- Allows for phased development and future growth


---
