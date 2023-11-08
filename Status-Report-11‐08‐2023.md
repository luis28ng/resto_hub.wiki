# Project RestoHub Status Update
# Mid Sprint 3
# Date:  2023-11-01 - 2023-11-08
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
| Restaurant manager view | 🔶 | 20% |
| Bill pdf generator | 🔶 | 0% |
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
The team was able to finish the login system, now users can enter their credentials and be authenticated. Based on the user's credentials they will be redirected to their respective dashboards. Additionally, only users will credentials will be able to access certain routes. Within the restaurant structure, also certain staff members can access only certain sites.

## Team Goals for the upcoming week: 
- Create Customer order view.
- Restaurant manager should be able to add/remove/edit their staff members.
- Create basic layout for AppUser (Manager, staff) dashboards.
- Checked-in customers API
- Customer Order API (PUT)
- Work on the CSS


## Individual Team Member Status:

* **Luis**: Working the fronted, was able to finish the private routes, change navbar rendering for different users, only users with credentials can access certain routes.
    
  **Next week:** Continue working on the frontend, create customer order view, where waiters can add/edit/remove food items from the customers bill. And work on restaurant manager view.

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

* Working group meeting (Luis, Nikhil, Habib, Ameya, Jaiminkumar) 11/2/2023
* The team discussed the Sprint goals and added the necessary tickets to the project backlog and board.


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments