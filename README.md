
# Authentication Backend

A Flask-based authentication and registration system exploring software architecture, SOLID principles, and design patterns.

## Overview

This project implements a user authentication and registration system with separate modules for customers and employees.

The application provides authentication forms, input validation, JWT token generation, and dedicated endpoints for each user type.

Developed as an academic project at the National Institute of Telecommunications (Inatel), it explores modular software architecture, separation of responsibilities, and maintainability.

## Features

- Customer registration and authentication.
- Employee registration and authentication.
- Dedicated routes for each user type.
- Input and email validation.
- Password confirmation and minimum length validation.
- JWT token generation.
- Authentication error handling.
- Shared user models and form logic.
- HTML templates for authentication interfaces.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Web framework | Flask |
| Authentication | JWT |
| Frontend | HTML |
| Architecture | Modular, service-oriented design |
| Design principles | SOLID |

## Architecture

The application separates shared authentication components from customer-specific and employee-specific functionality.

```mermaid
flowchart TD
    U[User] --> A[Flask Application]
    A --> C[Customer Module]
    A --> E[Employee Module]
    C --> S[Shared Authentication Components]
    E --> S
    S --> J[JWT Helper]
    C --> T[HTML Templates]
    E --> T
```

### Service-Oriented Architecture

Service-Oriented Architecture (SOA) encourages the organization of software into components with well-defined responsibilities and interfaces.

The separation between customer and employee authentication illustrates how the system could evolve toward independently managed services.

The main architectural objectives are:

- Reusability.
- Interoperability.
- Maintainability.
- Extensibility.
- Scalability.

The current modular structure provides a foundation for exploring these concepts without requiring independently deployed services.

### SOLID Principles

The project explores the five SOLID principles as guidelines for maintainable software design.

| Principle | Application |
| --- | --- |
| Single Responsibility | Separate authentication, registration, validation, and routing responsibilities. |
| Open/Closed | Allow new authentication methods to be introduced with minimal changes to existing components. |
| Liskov Substitution | Preserve expected behavior when extending shared user abstractions. |
| Interface Segregation | Keep user-specific responsibilities separated. |
| Dependency Inversion | Encourage dependencies on abstractions rather than concrete implementations. |

These principles guide the architectural design and potential future improvements.

## Design Patterns

The project documentation explores three design patterns and their potential applications within the authentication system.

| Pattern | Category | Potential Application |
| --- | --- | --- |
| Singleton | Creational | Centralized management of authentication token operations. |
| Strategy | Behavioral | Interchangeable authentication methods, such as password-based and token-based authentication. |
| Adapter | Structural | Integration with external authentication providers, such as OAuth services. |

These patterns represent architectural design proposals and extension opportunities rather than a claim that every pattern is fully implemented.

## Getting Started

### Prerequisites

- Python 3
- Git
- pip

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/authentication-backend.git
cd authentication-backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux and macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Run the Application

Start the Flask application:

```bash
python run.py
```

Access the application at:

http://127.0.0.1:5000

## API Documentation

### Base URL

```text
http://127.0.0.1:5000
```

The documented authentication endpoints accept form-encoded request bodies.

```http
Content-Type: application/x-www-form-urlencoded
```

### Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/employee-signin` | Authenticate an employee |
| POST | `/employee-signup` | Register an employee |
| POST | `/customer-signin` | Authenticate a customer |
| POST | `/customer-signup` | Register a customer |

### Employee Authentication

#### Sign In

```http
POST /employee-signin
```

| Parameter | Description |
| --- | --- |
| `employee_id` | Employee identifier |
| `password` | Employee password |

Example request:

```bash
curl -X POST http://127.0.0.1:5000/employee-signin \
  -d "employee_id=12345" \
  -d "password=example-password"
```

#### Sign Up

```http
POST /employee-signup
```

| Parameter | Description |
| --- | --- |
| `username` | Employee username |
| `email` | Employee email address |
| `employee_id` | Employee identifier |
| `password` | Account password |
| `confirm_password` | Password confirmation |

### Customer Authentication

#### Sign In

```http
POST /customer-signin
```

| Parameter | Description |
| --- | --- |
| `username` | Customer username |
| `password` | Customer password |

Example request:

```bash
curl -X POST http://127.0.0.1:5000/customer-signin \
  -d "username=example-user" \
  -d "password=example-password"
```

#### Sign Up

```http
POST /customer-signup
```

| Parameter | Description |
| --- | --- |
| `username` | Customer username |
| `email` | Customer email address |
| `password` | Account password |
| `confirm_password` | Password confirmation |

### Documented Response Codes

| Status | Description |
| --- | --- |
| `200 OK` | Successful authentication or registration |
| `400 Bad Request` | Invalid registration data |
| `401 Unauthorized` | Invalid authentication credentials |
| `409 Conflict` | User already exists |

Successful authentication may redirect users to another page.

These response codes follow the original project documentation.

## Input Validation

Registration forms include validation for:

- Required user information.
- Valid email addresses.
- Password confirmation.
- Minimum password length of six characters.

Authentication forms validate submitted credentials and provide error messages when authentication fails.

The authentication interfaces also include navigation between sign-in and registration pages.

## Project Structure

```text
authentication-backend/
├── app/
│   ├── common/
│   │   ├── user_model.py
│   │   ├── user_signin_form.py
│   │   └── user_signup_form.py
│   ├── customer/
│   │   ├── services/
│   │   │   ├── form_validations.py
│   │   │   ├── signin_form.py
│   │   │   └── signup_form.py
│   │   ├── model.py
│   │   └── routes.py
│   ├── employee/
│   │   ├── services/
│   │   │   ├── form_validations.py
│   │   │   ├── signin_form.py
│   │   │   └── signup_form.py
│   │   ├── model.py
│   │   └── routes.py
│   ├── home/
│   │   └── routes.py
│   ├── templates/
│   │   ├── base.html
│   │   ├── customer_signin.html
│   │   ├── customer_signup.html
│   │   ├── employee_signin.html
│   │   ├── employee_signup.html
│   │   └── home.html
│   ├── __init__.py
│   └── jwt_helper.py
├── .gitignore
├── config.py
├── requirements.txt
├── run.py
├── setup.cfg
└── README.md
```

| Component | Responsibility |
| --- | --- |
| `common/` | Shared user models and authentication form logic |
| `customer/` | Customer-specific models, validation, services, and routes |
| `employee/` | Employee-specific models, validation, services, and routes |
| `home/` | Demonstration home page routes |
| `templates/` | Authentication and registration interfaces |
| `jwt_helper.py` | Authentication token generation |
| `config.py` | Application configuration |
| `run.py` | Application entry point |

## Architecture Documentation

The following diagrams were created during the original development of the project.

### Architectural Design

![Architectural design](https://github.com/user-attachments/assets/75eaed4a-c14b-44c3-9261-bef8155bb09c)

### Activity Diagram

![Activity diagram](https://github.com/user-attachments/assets/1ee42a53-f13f-43cb-9f1d-4606b27e927a)

### Class Diagram

![Class diagram](https://github.com/user-attachments/assets/dcffc968-b256-4cf8-bc18-2dc6c5f68856)

### Project Presentation

[Software Architecture — Original Presentation](https://github.com/user-attachments/files/17639491/Apresentacao.Arq.Software.pptx)

## Security Considerations

This project was developed for academic and educational purposes.

Before production deployment, the authentication system should be reviewed for:

- Secure password hashing and storage.
- Strong password requirements.
- JWT expiration and secret management.
- Session and token security.
- Rate limiting.
- Protection against common web vulnerabilities.
- Secure application configuration.
- HTTPS enforcement.

These considerations represent production requirements rather than confirmed features of the current implementation.

## Academic Context

- Institution: National Institute of Telecommunications (Inatel)
- Focus: Software architecture and authentication systems
- Concepts: SOA, SOLID, design patterns, modular architecture, and separation of responsibilities

## References

- [Python](https://www.python.org/)
- [Flask](https://flask.palletsprojects.com/)
- [JSON Web Tokens](https://jwt.io/)
