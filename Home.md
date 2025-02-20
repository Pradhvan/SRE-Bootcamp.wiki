## Welcome to the SRE-Bootcamp wiki!

All code here are tagged based on certain milestones from the [One2N | SRE Bootcamp](https://one2n.io/sre-bootcamp/sre-bootcamp-exercises). 

The only difference here is that the problem statement of [exercise](https://one2n.io/sre-bootcamp/sre-bootcamp-exercises/1-create-a-simple-rest-api) is changed to 👇🏾 


### **Tales of a Fourth Grade API**

A company is developing a cloud-based **Student Management System** as a service for elementary schools across the country. This system will allow **faculty, staff, and student parents** to track and manage student activities efficiently. The company aims to differentiate itself from competitors by emphasizing **flexibility, configurability, and security**—especially in light of recent security breaches affecting other providers.

The goal of this assignment is to **build a REST API** for core student management operations.

## **Functional Requirements**

The REST API should provide the following functionalities:

1. **Student Management:**

   - Add a new student
   - Retrieve all students
   - Retrieve a student by ID
   - Update existing student information
   - Delete a student record

2. **Attendance Tracking:**

   - Record student absences, tardies, and excuses (entered by parents, faculty, or staff)

3. **Grade & Assignment Management:**

   - Track student grades and assignments (both completed and due)

4. **Parent-Teacher Communication:**

   - Provide an endpoint to support parent-teacher forums

5. **Reports & Monitoring:**

   - Generate reports on student activities
   - Provide a **/healthcheck** endpoint for system monitoring

## **Technical Expectations**

- **Language & Framework:** Use any of the following:

  - **Golang** with Gin
  - **Java** with Spring Boot
  - **Python** with Flask/Django
  - **Node.js** with Express
  - **Ruby** with Rails

- **Versioning:** API should support versioning (e.g., `api/v1/students`)

- **HTTP Standards:** Proper HTTP verbs should be used for CRUD operations.

- **Logging & Monitoring:** API should emit meaningful logs with appropriate log levels.

- **Database:**

  - Implement schema migrations to create necessary tables (e.g., `students`, `attendance`, `grades`)
  - Use environment variables for database configuration (no hardcoded DB URLs)

- **Deployment & SaaS Considerations:**

  - Follow **The Twelve-Factor App** methodology
  - The system should be deployable in a hosting center (e.g., cloud-based infrastructure)
  - Ensure **secure access** to the system, even from playgrounds and classrooms
  - Implement **role-based access control (RBAC)** for different user types (faculty, staff, parents)

- **Testing:**

  - Write unit tests for API endpoints
  - Try to have the code coverage above 60%. 

## **Repository & Deliverables**

- Create a **public GitHub repository** containing:
  - `README.md` with setup instructions
  - A dependency management file (`go.mod`, `requirements.txt`, `pom.xml`, etc.)
  - **Makefile** to build and run the API locally
  - Postman collection for API testing

## **Overall Criteria for Evaluation**

- Use any of **Go, Java, Ruby, or Python** to write your code.
- Add **unit tests** for all stories and functions.
- Write **clean and readable code**.
- Follow **coding standards and guidelines**.
- Treat it as **production-quality code**, implementing best practices where possible.

## **Further Reading**

- [The Twelve-Factor App](https://12factor.net/)
- [Best Practices for REST API Design](https://restfulapi.net/)
- [Readme-Driven Development](https://tom.preston-werner.com/2010/08/23/readme-driven-development.html)

---

Good luck! 🚀 