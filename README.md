# TXP - Backend Engineer Code Challenge

## Vintage Cars Catalog — Live Coding Exercises

During the technical portion of our interview, we will spend **30–35 minutes** pair programming through **three short, focused exercises** centered around a simple **Vintage Cars Catalog Service**.

---

## Domain Model

All three exercises revolve around a `Car` entity with the following properties:

- `Id` (`Guid` or `string` — uniquely identifies a car in the catalog)
- `Make` (`string` — required, e.g., `"Ford"`, `"Porsche"`)
- `Model` (`string` — required, e.g., `"Mustang"`, `"911"`)
- `ManufactureDate` (`DateOnly` or `DateTime` — must be in the past and meet vintage criteria, e.g., at least 25 years old)

---

## Ground Rules & Tips

- **Keep it pragmatic:** You do **not** need a real database use simple in-memory collections thread safe instead.
- **Use built-in features:** Standard libraries, Data Annotations, and built-in DI are preferred over building custom frameworks or heavy abstractions from scratch.
- **Think out loud:** Let us know your trade-offs, assumptions, and why you choose a given approach. Collaboration and responsiveness to feedback matter more than memorizing syntax.
- **Leave room for tests:** Working, testable code with at least one clear unit test beats an unfinished "perfect" architecture.

---

## Exercise 1: In-Memory Repository & Dependency Injection

### Context

The Vintage Cars Catalog needs a storage layer for cars that currently keeps data in memory, but is designed so it can later be replaced with a persistent database without changing the rest of the application.

### Tasks

1. Define an `ICarRepository` interface and an `InMemoryCarRepository` implementation supporting:
   - Add a car
   - Get a car by `Id`
   - Update an existing car

---

## Exercise 2: Request Contracts & Multi-Field Validation

### Context

Clients interact with the catalog via HTTP endpoints (`POST /cars` to register a vintage car and `PUT /cars/{id}` to update one).

### Validation Rules

- `Make` cannot be null, empty, or whitespace, and must contain at least one valid word/token.
- `Model` cannot be null, empty, or whitespace.
- `ManufactureDate` must be in the past (and represent a vintage vehicle, e.g., manufactured at least 25 years ago).
- **Important:** When multiple fields are invalid, the validation response must report **all** invalid fields at once rather than stopping at the first error.

### Tasks

1. Design the request DTO(s) for adding and updating a car.
2. Implement clean validation logic that checks all rules and returns every validation failure in a clear, structured format.

---

## Exercise 3: Service Logic & Unit Testing

### Context

A `CarCatalogService` coordinates validation and persistence via `ICarRepository` and enforces business rules (such as handling missing cars on update/delete or preventing duplicate entries).

### Tasks

1. Implement one core service method (e.g., `AddCarAsync` or `UpdateCarAsync`) inside `CarCatalogService`
2. Write **at least one unit test** verifying:
   - A happy-path scenario, **and**
   - A validation or "not found" failure scenario.

---