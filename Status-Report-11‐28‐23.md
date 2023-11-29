# Project RestoHub Status Update
# Mid Sprint 3
# Date:  2023-11-16 - 2023-11-28
## Major Project Feature Summary:

| Status | Symbol | 
|:--|:--|
| Completed | ✅ |
| In Progress | 🔶 |
| Pending | ⛔️ |


**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
|:--|:--|:-- |
| LogIn Page | ✅ | 100% |
| LogIn Authentication API |✅ | 100% |
| Reservation Query and Creation Flow | ✅ | 100% |
| Restaurant Search by ZipCode E2E Flow | ✅ | 100% |
| Integrate Email Service for Communication | ✅ | 100% |
| Configure Backend with Database | ✅ | 100% |
| CI Pipeline for Spring backend | ✅ | 100% |
| Restaurants GET API for all Restaurants | ✅ | 100% |
| AWS RDS PostgreSQL Environment Setup | ✅ | 100% |
| Reservation Staff View - GET Reservations for Date Range | ✅ | 100% |
| User Authorization | 🔶 |95% |
| Restaurant manager view | 🔶 | 80% |
| Bill pdf generator | 🔶 | 80% |
| Reservation Staff View - UPDATE Reservations for Customer Check-In | 🔶 | 75% |
| Placing Food Order | 🔶 | 80% |
| Producing Final Bill | 🔶 | 80% |
| HomePage (User view) | 🔶 | 90% |
| Routing | 🔶 | 90% |
| Working Navbar | 🔶 | 90% |
| Payment page | 🔶 | 0% |
| Waitress/Waiter view | 🔶 | 80% |

## Current Project Status Summary:   GREEN / AMBER / RED

11/28/23 status: Most of the major features are on their final stages of developing. The team continues to do testing and refactoring to the already existing code.

## Team Status Summary:
The team was able to finish most of the backend stuff, while also work on the customer order view, which is intended to be used by the restaurant staff to add/update/remove items from the customer's bill. 

## Team Goals for the upcoming week: 
- Continue working on Customer order view.
- Continue working on basic layout for AppUser (Manager, staff) dashboards.
- Deployment of the application
- Work on the CSS


## Individual Team Member Status:

* **Luis**: Worked on the frontend refactoring and testing to find any bugs that may be present
    
  **Next week:** Continue working on the frontend, continue refactoring, and deploy the application

* **Habib**: Finished Reservation Checkin API; Implement ReCaptcha on the Reservation flow; clean up workflows for separate branches; fix bug for date

  **Next week:** Contribute to frontend, deploy frontend to AWS

* **Nikhil**: Finished these items: email service with unique code, pdf generation, handle menu items, orders and billing.

  **Next week:** Work on the UI, look into payment methods.

* **Jaiminkumar**: The authServices have undergone a refactoring process to enhance the division of concerns, facilitating seamless integration of additional authentication services in the future. Furthermore, significant improvements have been applied to the staffdashboard to efficiently manage checked-in customers and orders. This enhancement is realized through the utilization of a CustomerTable, empowering users to not only observe customer details but also to effortlessly initiate, modify, and cancel orders, all orchestrated in conjunction with Ameya.

  **Next week:** Working with ameya on refactoring the code.

* **Ameya:** Factored out the authServices to help in separation of concerns and make it easier to integrate other auth services in the future. Also updated the staffdashboard to handle checked-in customers and orders. This is implemented via a CustomerTable that allows to view customers, add, edit and cancel orders along with Jaiminkumar.
  
  **Next week:** Keep working on Refactoring code and work on pdf generation of orders.

## Past week team activities:

Description of activities in the past week and who was involved

* Working group meeting (Luis, Nikhil, Habib, Ameya, Jaiminkumar) 11/26/2023
* The team discussed the Sprint goals and added the necessary tickets to the project backlog and board.


## Team Project Decisions:
* No changes since last week

## Other Comments:
No other comments