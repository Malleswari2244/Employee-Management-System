# Employee Management System

REST API built with Java 17, Spring Boot and MySQL.

## Features
- Add, update, delete and search employees
- Manage departments
- Department summary report and CSV export of employee records

## Run
Requires JDK 17+, Maven, and MySQL 8 (or Docker).

```bash
docker compose up -d        # skip if MySQL is already installed
mvn spring-boot:run
```

Database settings default to `root` / `root`. Override them with the
`DB_URL`, `DB_USERNAME` and `DB_PASSWORD` environment variables.

Open http://localhost:8080/swagger-ui.html to try every endpoint.

## Endpoints
| Method | URL | Purpose |
|---|---|---|
| GET, POST | /api/departments | List, add |
| GET, PUT, DELETE | /api/departments/{id} | View, update, delete |
| GET | /api/employees?keyword=&departmentId= | List, search |
| POST | /api/employees | Add |
| GET, PUT, DELETE | /api/employees/{id} | View record, update, delete |
| GET | /api/reports/departments | Headcount and salary summary |
| GET | /api/reports/employees.csv | Download all records |

## Sample requests
Create a department first: `{"name": "Engineering"}`

Then add an employee:
```json
{
  "firstName": "Asha",
  "lastName": "Rao",
  "email": "asha@example.com",
  "phone": "9000000000",
  "jobTitle": "Developer",
  "salary": 50000,
  "hireDate": "2026-01-15",
  "departmentId": 1
}
```

This is a learning project with no login. Do not expose it publicly.
