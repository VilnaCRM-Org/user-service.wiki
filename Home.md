# Overview of User Service

## What Is User Service?

The VilnaCRM User Service is designed to manage user accounts and authentication within the VilnaCRM ecosystem. It provides essential functionalities such as user registration, authentication, and profile management, ensuring seamless integration with other components of the CRM system.

## What is User Service for?

User Service is a fully functional microservice designed to manage user registration and authentication within a modern PHP application ecosystem. It serves as a critical component in any system requiring user management capabilities, providing a secure and scalable solution for handling user data and authentication processes.

This service is particularly beneficial for applications that need to:

- **Register new users**: Offering a streamlined and customizable registration process.
- **Authenticate users**: Securely managing user logins with multiple OAuth grants.
- **Integrate with other services**: Easily connecting with other microservices or external systems for a cohesive ecosystem.

By leveraging the User Service, developers and organizations can significantly reduce the time and effort required to implement robust user management functionality, allowing them to focus on developing the unique features of their applications.

## What design principles underlie User Service?

UserService is built on several key design principles:

- **Hexagonal Architecture**: Ensures the separation of concerns by isolating the core logic of the application from external influences.
- **Domain-Driven Design**: Focuses on the core domain logic, making the system more understandable and flexible.
- **CQRS**: Separates the read and write operations to improve performance, scalability, and security.
- **Modern PHP Stack**: Utilizes the latest PHP features and best practices to ensure a high-quality, maintainable codebase.

## Key Features

- **User Registration**: Facilitates the process of adding new users to the application, including validation and confirmation workflows.
- **Authentication**: Provides robust mechanisms for user authentication, ensuring secure access control.
- **Event-Driven Architecture**: Utilizes an event-driven approach to handle user actions, making the system highly responsive and scalable.
- **Domain-Driven Design**: Incorporates DDD principles, making the service more flexible and aligned with business requirements.
- **Hexagonal Architecture**: Adopts a hexagonal architecture pattern to promote loose coupling and ease of integration with other systems or services.
- **CQRS Principles**: Implements Command Query Responsibility Segregation (CQRS) to separate read and write operations, optimizing performance and scalability.
- **Flexibility**: User Service functionality implemented both with REST API and GraphQL to provide a versatile platform for interacting with it.
- **Localization**: User Service supports both English and Ukrainian languages.

## Code Quality

To maintain a high standard of code quality, User Service includes:

- Static analysis tools, such as PHPInsights and Psalm to help developers ensure code quality, identify potential issues, and enforce best practices in project.
- Testing tools like PHPUnit and Behat for comprehensive test coverage and robustness of PHP application.
- Mutation testing tools represented by Infection, to ensure the quality of tests.
- Load testing tools represented by K6, to ensure optimal performance.
- A built-in docker environment for consistent development and deployment experiences.
- Continuous Integration (CI) checks.

## Architecture Diagram

![structurizr-1-Components_All (1)](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e4feb1bc-5549-4bff-90d4-d898a6de2ca9)


