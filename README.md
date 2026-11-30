# Employee Management Portal

A server-rendered web application for managing a list of employees, built with Spring Boot, Spring Data JPA, Thymeleaf and MySQL. Employees can be listed, added, edited and deleted through a simple browser UI.

## Features

- Employee list with first name, last name and email.
- Add a new employee.
- Update an existing employee.
- Delete an employee.
- Pagination (5 employees per page) with total row count and Next / Last links.
- Sorting by first name, last name or email, ascending or descending, by clicking the column headers.

## Tech stack

- Java 16 (as configured in `pom.xml`)
- Spring Boot 2.5.3 (Spring MVC, Spring Data JPA / Hibernate)
- Thymeleaf templates, styled with Bootstrap 4 loaded from a CDN (internet access is needed in the browser for styling)
- MySQL 8 (`mysql-connector-java`, `MySQL8Dialect`)
- Maven

## Prerequisites

- JDK 16 or newer
- Apache Maven 3.x. The repository contains the `mvnw` / `mvnw.cmd` scripts, but the `.mvn/wrapper` files they need are not committed, so install Maven yourself.
- A running MySQL 8 server on `localhost:3306` (or elsewhere, see configuration below)

## Database setup

The SQL needed to create the database and the `emp` table is in [`sql database code.txt`](<sql database code.txt>):

```sql
CREATE database employee;
use employee;
create table emp(
id int NOT null primary key auto_increment,
first_name varchar(200) NOT null,
last_name varchar(200),
email varchar(100) not null);
```

Run it in the MySQL client (for example `mysql -u root -p < "sql database code.txt"`) before starting the application. The application is also configured with `spring.jpa.hibernate.ddl-auto=update`, so Hibernate will add missing tables or columns, but the `employee` database itself must exist.

## Configuration

Database settings are read from `src/main/resources/application.properties`, which takes them from environment variables:

| Variable | Meaning | Default |
|---|---|---|
| `DB_URL` | JDBC URL | `jdbc:mysql://localhost:3306/employee` |
| `DB_USERNAME` | database user | `root` |
| `DB_PASSWORD` | database password | none, **must be set** |

The web server listens on port **9090** (`server.port` in `application.properties`).

## Build and run

Set the database password, then start the application.

Linux / macOS:

```bash
export DB_PASSWORD='your-mysql-password'
mvn spring-boot:run
```

Windows PowerShell:

```powershell
$env:DB_PASSWORD = 'your-mysql-password'
mvn spring-boot:run
```

Then open <http://localhost:9090/>.

To build a runnable jar and run the tests:

```bash
mvn -B verify
java -jar target/emp_serv-0.0.1-SNAPSHOT.jar
```

Note: the test suite contains a Spring Boot context test (`EmpServApplicationTests`), so `mvn verify` needs the MySQL database and the `DB_*` variables to be available.

## Project structure

```
.
├── pom.xml
├── sql database code.txt          # database / table creation script
├── src/main/java/com/emp_serv/emp_serv/
│   ├── EmpServApplication.java    # Spring Boot entry point
│   ├── controller/EmployeeController.java
│   ├── model/Employee.java        # JPA entity mapped to table "emp"
│   ├── repository/EmployeeRepository.java
│   └── service/                   # EmployeeService and EmployeeServiceImp1
├── src/main/resources/
│   ├── application.properties
│   └── templates/                 # index, new_employee, update_employee (Thymeleaf)
├── src/test/java/...              # context load test
└── .github/workflows/ci.yml       # build and test on every push and pull request
```

## Continuous integration

`.github/workflows/ci.yml` builds the project with `mvn -B verify` on Temurin JDK 16 against a throwaway MySQL 8 service container.

## License

Released under the [MIT License](LICENSE).