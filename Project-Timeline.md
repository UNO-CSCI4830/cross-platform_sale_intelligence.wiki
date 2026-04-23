# Team Project | Group Formation | Due Feb 5
## Task/Requirements
Follow these steps to complete the team formation process:
- Review the Selected Projects
      - Go to the Canvas “[List of Selected Projects| Spring 2026](https://unomaha.instructure.com/courses/97120/discussion_topics/1240017)” discussion board to see the list of selected proposals. Read through them to decide which project you’d like to join.

- Join or Start a Discussion
      - If your proposal was selected, start a discussion thread to recruit teammates. If you’re looking to join a team, comment on the project you’re interested in and introduce yourself.

- Form a Team
      - Coordinate with other students via the discussion board or external platforms (email, messaging apps, etc.) to form a team. Each team must have 5 to 7 members, including the team leader.

- Choose a Team Leader
      - The student whose proposal was selected is encouraged to lead the team, but can nominate another member. Make sure your team agrees on a leader early in the process.

- Confirm Your Team and Project
      - As a team, discuss and finalize your project idea. You may modify or expand on the original proposal, but it must stay aligned with the core concept.

- Submit Team Roster and Project Summary
      - Submit a PDF or DOCX document through this Canvas assignment that includes:
      - The final team list with names, emails, and the leader
      - A one-paragraph summary of your confirmed or updated project idea

---

# Team Project | Kickoff Presentation | Due Feb 12 | 6-8 p.m.
## Task/Requirements 
- Presentation Length: 10–14 minutes
- Participation: All team members must participate and introduce themselves before presenting their part
- Presentation Content:
      - Use a slide-based format (e.g., PowerPoint, Google Slides)
      - Share your team’s vision for the project
      - Talk about the requirements/functionalities that your group will implement 
      - Provide a weekly timeline for the project’s development
      - Identify the platform(s) your project will run on (e.g., Android, iOS, Web, Windows)
      - Provide details about the technological use (programming language, database, AI, etc.)
      - Clearly define the roles and responsibilities of each team member
      - Include visuals, concise bullet points, or diagrams where possible
- If submitting a recorded video, upload both the video and your slides to this discussion.

---

# Team Project | SRS Requirements | Due March 1
- Each project must include at least 15 functional and 5 non-functional requirements. If you cannot think of enough functional requirements, then you need to breakdown a larger requirement into multiple smaller requirements. Large requirements are difficult to plan as well as difficult to estimate. It’s better to create fine-grained requirements.

- Although this assignment requires a group submission, we require each member to spend his/her fair share of effort working on this assignment. Specifically, all the members are expected to attend the group meetings and contribute.

- This assignment will be graded based on the following four criteria:
      - Does the submission include adequate functional and non-functional requirements?
      - Does each of the SRS include all the attributes suggested in the supplied template?
      - Does each of the SRS descriptions maintain the ten characteristics of good requirements?
      - Were all the SRS added to the project GitHub repository before the submission deadline?


## Characteristics of Good Requirements
- Understandable: Are the requirements understandable to both the developers and the stakeholders?
      - Should not contain domain-specific terms that developers do not understand
      - Avoid technical terms that stakeholders do not understand
      - Write at an elementary school level, using short, declarative statements

- Non-prescriptive: State everything about what the customer wants and nothing about how the programmers will do it.

- Correct and Complete: Should be a precise reflection of what the stakeholders want.
      - Include what should happen in exception and/or undesirable situations

- Concise: Be to the point. Avoid rambling text that does not contribute to the understanding of what is necessary.
      - Long text takes more time to review
      - “Perfection is achieved, not when there is nothing left to add, but when there is nothing to take away.”

- Consistent language: Consistent language eases reading and helps identification of problems
      - Use the same format throughout
      - Be consistent in our terminology

- Unambiguous and Verifiable: There must be only one interpretation. There must be a way to verify that the requirement is satisfied.
      - “System should be easy to use”
      - To whom? How?
      - How to verify?

- Consistent: Two or more requirements must not contradict each other.
      - When a player lands on the Free parking cell, nothing happens
      - When a player lands on the Free parking cell, the player gets all the money in the kitty.

- Feasible: Requirements that cannot feasibly be implemented within realistic constraints.
      - The machine learning classifier should be 100% accurate.

- Traceable: Requirements must be able to be traced back to a stated need by the customer.

- Ranked for importance: Not all requirements should be treated equally.
      - Be clear which requirements are the most important and at the core of the system


---

# Assignment 2: Software Requirements Specification
## Team: Project 4
## Project Title: Cross-Platform Resale Intelligence
## Members: 
- Tim Anglen
- Aaron Hoover 
- Kameela Lawbaugh
- Zach Logan
- Sarah Nakamura
- Carrie Pratt
- Emily Pratt

| Meetings date | Participants |
|------|-------|
| 2/16/2026 | Tim, Aaron, Kameela, Sarah, Carrie, Emily, Zach was ill but participated through recording |
| 2/23/2026 | Tim, Aaron, Kameela, Zach, Sarah, Carrie, Emily | 


| Stakeholders | Requirements |
|------|-------|
| Individual Sellers | Secure account access, pricing suggestions, condition guidance, dashboard view, performance tracking (FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR8, FR9, FR10, FR11, FR12, FR13, FR14, FR15, NFR1, NFR2, NFR3, NFR4) |
| Small Resale Business Owners | Multi-platform dashboard, analytics, sales history, performance metrics, notifications (FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR9, FR10, FR11, FR12, FR13, FR14, FR15, NFR1, NFR2, NFR3) |
| Buyers | Accurate condition labeling, fair pricing, improved listing accuracy (FR8, FR15, NFR1, NFR3) |
| Development Team | Clear requirements, testable features, performance targets, security standards (FR1, FR15, NFR1, NFR3, NFR5) |
| Cloud Hosting Provider | System availability, scalability, uptime requirements, secure data handling (NFR1, NFR3, NFR5) |
---

## Completed SRS
- [x] FR1 – User Account Registration
- [x] FR2 – User Login
- [ ] FR3 – Password Reset
- [x] FR4 – Connect External Resale Platforms
- [x] FR5 – Unified Dashboard Display
- [ ] FR6 – Search and Filter Listings
- [x] FR7 – Pricing Recommendation
- [ ] FR8 – Condition Suggestion Tool
- [ ] FR9 – Sales Performance Tracking
- [ ] FR1- – Sales History View
- [ ] FR11 – Sold Item Notification
- [ ] FR12 – Manual Data Refresh
- [x] FR13 – User Logout
- [x] FR14 – User Profile Update
- [x] FR15 – Report an Issue
- [x] NFR1 – Security
- [ ] NFR2 – Performance
- [ ] NFR3 – Availability
- [x] NFR4 – Usability
- [ ] NFR5 – Scalability
---

## Functional Requirements
| FR1 | User Account Registration |
|------|-------|
| Goal | The goal of this requirement is to allow users to create a secure account. |
| Stakeholders | Individual Sellers, Small Resale Business Owners, Development Team |
|  | The system will allow a user to create an account using their email and password. The system will then check that the email is not already registered before creating the account. If required fields are missing, the system will display a clear error message. Otherwise the system will confirm successful account creation. |
| Origin | This requirement was identified during stakeholder brainstorming as a necessary feature to protect user accounts and data. |
| Version | 1.0 |
| Date | 02/23/2026 | 
| Priority | High |
---

| FR2 | User Login |
|------|-------|
| Goal | The goal of this requirement is to allow registered users to securely access their dashboard and account information. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow users to log in using their registered email and password. If login credentials are incorrect, the system will display an error message. After five failed login attempts the system will lock the account. The system will allow the user to login again after account recovery steps are completed. |
| Origin | This requirement was identified as part of the system’s security needs during requirement discussions. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| FR3 | Password Reset |
|------|-------|
| Goal | The goal of this requirement is to allow users to regain access to their account. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow users to request a password reset. An email will be sent with a reset link to the registered email address. The reset link will expire after 24 hours. A message will be displayed if the email is not found. |
| Origin | This requirement was identified to support user account management and prevent permanent loss of account access. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| FR4 | Connect External Resale Platforms |
|------|-------|
| Goal | The goal of this requirement is to allow users to link their resale platform accounts to manage listings in one place. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow users to connect supported resale platforms. Once connected the system will confirm the connection is successful. If the connection fails, the system will display an error message. The system will allow users to disconnect their account(s) at any time. |
| Origin | This requirement was identified in response to the problem of platform fragmentation described in the project proposal. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| FR5 | Unified Dashboard Display |
|------|-------|
| Goal | The goal of this requirement is to provide users with a single dashboard to view all listings across platforms. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will display all active listings in one dashboard. The dashboard will show item name, price, condition, and platform. If no listings are available, the system will display a message. The dashboard will update when new data is received. |
| Origin | This requirement was identified during stakeholder meetings as a solution to the lack of centralized listing. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| FR6 | Search and Filter Listings |
|------|-------| 
| Goal | The goal of this requirement is to help users quickly find and organize listings. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow sellers to search listings by item name. It will allow filtering by platform and condition. Matching results will be displayed clearly. The system will return results quickly under normal conditions. |
| Origin | This requirement was identified to improve usability and efficiency for sellers managing many listings. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| FR7 | Pricing Recommendation |
|------|-------|
| Goal | The goal of this requirement is to reduce pricing guesswork by providing data-based price suggestions. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will suggest a price range based on past sales data. The price range will clearly display a suggested price range. The user will be allowed to ignore or accept the suggestion. If insufficient data exists, the system will display a message. |
| Origin | This requirement was identified from the pricing uncertainty problem described in the proposal. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| FR8 | Condition Suggestion Tool |
|------|-------|
| Goal | The goal of this requirement is to improve listing accuracy and increase buyer trust. |
| Stakeholders | Individual Sellers, Buyers |
| | The system will suggest a condition category such as Excellent, Good, or Fair. The system will also explain the meaning of each condition label. The user | will be allowed to ignore or accept the suggestion. If insufficient data exists, the system will display a message. |
| Origin | This requirement was identified due to incorrect condition labeling affecting buyer satisfaction. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Medium |
---

FR9 | Sales Performance Tracking |
|------|-------|
| Goal | The goal of this requirement is to allow users to monitor the performance of their resale activity. |
| Stakeholders | Small Resale Business Owners, Individual Sellers |
| | The system will display the number of active listings and sold items. The system will also show total sales value over a period. This information will be updated daily. |
| Origin | This requirement was identified from the needs of small resale business owners for analytics and performance tracking. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| FR10 | Sales History View |
|------|-------|
| Goal | The goal of this requirement is to allow users to review detailed records of past sales. |
| Stakeholders | Small Resale Business Owners, Individual Sellers |
| | The system will allow users to view past sold items. The system will also display sale price and sale date. Users will be allowed to sort by date or | price. If no past sales exist a message will be displayed. |
| Origin | This requirement was identified to support seller decision-making. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

FR11 | Sold Item Notification |
|------|-------|
| Goal | The goal of this requirement is to inform users when an item has been sold. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will notify users when an item is marked as sold. The notification will appear on the dashboard. The item name will be shown in the notification. The system will then store the notification for later viewing. |
| Origin | This requirement was identified to help users stay updated on listing activity. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| FR12 | Manual Data Refresh |
|------|-------|
| Goal | The goal of this requirement is to allow users to update their listing information when needed. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow users to manually refresh listing data. Then the system will display confirmation when refreshing is successful. If refresh fails, the system will display an error message. The system will not duplicate listings during refresh. |
| Origin | This requirement was identified to address potential delays in listing synchronization. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Medium |
---

| FR13 | User Logout |
|------|-------|
| Goal | The goal of this requirement is to securely end a user session. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow users to log out at any time. This will end the users session immediately. The system will prevent access to the dashboard after logout. The user will be required to login to re-enter their account. |
| Origin | This requirement was identified as part of overall system security needs. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| FR14 | User Profile Update |
|------|-------|
| Goal | The goal of this requirement is to allow users to manage and update their account information. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The system will allow sellers to update their user information. It will validate the email format before saving changes. Then the system will confirm successful update(s). An error message will be displayed if updated information is invalid. |
| Origin | This requirement was identified to support ongoing account management and user control. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Medium |
---

| FR15 | Report an Issue |
|------|-------|
| Goal | The goal of this requirement is to allow users to report problems with the system. |
| Stakeholders | Individual Sellers, Small Resale Business Owners, Buyers, Development Team |
| | The system will provide a way for users to report an issue if something is not working correctly. The user will be able to submit a short description of the problem. After submission, the system will display a confirmation message. The reported issue will be stored for review by the development team. |
| Origin | This requirement was identified to support users when errors occur and to help the development team improve system reliability. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

## Non-Functional Requirements
| NFR1 | Security |
|------|-------|
| Goal | The goal of this requirement is to protect user data and prevent unauthorized access to the system. |
| Stakeholders | All Stakeholders |
| | The system will require authentication before access. User data will not be accessible to other users. All data transmission will be encrypted. The system will protect stored user data from unauthorized access. |
| Origin | This requirement was identified to protect sensitive user and business data. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| NFR2 | Performance |
|------|-------|
| Goal | The goal of this requirement is to ensure that the system responds quickly and operates efficiently. |
| Stakeholders | Individual Sellers, Small Resale Business Owners |
| | The dashboard will load quickly under normal conditions. Pricing recommendations will appear within a few seconds. Filtered results will display within a relatively quick amount of time. The system will remain stable during regular usage performance. |
| Origin | This requirement was identified to ensure smooth user experience and prevent delays in listing management. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| NFR3 | Availability |
|------|-------|
| Goal | The goal of this requirement is to ensure that the system remains accessible and reliable during expected usage times. |
| Stakeholders | All Stakeholders, Cloud Hosting Provider |
| | The system will maintain 99% uptime during business hours. A notification will be sent to users if maintenance is scheduled. The system will recover quickly after unexpected downtime. |
| Origin | This requirement was identified to support sellers who rely on the system for ongoing resale activity. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |
---

| NFR4 | Usability |
|------|-------|
| Goal | The goal of this requirement is to ensure that the system is easy to understand and easy to use. |
| Stakeholders | Individual Sellers |
| | The system will use clear labels and simple navigation. It will avoid technical language. New sellers will be able to complete basic tasks without training. The layout will be consistent across all pages. |
| Origin | This requirement was identified to support casual sellers who may not have technical experience. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | High |
---

| NFR5 | Scalability
|------|-------|
| Goal | The goal of this requirement is to allow the system to grow and support more users over time without performance failure. |
| Stakeholders | Development Team, Cloud Hosting Provider |
| | The system will support future growth pertaining to the number of users. It will handle increased data without crashing and maintain performance as usage increases. The system will allow for future feature expansion. |
| Origin | This requirement was identified during planning to ensure long-term system growth and expansion. |
| Version | 1.0 | 
| Date | 02/23/2026 | 
| Priority | Low |

---

# Team Project | Presentation 02 - Sprint 01 | March 31
- This is the Sprint 1 presentation (Presentation 2) for the group project. Each group will present a live demo of their full project implementation. The presentation will be on Zoom (6-8 PM) on Tuesday (03/31/2026).

- For the Zoom link, please see Canvas-> Zoom.

- A presentation with the camera turned on would be preferable (if it is not possible to turn on the camera, please let me know). If your group can not present at that time, you can do the following:
      - Record the video earlier, and at least one member can present that video on the scheduled time 
Or, 
      - Upload a recorded video (on 'reply' here) where each member can participate. We prefer this discussion channel where the whole group can watch your work. One member from the group can upload it. Write your group name, GitHub URL of the project, and the team member's name while uploading the video. 

- I encourage other group members to make comments on others' implementations. 

- Some guidelines for the presentation:
      - Maximum 14-minute presentation. Split into 2/3 mins per group member. 
      - Present your project implementation and live demo
      - Do not use any slides 
      - Do not need to explain code during the presentation, but you can explain during the question-answering session 
      - A structured distribution of responsibilities among the members (basically, you need to point out who did what part of the project)

- Everyone must participate (either in synchronous or video recording). If you do not participate, you will lose full points! Everyone must introduce themselves before giving their speeches

- I encourage the people from the other groups to ask questions to the presenter's group.
One group member can submit the recorded video (in the reply section) with an .mp4 file. If you use other video extension formats, please let me know. 

- Also, attach your group project GitHub link. 

---

# Full Presentation Script (No Slides)
## Introductions:
- Tim Anglen: Quality Assurance & Documentation - testing, quality checks, user documentation
- Aaron Hoover: Backend Developer - APIs, database management, platform integration
- Kameela Lawbaugh: Data / AI Developer - pricing models, condition analysis
- Zach Logan: Data / AI Developer and Quality Assurance & Documentation - pricing models, condition analysis, testing, quality checks, user documentation
- Sarah Nakamura: Software Architect - system design and technical architecture
- Carrie Pratt: Project Manager and Script – record meetings, prepare meeting notes and documentation support, timeline tracking (weekly agendas), coordination, overall leadership
- Emily Pratt: Frontend Developer - UI design, dashboards, user experience
---
## Carrie Pratt (Opening + Problem) ~2 min
- “Good evening, we are presenting our project, Cross-Platform Resale Intelligence.
- Online resale has become a major way for people to make money and shop more sustainably. Many sellers use platforms like Poshmark, Depop, Mercari, and eBay in mind.
- However, even though resale has grown into something that functions like a real business, the tools that support it have not kept up.
- The first major problem is fragmentation. Sellers who use multiple platforms must manage each one separately. There is no single place to view all listings together, which makes tracking performance slow and confusing.
- The second problem is pricing. Most sellers rely on guesswork to decide how much to charge or how long an item should take to sell.
- Finally, condition labeling is often inconsistent or incorrect. This can lead to buyers receiving items that don’t match expectations and sellers losing profit on higher-quality items.
- So, we asked - what if all of this could be managed in one place?
- To explain the vision behind our solution, I’ll hand it over to Zach.”
---

## Zach Logan (Vision/Big Idea) ~1.5 min
- “Thanks, Carrie.
- Our goal was to make online reselling easier, faster, and more accurate.
- We wanted to help sellers price items correctly and choose the right condition labels, while also with future potential to improve buyer confidence that what they purchase matches what they receive.
- We also wanted to improve communication and decision-making across multiple platforms.
- Overall, our vision was to remove the guesswork from resale and replace it with clear, data-driven support.
- To show how we turned that vision into a real solution, I’ll pass it to Tim.”
---

## Tim Anglen (Solution Overview/The Fix) ~2 min
- “Thanks, Zach.
- Our solution is a Cross-Platform Resale Intelligence Platform.
- This is a web-based application that is designed to bring listings from multiple resale platforms into one dashboard.
- Instead of switching between apps, users can view and manage all their items in one place.
- The system also provides pricing recommendations based on available data and trends, along with condition suggestions based on item features and trends.
- One important thing to note is that this system does not force decisions. It simply provides guidance so users can make better choices.
- To show what this looks like in action, I’ll hand it over to Emily.”
---

## Emily Pratt (Frontend + Demo [talk – click – pause – explain]) ~2 min
“Thanks, Tim.
- Here we have the main dashboard of our application.
- Right away, users can see all their listings across different platforms in one place, along with key information like price, condition, and performance.
- For this version, listings are entered manually, allowing us to focus on building and testing the core system.
- This interface is designed to be simple and easy to use, even for sellers without technical experience.
- Everything is organized clearly so users can quickly understand their data and make decisions.
- The goal of the design is to reduce confusion and make it easier to manage multiple listings at once.
- To explain what’s happening behind the scenes, I’ll pass it to Aaron.”
---

## Aaron Hoover (Backend/How It Works [Not Coding]) ~2 min
- “Thanks, Emily.
- On the backend, our system handles data integration and processing.
- We use APIs to connect and retrieve listing data from different resale platforms and then store that data in a centralized database.
- Our database is built using PostgreSQL, which allows us to efficiently manage and query large amounts of listing data.
- The application itself is built using React for the frontend and FastAPI for the backend.
- This setup allows for fast performance and scalability as the system grows.
- Once the data is collected and stored, we can begin analyzing it.
- To explain that part, I’ll hand it over to Kameela.”
---

## Kameela Lawbaugh (AI + Analytics [Don’t be too technical]) ~2 min
“Thanks, Aaron.
- To make the system more intelligent, we added data analysis and machine learning components.
- We use tools like Pandas, NumPy, and Scikit-learn to analyze available listing data and trends.
This allows us to generate pricing recommendations based on trends, similar items, and historical performance.
- We also provide condition suggestions by analyzing item features and comparing them to past listings.
- The goal is not to replace the user’s judgment, but to support it with better data.
- This helps sellers make more accurate and confident decisions.
- To explain how the system is designed to scale and its overall impact, I’ll pass it to Sarah.”
---

## Sarah Nakamura (Architecture + Impact/Sell the Value) ~1.5 min
- “Thanks, Kameela.
- Our system is designed to be scalable and flexible.
- Because it is a web-based application, it can be accessed from both desktop and mobile browsers, and it can be hosted on cloud platforms like AWS or Google Cloud.
- This allows the system to grow over time and support more users and features.
- The overall impact of this project is significant.
- It saves time for sellers, improves pricing accuracy, has the potential to increase buyer trust, and supports more sustainable shopping practices.
- It also helps treat resale like a real business rather than a guessing game.
- To wrap everything up, I’ll pass it back to Carrie.”
---

## Closing (Carrie Pratt) ~1 min
- “Thanks, Sarah.
- In conclusion, Cross-Platform Resale Intelligence provides a practical solution to real problems in online reselling.
- By combining multiple platforms into one dashboard and adding data-driven insights, we help users make better decisions with less effort.
- This project is designed to start with core analytics and expand into more advanced features like full platform integration and enhanced analytics.
- Thank you, and we’re happy to answer any questions.”

---

# Team Project | (Individual Assignment) | Assignment 3 Unit Testing | April 25
### Below is a brief overview of the process, but be sure to refer to the full document to ensure all steps are completed correctly:

- Coordinate with your teammates to select a unit testing framework (e.g., JUnit, PyTest, NUnit).
      - All team members must use the same framework.
- Individually select one or more classes from your term project (ideally ones you contributed to).
      - Choose at least 4 total methods to write unit tests for.
      - No two team members should test the same class or methods.
- Write and implement thorough unit tests that:
      - Fully cover the selected methods.
      - Follow the six principles of good unit tests (e.g., atomic, repeatable, isolated, etc.).
      - Pass successfully.
- Create a new GitHub branch (same repository for your group project) named {your_name}_unittest, commit your changes, and push them to your group repository.

---

# Sprint 2 | April 28 DUE DATE CHANGE April 25
# Final Project Grading & Evaluation scheme
| Criterion | Rubrics | Pts |
|---|---|---|
| Features | How well were the features implemented? Do the features fulfill the proposal? | 100 |
| Software design | How is the software designed? Is the architecture appropriate? Does the project follow any software design principles taught in the class? | 100 |
| Unit testing | How well do unit tests cover the software? | 50 |
| Code reviews | Did teammates review each commit? Was there active participation in those code reviews? | 50 |
| Coding convention | Is the codebase well organized? Is code well-indented? Are the file names descriptive? Do the identities have meaningful and descriptive names? | 25 |
| Bug management | Did the team actively manage a bug repository? How many bugs were posted? How were those bugs resolved? | 25 |
| Documentation | Two primary documents are expected: i) readme.md file for the functionalities and purpose; ii) installation. md describing the system requirements | 25 |
| Product Backlog | How well did the team manage and update its product backlog? | 25 |
| Sprint planning | How well were the minutes of the sprint planning meetings maintained and reported? | 25 |
| Collaboration | Was there rapport among the team members? Did they share the workload fairly? Were all members actively participating? | 25 |
| Scrum meetings | Did the team do scrum meetings? Were the minutes of those meetings maintained adequately? | 25 |
| Sprint Retrospective | Did the team do sprint retrospective meetings? Were minutes for those meetings maintained? Did the team follow up on the plans of action? | 25 |
|    | Total | 500 |

---

# For documentation, here is a layout of some items you may be concerned about:
- Try to make it not more than 4 pages (doable)
- GitHub URL of your repository (easy to retrieve)
- Make mostly updated branch (where all FRs are implemented, i.e., development/main) as the default branch (I believe this is main.py)
- Public link to the website or publicly available application (it is not mandatory but suggested) (the way this is worded … we have to have a working project that anyone can run???) if you make any website, you can make it free hosting or, if you have any application (i.e., android, ios, windows, Linux, etc), you can share the application file (i.e., .exe, .apk, etc) of the application
- Sprint plans for your sprint 1, and sprint 2 --- in your repository wiki section (I’ll get organized from notes)
- Scrum meeting minutes through your sprint 1, sprint 2 --- in your repository wiki section (I’ll get organized from notes)
- Sprint retrospective meetings minutes for your sprint 1,  sprint 2 --- in your repository wiki section (I’ll get organized from notes)
- Close all the issues; if any of them are not completed, please provide comments for that --- under your Issues tab. (This is pretty much done, just a few to leave end comments on)
- Provide the final version link (exact URL) of all your FRs and NFRs. Provide each of them separately. (not sur what he is looking for – isn’t this our main.py? – we have each FR and NFR marked in the code)
- Project complementary documents, including the SRS file, readme file, and installation file --- in your repository code section. (I’ll this is done – will need to double check)
- All the code files are in your repository code section. (Are we good on this one?)
- Contributor check: if you are still not shown as a contributor in your team repository, please ask your repository maintainer to add you. If you encounter problems to do so, please let me know. (I believe we are good)
- Apart from the GitHub contribution, please also mention which part is done by whom (I’ll set up a table for everyone to fill out)
- Add all code review links (Pull Request links) properly. (Need to double check)
- All the commit links should be correct; Otherwise, your group may lose points. (Need to double check)
- Add bug management documents (Need to double check)
- Add product backlogs (Need to double check)

---

# Each group will present a live demo of their full project implementation
## Some guidelines for the presentation:
### Maximum 14-minute presentation. Split into 2/3 mins per group member. 
- Present your project implementation and live demo
- Do not use any slides 
- Do not need to explain code during the presentation, but you can explain during the question-answering session 
- A structured distribution of responsibilities among the members (basically, you need to point out who did what part of the project)

### Everyone must participate (either in synchronous or video recording). If you do not participate, you will lose full points! Everyone must introduce themselves before giving their speeches