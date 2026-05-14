# SOLID Principles (Assignment4)

This project is a set of small exercises (katas) organized by the SOLID design principles. Each topic is implemented as a separate Maven module under `Assignment4/`.

## Repository structure

- `Assignment4/`
  - `srp/` — Single Responsibility Principle
  - `ocp/` — Open/Closed Principle
  - `lsp/` — Liskov Substitution Principle
  - `isp/` — Interface Segregation Principle
  - `dip/` — Dependency Inversion Principle

## SOLID overview (quick refresher)

- **S (SRP)**: A class should have one reason to change.
- **O (OCP)**: Software entities should be open for extension, but closed for modification.
- **L (LSP)**: Subtypes must be substitutable for their base types.
- **I (ISP)**: Clients should not be forced to depend on interfaces they do not use.
- **D (DIP)**: High-level modules should not depend on low-level modules; both should depend on abstractions.

## How to run the tests

From the `Assignment4` folder:

```bash
mvn test
```

To run tests for a specific module, you can also `cd` into it and run `mvn test` there (e.g., `cd Assignment4/srp && mvn test`).

## Requirements

- Java (configured in the Maven project)
- Maven

