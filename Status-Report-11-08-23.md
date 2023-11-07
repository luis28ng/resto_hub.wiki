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
| LogIn Page | 🔶 | 65% |
| LogIn Authentication API | 🔶 | 45% |
| Waitress/Waiter view | 🔶 | 20% |
| Restaurant manager view | 🔶 | 15% |
| Bill pdf generator | 🔶 | 0% |
| Payment page | 🔶 | 0% |
| HomePage (User view) | 🔶 | 85% |
| Routing | 🔶 | 40% |
| Working Navbar | 🔶 | 70% |
| Footer | 🔶 | 0% |
| Reservation Query and Creation Flow | ✅ | 100% |
| Restaurant Search by ZipCode E2E Flow | ✅ | 100% |
| React Project Set Up | ✅ | 100% |
| Configure Backend with Database | ✅ | 100% |
| CI Pipeline for Spring backend | ✅ | 100% |
| Restaurants GET API for all Restaurants | ✅ | 100% |
| AWS RDS PostgreSQL Environment Setup | ✅ | 100% |


## Current Project Status Summary:   GREEN / AMBER / RED

10/31/23 status: created UserRole and Authentication framework for the backend; leveraging token based authentication for now. Enabled whitelisting and blacklisting API endpoints based on which user is accessing it. Also updated logic for Restaurant Reservation queries – reservations appear unavailable for a given time slot if and only if the capacity of the restaurant is exhausted for a given party size. Created POST request for making a Reservation. Enabled CD for the backend to AWS.

## Team Status Summary:
The team has planned to work on two major features concurrently. First is the AppUser authentication and authorization flow for Restaurant Staff (Manager, Wait staff etc) login. Second, we are working to finalize the E2E flow for a customer searching for a Restaurant and making a reservation for that restaurant. We are continuing to write unit tests, working on the frontend and making necessary refactoring as our business logic changes. For now, we have not deployed the frontend, but will look at that as soon as a deliverable feature is ready.

## Team Goals for the upcoming week: 
- Create first iteration of AppUser Authentication / Login
- Connect frontend Restaurant Reservation form modal to the backend
- Customer shall be able to make a reservation.
- Create APIs for login screen, user authentication and authorization
- Create basic layout for AppUser (Manager, staff) dashboards


## Individual Team Member Status:

* **Luis**: Working the fronted, was able to connect the POST API for the reservation system. Reservation system from the customer side is fully functioning
    
  **Next week:** work on private routes, that will allow the user when they login to be redirected to their specific route. Also only authenticated users should be able to access restaurant routes. 

* **Habib**: Implemented Reservation POST request; updated business logic to fetch unavailable times for Reservations; enabled continuous delivery to AWS EBS

  **Next week:** Contribute to frontend, help out wherever necessary on the backend.

* **Nikhil**: Worked on user authorities, Implemented Swagger documentation, Worked on some database changes and working on unit test.

  **Next week:** create Apis for manager screen, staff screen, create Apis for ordering food APIs and Logic.

* **Jaiminkumar**: Working on basic layout for App User (Manager dashboard).

  **Next week:** Contributed to Making a Page for Manager Login/ Restaurant manager view, Contribute to Frontend!

* **Ameya:** Updated the login logic to check hot the user role in the response and redirect the user to the relevant dashboard. Also created various dashboards for various roles. Working on Reservation table for waiter view along with Jaiminkumar.
  
  **Next week:** Keep working on various dashboards for various roles.

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (Luis, Nikhil, Habib, Ameya, Jaiminkumar) 10/25/2023
* The team discussed the Sprint goals and added the necessary tickets to the project backlog and board.


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments