# Overview
Our system looks to facilitate the customer’s experience, while also automating the restaurant's everyday activities. This system will facilitate the reservation system between the customer and the different restaurants affiliated with us. Our main goal is to transform the way restaurants operate and elevate the dining experience in the digital age. The restaurant’s affiliated with us will have an application that will help them with their everyday transactions, and will help manage their business in a more efficient way. While the customers will have access to see all the available restaurants in their area. 

# Technology Stack
## Languages
- Java
- SQL
- JavaScript
- HTML/CSS
- yaml

## Tools
**Backend Technologies:** Spring Boot, Postgres <br>
**Frontend Technologies:** React JS, Bootstrap/Tailwind for frontend components <br>
**Testing:** JUnit (Backend testing), Jest (Frontend testing), Selenium (Automation testing) <br>
**Project Management:** GitHub Issues/Projects <br>

## Infrastructure
**Cloud Hosting Service:** AWS <br>
**CI/CD Pipelines:** GitHub Actions <br>

# Solution Design
![](https://github.com/luis28ng/resto_hub/blob/main/wiki_images/C4%20Model_%20Restaurant%20Management%20System.jpeg)
## 1. Context View
![](https://github.com/luis28ng/resto_hub/blob/main/wiki_images/C4%20Model_%201.%20Context%20Diagram.jpeg)
## 2. Container View
![](https://github.com/luis28ng/resto_hub/blob/main/wiki_images/C4%20Model_%202.%20Container%20Diagram.jpeg)

# Non-Functional Requirements

**Accessibility:** The User Interface shall comply with W3C accessibility standards to allow different types of users to easily use the restaurant reservation system features.  <br>
**Availability:** The system shall retain 99% uptime by having several redundant servers to maintain operational availability if one geographical server experiences issues. <br>
**Performance:** The system should be able to perform under high demand and be able to sustain large amounts of data. <br>
**Quality:** The system shall pass through rigorous static, integration and end-to-end tests to ensure high quality and functional correctness. <br>
**Scalability:** The system should be able to adapt to any type of business needs. No matter if it's been run by a huge corporation or a small local business. <br>
**Testability:** The system should be able to properly pass or fail any testing situation. <br>
**Usability:** Any user should be able to use the system, meaning that the system should be user friendly. <br>
**Security:** The system should be able to maintain the user’s information secure from any malicious intent.<br>

# Assumptions

#### Implementation Assumptions:

1. Restaurants will always have capacity in multiples of 4 (table size). Customers can make reservations for 1 <= groupSize <= 4. When a reservation is made, decrement the capacity by 4. <br>
2. Assume that all participating restaurants are operational between fixed times (eg. 12pm to 9pm).<br>
3. Assume all patrons will make a reservation exactly for one hour at a restaurant.<br>
4. Customers do not need to create an account to make reservations. Just a phone number (for restaurant contact etc). <br>
5. Customers are only allowed to make reservations one week in advance (one week from current date time).<br>


#### Architecture Assumptions:
1. This application is only available to certain US geographical locations and will not be able to scale to meet the needs of customers/users worldwide.<br>

