# Project RestoHub Status Update
# Mid Sprint 2
# Date:  2023-10-17 - 2023-10-24
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| LogIn Page | 🔶 | 35% |
| LogIn Authentication API | 🔶 | 10% |
| Waitress/Waiter view | 🔶 | 0% |
| Restaurant manager view | 🔶 | 0% |
| Bill pdf generator | 🔶 | 0% |
| Payment page | 🔶 | 0% |
| HomePage (User view) | 🔶 | 40% |
| Routing | 🔶 | 40% |
| Working Navbar | 🔶 | 60% |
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

* **Luis**: Working the fronted, was able to create a dropdown in the restaurant search table that allows the user to see extra information on the restaurant.
    
  **Next week:** continue working on the reservation system, which includes fetching the API, based on the users request.

* **Habib**: Implemented Reservation POST request; updated business logic to fetch unavailable times for Reservations; enabled continuous delivery to AWS EBS

  **Next week:** Contribute to frontend, help out wherever necessary on the backend.

* **Nikhil**: Created a login API that sends back Jwt token, Added jwt authentication and configured spring security.. Worked on some database changes, working on unit test and Swagger API documentation

  **Next week:** look into front end changes for token based authentication, create Apis for manager screen, create Apis for ordering food APIs and Logic.

* **Jaiminkumar**: Working on basic layout for AppUser (Manager dashboard).

  **Next week:** Contribute to Making a Page for Manager Login/ Restaurant manager view, Contribute to Frontend!

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (Luis, Nikhil, Habib, Ameya, Jaiminkumar) 10/21/2023
* The team discussed the Sprint goals and added the necessary tickets to the project backlog and board.


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments