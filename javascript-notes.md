# Software Development Life Cycle (SDLC)

The Software Development Life Cycle (SDLC) is a structured process for planning, building, testing, deploying, and maintaining software.

## 1. Planning

- Define the project's purpose, goals, and scope.
- Identify the problem the application intends to solve.
- Determine the target users and expected outcomes.
- Identify potential constraints, risks, and resources.

## 2. Requirement Analysis

- Identify functional requirements (what the application must do).
- Identify non-functional requirements (performance, security, usability, maintainability, etc.).
- Define the expected behavior and limitations of the application.
- Break requirements into smaller, manageable tasks.

## 3. Design and Architecture

- Plan the application's structure and architecture.
- Define how different components and modules communicate.
- Determine data structures, storage solutions, and application workflows.
- Design the user interface and user experience.
- Establish coding conventions and development standards.

## 4. Coding / Implementation

- Translate the design and requirements into working code.
- Follow established coding conventions and architectural decisions.
- Keep modules and functions focused on specific responsibilities.
- Implement features incrementally.

## 5. Testing and Quality Assurance (QA)

- Verify that individual functions and components work as expected.
- Test how different modules interact.
- Test edge cases, invalid inputs, and unexpected behavior.
- Identify and fix bugs.
- Ensure that changes do not break existing functionality.

## 6. Deployment

- Prepare the application for production.
- Configure the production environment.
- Deploy the application and verify that it works as expected.
- Monitor the initial deployment for unexpected issues.

## 7. Maintenance

- Fix bugs discovered after deployment.
- Improve performance, security, and reliability.
- Refactor code when necessary.
- Add or improve features as requirements evolve.

---

# Development Conventions and Principles

## 1. Naming Conventions

Use consistent naming conventions to make code predictable and readable.

| Element                               | Convention       | Example          |
| ------------------------------------- | ---------------- | ---------------- |
| Variables                             | camelCase        | `quoteRecord`    |
| Functions                             | camelCase        | `getQuote()`     |
| Object keys                           | camelCase        | `dateAdded`      |
| Classes / Constructors                | PascalCase       | `QuoteModel`     |
| Constructor functions used with `new` | PascalCase       | `new Quote()`    |
| File names                            | kebab-case       | `quote-model.js` |
| True constants                        | UPPER_SNAKE_CASE | `MAX_QUOTES`     |

## 2. Function Conventions

- Use function declarations for named operations, reusable helpers, and methods that represent standalone responsibilities.
- Use arrow functions for callbacks, short expressions, and operations passed to other functions.
- Prefer object parameters and destructuring when a function accepts multiple related arguments.
- Use arrays when the operation naturally expects a collection of values.
- Avoid passing multiple positional arguments when an object parameter would make the function easier to understand.
- Keep functions focused on one responsibility.
- Avoid functions that perform multiple unrelated operations.
- Avoid tightly coupled functions that depend unnecessarily on each other's internal implementation.

## 3. CSS and Styling Conventions

Use appropriate CSS units depending on the purpose of the element.

| Unit  | Intended use                                      |
| ----- | ------------------------------------------------- |
| `rem` | Font sizes and scalable spacing                   |
| `%`   | Relative dimensions and layouts                   |
| `vw`  | Viewport-relative widths and full-screen sections |
| `px`  | Borders and fine visual details                   |

- Prefer responsive units where appropriate.
- Avoid unnecessarily fixed dimensions.
- Keep layout, spacing, and typography consistent.

## 4. Data and Immutability

- Avoid directly mutating original objects and arrays.
- Prefer returning new objects or arrays when modifying data.
- Use `structuredClone()` when a deep copy is necessary and the data is compatible with structured cloning.
- Avoid relying on shallow copies when objects contain nested or referenced data that may be modified.
- Shallow copies are acceptable when the data is flat or nested references are intentionally shared.
- Avoid unnecessary cloning when the data does not need to be modified.

## 5. Application Architecture and Separation of Concerns

Separate application data and business logic (Model) from the DOM and user interface (View).

Use the Controller to coordinate communication between the Model and View.

### Model

- Owns application data and business logic.
- Performs operations and enforces business rules.
- Should not depend on the DOM or View.
- Should not be responsible for rendering or detecting DOM events.
- Should expose methods that the Controller can call to perform application operations.

### View

- Handles DOM-related responsibilities.
- Retrieves or receives data needed for rendering.
- Renders and updates the user interface.
- Detects DOM events or changes and reports relevant information to the Controller.
- Should not contain application business logic.
- Should not directly perform database operations.

### Controller

- Coordinates application operations between the Model and View.
- Receives user interactions reported by the View.
- Calls Model methods to perform business operations.
- Calls View methods to render or update the interface.
- Should not duplicate business logic or database responsibilities.
- Should not directly manipulate application data when an appropriate Model method exists.

### Database / Storage Layer

- Handles data persistence and retrieval.
- Provides methods for saving, updating, retrieving, and deleting data.
- Should not contain application business rules.
- Should not depend on the DOM or View.
- Should focus on communicating with the storage mechanism and returning data or operation results.

### Architectural Flow

**User Interaction → View → Controller → Model → Database / Storage**

**Database / Storage → Model → Controller → View → UI Update**

The Controller coordinates the flow, while each layer remains responsible for its own operations.

## 6. General Design Principles

- Follow the Single Responsibility Principle (SRP).
- Keep components and modules loosely coupled.
- Avoid unnecessary dependencies between layers.
- Avoid magic numbers; use named constants instead.
- Prefer explicit and predictable behavior over unnecessary abstractions.
- Keep implementation details within the layer responsible for them.
- Expose only the methods and data that other components need.
- Favor maintainability and readability over premature optimization.
- Refactor when complexity starts making the code difficult to understand or maintain.

---

# Core Architectural Principle

**Keep the View and Controller focused on coordination, the Model responsible for business logic, and the Database responsible for persistence.**

Each layer should do its own job rather than taking over the responsibilities of another layer.

## Component Responsibilities — Internal Thought

| Component      | Its internal thought                                                        |
| -------------- | --------------------------------------------------------------------------- |
| **View**       | "I detect user interactions and invoke the appropriate callbacks."          |
| **Controller** | "I coordinate the operation between the View and Model."                    |
| **Model**      | "I check the data, enforce the rules, and perform the requested operation." |
| **Database**   | "I retrieve and save data so it can persist."                               |

Basic Validations

1. Form: Is the user input valid?
2. Controller: Is the requested action and its input structured correctly?
3. Model: Does the requested quote exist? Are the requested changes valid?
4. Local Storage adapter: Can the stored data be parsed and used?
5. Google Sheets API: Did the server receive a valid request? Did the operation succeed?

## Arrays

1. When using Rest and Spread in functions:
2. Rest is used in function definition as a parameter
3. While Spread is used in a function call as an argument
4. In short: Params - Rest | Args - Spread
