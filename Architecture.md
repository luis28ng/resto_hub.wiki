# Overview
The Portfolio Management System is a cloud-based platform built on the MERN stack, leveraging React for a dynamic front-end, Node.js with Express for a robust back-end, and MongoDB for flexible data storage. Deployed on Amazon AWS, the system offers scalable file storage via S3, secure authentication using Auth0, and automated CI/CD pipelines through GitHub Actions. Security is reinforced with AWS WAF and data encryption, ensuring a secure, scalable, and user-friendly environment for users to create and manage their online portfolios and resumes.

# Technology Stack

##Frontend:
- React: For building the user interface and providing a dynamic, responsive experience.
- HTML/CSS: For structuring and styling the web pages.
- JavaScript (ES6+): For scripting and client-side logic.
##Backend:
- Node.js: For handling server-side logic and building scalable applications.
- Express: A web framework for Node.js to create RESTful APIs and manage server-side operations.
##Database:
- MongoDB (on Amazon EC2): Deployed on an EC2 instance, providing flexible and scalable database management with manual setup and maintenance.
##File Storage:
- Amazon S3: For storing and managing media assets like images, videos, and documents.
##Authentication & Authorization:
- Auth0: For secure user authentication and role-based access control.
##Deployment & DevOps:
- AWS Elastic Beanstalk: For deploying and managing the application in a scalable environment with automatic load balancing and scaling.
- GitHub Actions: For automating CI/CD pipelines, testing, and deployment.
##Security:
- AWS WAF (Web Application Firewall): For protecting the application from web exploits and attacks.
- AWS KMS (Key Management Service): For encrypting data at rest.
- HTTPS/TLS: For securing data in transit.

## Tools


## Infrastructure
**Cloud Hosting Service:** AWS <br>
**CI/CD Pipelines:** GitHub Actions <br>

# Solution Design
## 1. Context View
## 2. Container View

# Non-Functional Requirements

**Performance:**
- The system should handle up to 10,000 concurrent users without significant performance degradation.
- Page load times should be under 2 seconds for a standard user portfolio.
- Database queries should be optimized to return results within 500 milliseconds.
**Scalability:**
- The system should scale horizontally to accommodate an increasing number of users and portfolios.
- Elastic Beanstalk and EC2 instances should automatically scale based on traffic and load.
**Availability:**
- The system should maintain 99.9% uptime, with redundancy and failover mechanisms in place.
- Implement multi-AZ deployments for high availability of both application and database services.
**Security:**
- All data in transit must be encrypted using HTTPS/TLS.
- Data at rest should be encrypted using AWS KMS for MongoDB and S3.
- Implement robust authentication and authorization mechanisms to prevent unauthorized access.
**Usability:**
- The user interface should be intuitive and accessible, with an emphasis on user experience and ease of use.
- The system should be responsive and functional across various devices and screen sizes.
**Maintainability:**
- The codebase should follow best practices for modularity and readability, allowing for easy updates and bug fixes.
- Implement comprehensive logging and monitoring for error detection and troubleshooting.
**Backup and Recovery:**
- Regular backups of the MongoDB database should be automated and stored securely.
- The system should have a disaster recovery plan to restore functionality within 4 hours of a critical failure.
**Compliance:**
- The system should comply with relevant data protection regulations such as GDPR.
- Ensure that user data handling and storage practices meet industry standards and legal requirements.
**Interoperability:**
- The system should support integration with third-party services such as social media platforms for portfolio sharing.
- Provide APIs for future integrations with other applications or services.
**Cost Efficiency:**
- Optimize resource usage to minimize costs while maintaining performance and scalability.
- Regularly review and adjust AWS resource allocations to avoid unnecessary expenses.

# Assumptions

#### Implementation Assumptions:

1. Stable Infrastructure: It is assumed that the underlying infrastructure (AWS Elastic Beanstalk, EC2 instances, and Amazon DocumentDB) will be stable and reliable, with minimal disruptions or outages that could impact the deployment and performance of the application. <br>
2. User Base: It is assumed that the initial user base will consist of individuals and small businesses looking to create and manage professional portfolios, and the system will be designed to handle this user demographic effectively. <br>
3. Compliance and Regulations: It is assumed that the system will comply with data protection regulations such as GDPR and other relevant legal requirements. Compliance requirements will be integrated into the design and development processes. <br>
4. Integration Points: It is assumed that integration with third-party services (e.g., social media platforms for sharing portfolios) will be straightforward and supported by well-documented APIs and standards, allowing for smooth integration. <br>
5. Technology Stack Stability: It is assumed that the chosen technology stack (React, Node.js, Express, MongoDB on EC2, AWS Elastic Beanstalk, and GitHub Actions) will remain stable and supported throughout the development and operational lifecycle of the system, minimizing the need for major technology changes. <br>

#### Architecture Assumptions:

1. Scalability of AWS Services: It is assumed that AWS Elastic Beanstalk and EC2 will effectively handle scaling requirements, both horizontally and vertically, to accommodate fluctuating traffic and growing user base without significant manual intervention.<br> 
2. High Availability of MongoDB: It is assumed that MongoDB deployed on Amazon EC2 will be configured with redundancy and failover mechanisms to ensure high availability and reliability of the database, minimizing the risk of data loss or downtime.<br>
3. Efficient Load Balancing: It is assumed that AWS Elastic Load Balancer (ELB) integrated with Elastic Beanstalk will efficiently distribute incoming traffic across multiple instances, ensuring optimal performance and preventing any single point of failure.<br>
4. Security Measures: It is assumed that all security measures, including AWS WAF, encryption using AWS KMS, and HTTPS/TLS, will be properly configured and maintained to protect user data and application integrity from unauthorized access and attacks.<br>
5. Data Integrity and Backup: It is assumed that data integrity will be maintained through regular backups and monitoring, and that disaster recovery plans will be in place to restore the system and data quickly in case of any critical failures or data corruption.<br>


