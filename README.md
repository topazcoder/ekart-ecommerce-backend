# eKart E-commerce Backend

Lightweight Spring Boot backend for the eKart e-commerce application.

## Project summary

- Java: 17 (see `pom.xml`)
- Framework: Spring Boot 2.7.x
- Build: Maven
- API docs: Swagger (Springfox)
- Purpose: backend services for products, categories, customers, shopping cart, orders, payments and authentication.

## Repository layout (important paths)

- `src/main/java` - application source
- `src/main/resources` - configuration and templates
  - `application.properties`, `application-dev.properties`, `application-docker.properties`, `application-prod.properties`, `application-uat.properties`
  - `templates/` - HTML email templates
- `schema.sql` - DB schema / helpful SQL for local DB
- `compose.yaml` - Docker compose for local/dev deployments
- `pom.xml` - Maven build file

## Prerequisites

- JDK 17
- Maven 3.6+ (or the `mvnw` wrapper included)
- Docker & Docker Compose (optional, for containerized run)

## Build

From project root (use `mvnw` on Windows if you prefer the wrapper):

```bash
# run tests and build
mvn clean package

# or skip tests
mvn clean package -DskipTests
```

This produces an executable jar in `target/` (artifactId and version come from `pom.xml`).

## Run (dev)

Run using Maven (useful during development):

```bash
# Run with the 'dev' profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Or run the packaged jar and select a Spring profile:

```bash
# Run the jar with the dev profile
java -jar target/ekart-ecommerce-backend-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
```

Common profiles available (files present in the repo): `dev`, `docker`, `prod`, `uat`.

## Run with Docker / Docker Compose

The repository contains `compose.yaml`. To build and run the stack:

```bash
# Build images and start containers (reads compose.yaml in repo root)
docker compose -f compose.yaml up --build

# Or detached
docker compose -f compose.yaml up --build -d
```

Adjust environment variables or the `application-docker.properties` file as needed.

## Configuration / Environment variables

Configuration is driven by Spring profiles and the properties files in `src/main/resources`.
Common environment variables you may need to set (examples):

- `SPRING_DATASOURCE_URL` / `spring.datasource.url`
- `SPRING_DATASOURCE_USERNAME` / `spring.datasource.username`
- `SPRING_DATASOURCE_PASSWORD` / `spring.datasource.password`
- `STRIPE_API_KEY` (for Stripe integration)
- Mail properties: `spring.mail.host`, `spring.mail.port`, `spring.mail.username`, `spring.mail.password`
- JWT / security secrets used by the application (check `security` package for exact property names)

If you prefer, set them in an active `application-*.properties` file for the profile you run.

## API documentation (Swagger)

Swagger UI is available when the app starts (Springfox 3). Typical URLs to try locally:

- http://localhost:8080/swagger-ui/index.html
- http://localhost:8080/swagger-ui/

If you have custom context path or port set in properties, adjust the host/port accordingly.

## Database

- `schema.sql` contains the SQL schema used by the application. For local dev the project includes H2 as a runtime dependency.
- The project also includes PostgreSQL runtime dependency for production deployments. Configure the `spring.datasource.*` properties for the target DB.

## Running tests

Run unit tests with Maven:

```bash
mvn test
```

Integration tests (if any) are included under `src/test/java`.

## Useful Maven commands

- `mvn clean package` — build jar
- `mvn test` — run tests
- `mvn spring-boot:run` — run from source

## Troubleshooting & notes

- If dependencies fail or security complains, try running the included `mvnw` wrapper:

```bash
# Windows (cmd)
# mvnw.cmd clean package

# Git Bash or bash on Windows
./mvnw clean package
```

- Check `src/main/resources` for profile-specific properties. When running inside Docker, `application-docker.properties` is typically used.
- The codebase uses `spring-boot-starter-mail`, Stripe, JWT (jjwt) and Redis; configure respective environment values before enabling those features.

## Contributing

- Create a new branch for features/fixes.
- Follow existing code conventions.
- Run tests before submitting PR.

## License

This project includes a `LICENSE` file in the repository root.

---

If you want, I can also:
- Add a quick start script (`scripts/run-dev.sh`) or a Windows `.bat` for developers.
- Add example `.env` files for Docker and development.

