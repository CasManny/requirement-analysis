# Requirement Analysis in Software Development  

This repository explores **Requirement Analysis**, a critical phase in the **Software Development Lifecycle (SDLC)**.  

Requirement Analysis involves gathering, analyzing, and defining the needs and expectations for a software product. Its purpose is to ensure that all stakeholders share a clear and mutual understanding of **what the system should do** and **how it should perform**.  

By breaking down this process, the repository highlights how effective requirement analysis lays the foundation for successful project planning, design, and implementation. 

## What is Requirement Analysis?

* Requirement Analysis is a critical phase in the software development lifecycle (SDLC) where the project team gathers, analyzes, and defines the requirements of the software product to be developed. This process ensures that all stakeholders have a clear and mutual understanding of what the system should do and how it should perform.


### Why is Requirement Analysis Important?
* Clarity and Understanding: It helps in understanding what the stakeholders expect from the software, reducing ambiguity.

* Scope Definition: Clearly defines the scope of the project, which helps in preventing scope creep.

* Basis for Design and Development: Provides a solid foundation for designing and developing the system.

* Cost and Time Estimation: Facilitates accurate estimation of project cost, resources, and time.

* Quality Assurance: Ensures that the final product meets the specified requirements, leading to higher customer satisfaction.

### Key Activities in Requirement Analysis  

- **Requirement Gathering 📝**  
  - Collect information from stakeholders, especially end-users, to understand core functionalities.  
  - Techniques:  
    - Workshops  
    - Questionnaires  
    - Stakeholder interviews  

- **Requirement Elicitation ✍️**  
  - Draw out detailed requirements using interactive techniques.  
  - Methods:  
    - **Brainstorming:** Generate ideas and capture diverse requirements.  
    - **Focus Groups:** Hold discussions with selected stakeholders for in-depth insights.  
    - **Prototyping:** Build mockups to help stakeholders visualize and refine requirements.  

- **Requirement Documentation 📚**  
  - Record gathered requirements in a clear and structured format.  
  - Practices:  
    - **Requirement Specification Document:** Lists all functional and non-functional requirements.  
    - **User Stories:** Describe functionalities from the user’s perspective.  
    - **Use Cases:** Use case diagrams/narratives showing interactions between users and the system.  

- **Requirement Analysis and Modeling 📊**  
  - Analyze requirements for clarity, feasibility, and impact.  
  - Activities:  
    - **Requirement Prioritization:** Rank requirements by importance and project impact.  
    - **Feasibility Analysis:** Assess against technical, financial, and time constraints.  
    - **Modeling:** Use diagrams (DFDs, ERDs) to visualize and analyze requirements.  

- **Requirement Validation ✅**  
  - Ensure documented requirements meet stakeholder needs and are ready for implementation.  
  - Steps:  
    - **Review and Approval:** Validate accuracy and completeness with stakeholders.  
    - **Acceptance Criteria:** Define measurable conditions each requirement must satisfy.  
    - **Traceability:** Create traceability matrices to ensure coverage in design, development, and testing. 



### Types of Requirements  

- **Functional Requirements ⚙️**  
  - **Definition:** Describe *what* the system should do.  
  - **Examples:** User authentication, property search, booking system, user registration.  
  - **Key Functional Requirements:**  
    - **Search Properties:** Users should be able to search based on criteria such as location, price, and availability.  
    - **User Registration:** New users can create accounts with personal details and login credentials.  
    - **Property Listings:** Display properties with essential details and images.  
    - **Booking System:** Users can book properties, view booking details, and manage bookings.  
    - **User Authentication:** Secure login and registration process.  

- **Non-functional Requirements 🛡️**  
  - **Definition:** Describe *how* the system should perform.  
  - **Examples:** Performance, security, scalability, usability, reliability.  
  - **Key Non-functional Requirements:**  
    - **Performance:** Pages should load within 2 seconds and support up to 1000 concurrent users.  
    - **Security:** Data encryption, secure login, and protection against common vulnerabilities.  
    - **Scalability:** Ability to scale horizontally to handle increased traffic.  
    - **Usability:** Intuitive UI/UX for easy navigation and task completion.  
    - **Reliability:** 99.9% uptime with quick recovery from failures.



### Use Case Diagrams 🎭  

**What are Use Case Diagrams?**  
Use Case Diagrams are a type of behavioral diagram defined in UML (Unified Modeling Language) that visually represent how users (actors) interact with a system. They describe the system’s functionality from the user’s perspective and illustrate the relationships between actors and use cases.  

**Benefits of Use Case Diagrams:**  
- Provide a clear overview of system functionality.  
- Help stakeholders and developers understand user interactions.  
- Simplify communication by using easy-to-understand visuals.  
- Identify the boundaries of the system and its external actors.  
- Serve as a foundation for creating detailed requirements and test cases.  

---

**Use Case Diagram: Booking System**  

Actors:  
- **User**: Browses, registers, searches properties, books, and makes payments.  
- **Admin**: Manages property listings, user accounts, and bookings.  
- **Payment Gateway**: Handles secure payments and transactions.  

Use Cases:  
- Register/Login  
- Search Properties  
- View Property Details  
- Book Property  
- Make Payment  
- Receive Confirmation  
- Manage Listings (Admin)  
- Manage Bookings (Admin)  

📌 Below is the use case diagram for the booking management system:  

![Booking System Use Case Diagram](./alx-booking-uc.png)  





### Acceptance Criteria ✅  

**Importance of Acceptance Criteria**  
Acceptance criteria are the predefined conditions that a software product or feature must meet to be accepted by stakeholders. They serve as a bridge between requirements and testing by:  
- Ensuring clarity and alignment between stakeholders, developers, and testers.  
- Providing measurable standards to validate that requirements are met.  
- Helping avoid misunderstandings about the scope of a feature.  
- Acting as the basis for test cases and quality assurance.  

---

**Example: Checkout Feature in a Booking Management System**  

*Acceptance Criteria:*  
- Users must be able to view a summary of their booking (property details, dates, price, and total amount).  
- The system must allow secure payment via credit card, debit card, or digital wallet.  
- Payment processing should not take longer than **5 seconds**.  
- Users should receive a booking confirmation message on-screen after successful payment.  
- A confirmation email must be sent automatically with booking and payment details.  
- If payment fails, the user should be notified immediately with options to retry or change the payment method.  
- All sensitive data (e.g., card details) must be encrypted and handled securely according to industry standards (e.g., PCI DSS).  
