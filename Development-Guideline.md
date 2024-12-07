# Development Guideline

## Overview
This document serves as the primary reference for understanding and contributing to the development project. It provides details about the backend and frontend technology stack, tools, and guidelines for collaborative development.

---

## Technology Stack

### Backend
- **Framework**: Spring Boot 3.4
  - A modern, production-ready framework for building Java-based applications.
- **Data Management**: Spring Data JPA
  - Simplifies database access with a consistent and powerful data layer abstraction.
- **Web Layer**: Spring Web
  - Provides RESTful web services and supports robust API development.

### Frontend
- **Library**: React 18.3
  - A popular JavaScript library for building user interfaces using a component-based architecture.
- **Styling**: TailwindCSS 3.4.16
  - A utility-first CSS framework for rapidly designing custom and responsive UIs.
- **Component Library**: ShadCN (Headless)
  - A collection of headless, accessible, and customizable UI components for React.

---

## Project Structure

### Backend Structure
- **`src/main/java`**
  - Contains application logic and business code.
  - Organize by feature or layer (e.g., `controller`, `service`, `repository`).
- **`src/main/resources`**
  - Houses application configuration files like `application.yaml`.
- **Database Configurations**
  - Spring Data JPA handles ORM mappings. Update `application.yaml` for database settings.

### Frontend Structure
- **`src`**
  - Contains all React components, pages, and assets.
- **TailwindCSS Configuration**
  - TailwindCSS is configured via the `tailwind.config.js` file.
- **ShadCN Integration**
  - Import and customize headless components as needed for your project.

---

## Getting Started

### Backend Setup
1. **Prerequisites**:
   - Install Java 21.
   - Install Maven.

2. **Steps**:
   - Clone the repository: `git clone <repo-url>`
   - Navigate to the backend folder: `cd backend`
   - Run the application: `mvn spring-boot:run`

3. **Testing APIs**:
   - Use tools like Postman or cURL to test endpoints.

### Frontend Setup
1. **Prerequisites**:
   - Install Node.js (LTS version recommended).
   - Install npm.

2. **Steps**:
   - Clone the repository: `git clone <repo-url>`
   - Navigate to the frontend folder: `cd frontend`
   - Install dependencies: `npm install`
   - Run the application: `npm start dev`

3. **Styling and Components**:
   - Use TailwindCSS classes to design UIs.
   - Integrate ShadCN components where applicable.

---

## Development Guidelines

### Backend Development
- Follow a layered architecture (Controller-Service-Repository).
- Use DTOs (Data Transfer Objects) for API communication.
- Ensure APIs are RESTful and adhere to consistent naming conventions.
- Write unit tests for services and integration tests for APIs.

### Frontend Development
- Use functional components and React hooks.
- Organize components by feature or purpose.
- Use TailwindCSS utility classes for styling.
- Test components using libraries like React Testing Library.

---

## Contribution Guidelines

1. **Branching Model**:
   - Use feature branches for development (`feature/<feature-name>`).
   - Create pull requests for code reviews before merging into `main`.

2. **Code Standards**:
   - Adhere to Java coding standards for backend.
   - Follow the ESLint and Prettier configurations for frontend.

3. **Commit Messages**:
   - Use clear and concise commit messages (e.g., `feat: add login page`).

---

## Useful Links
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://reactjs.org/)
- [TailwindCSS Documentation](https://tailwindcss.com/docs)
- [ShadCN Documentation](https://shadcn.dev)

---

Feel free to update this wiki as the project evolves!


