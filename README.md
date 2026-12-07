# Book API

A CRUD REST API for books built with Spring Boot, Spring Data JPA and an in-memory H2 database. Built as a course assignment (Java/Spring course, 2024, week 2).

## Tech stack

- Java 21, Spring Boot 3.2 (Spring Web, Spring Data JPA)
- H2 in-memory database
- Maven (wrapper included)

## Structure

Controller, service, repository and entity layers under `src/main/java/se/dsve/book`. A `Book` has an `id`, `title`, `author` and `isbn`.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/books` | List all books |
| GET | `/api/books/{id}` | Get one book |
| POST | `/api/books` | Create a book |
| PUT | `/api/books/{id}` | Update a book |
| DELETE | `/api/books/{id}` | Delete a book |

## How to run

```bash
./mvnw spring-boot:run
```

The server listens on port 8081. Data lives in memory and is lost on restart.

## Notes

- The assignment brief is in [requirements.md](requirements.md) (Swedish), and the submission report is in [documentation/personal_reflections.md](documentation/personal_reflections.md).
- The repository has no unit tests, and `generated-requests.http` contains only request headings.

## Licence

See [LICENSE](LICENSE).
