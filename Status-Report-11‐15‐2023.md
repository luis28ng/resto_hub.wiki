# Project RestoHub Status Update
# End Sprint 3
# Date:  2023-11-08 - 2023-11-15
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| LogIn Page | 🔶 | 90% |
| LogIn Authentication API | 🔶 | 85% |
| Waitress/Waiter view | 🔶 | 40% |
| Restaurant manager view | 🔶 | 80% |
| Bill pdf generator | 🔶 | 70% |
| Payment page | 🔶 | 0% |
| HomePage (User view) | 🔶 | 90% |
| Routing | 🔶 | 90% |
| Working Navbar | 🔶 | 90% |
| Footer | 🔶 | 0% |
| Reservation Query and Creation Flow | ✅ | 100% |
| Restaurant Search by ZipCode E2E Flow | ✅ | 100% |
| React Project Set Up | ✅ | 100% |
| Configure Backend with Database | ✅ | 100% |
| CI Pipeline for Spring backend | ✅ | 100% |
| Restaurants GET API for all Restaurants | ✅ | 100% |
| AWS RDS PostgreSQL Environment Setup | ✅ | 100% |
| Reservation Staff View - GET Reservations for Date Range | ✅ | 100% |
| Reservation Staff View - UPDATE Reservations for Customer Check-In | 🔶 | 50% |


## Current Project Status Summary:   GREEN / AMBER / RED

10/31/23 status: created UserRole and Authentication framework for the backend; leveraging token based authentication for now. Enabled whitelisting and blacklisting API endpoints based on which user is accessing it. Also updated logic for Restaurant Reservation queries – reservations appear unavailable for a given time slot if and only if the capacity of the restaurant is exhausted for a given party size. Created POST request for making a Reservation. Enabled CD for the backend to AWS.

## Team Status Summary:
The team has been able to create several API's that create/edit/remove menu items. Furthermore, Restaurant managers can now add or remove members of their staff from their dashboard. Google Captcha has been implemented for the reservation system. 

## Team Goals for the upcoming week: 
- Continue working on Customer order view.
- Continue working on basic layout for AppUser (Manager, staff) dashboards.
- Checked-in customers API
- Customer Order API (PUT)
- Work on the CSS


## Individual Team Member Status:

* **Luis**: Worked on the frontend restaurant manager view. Restaurant managers can now add and remove their staff. Additionally, managers can also add/edit/remove menu items.
    
  **Next week:** Continue working on the frontend, assist with the customer order view, work on the CSS, and do some refactoring. 

* **Habib**: Implemented Reservation GET for a given restaurantID and date range request; need to finish implementing Check-In feature for backend

  **Next week:** Wrap up check in feature for backend, deploy frontend on cloud, help out where ever needed.

* **Nikhil**: Worked on user roles (App Owner, Manager, Staff) and the permissions for each. Created APIs to add a new manager and send back restaurant details for that manager/staff when they log in. 

  **Next week:** Work on the UI, email service with unique code, pdf generation, handle orders and billing.

* **Jaiminkumar**: Working on Reservation table for waiter view along with Luis and Ameya.

  **Next week:** Contributing on the dashboards for the roles and frontend part!

* **Ameya:** Updated the login logic to check hot the user role in the response and redirect the user to the relevant dashboard. Also created various dashboards for various roles. Working on Reservation table for waiter view along with Jaiminkumar.
  
  **Next week:** Keep working on various dashboards for various roles.

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (Luis, Nikhil, Habib, Ameya, Jaiminkumar) 11/12/2023
* The team discussed the Sprint goals and added the necessary tickets to the project backlog and board.


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments