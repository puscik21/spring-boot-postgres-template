# Spring Boot PostgreSQL Template

A Java 25 starter project with Spring Boot, Gradle Kotlin DSL, PostgreSQL, JDBC, Flyway, Lombok, Spotless, Testcontainers and GitHub Actions.

## Start a new project

1. On GitHub, select **Use this template** and create a repository.
2. Clone the new repository and open it in IntelliJ IDEA as a Gradle project. Select JDK 25 as the Gradle JVM.
3. Set your project's name in `settings.gradle.kts` and `spring.application.name` in `src/main/resources/application.yaml`. Adjust `group` in `build.gradle.kts` and rename the Java packages and application classes to match your project.
4. Change the local database name and credentials in `compose.yaml` and `application.yaml` as needed. The supplied credentials are for local development. Use environment variables `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` for other environments.
5. Replace the example migration and its integration test with your project's schema before using the database for real data. Once a migration has been applied to a persistent environment, add new versioned migrations for changes.

## Run locally

Requires JDK 25 and a running Docker engine (for example Docker Desktop).

```bash
docker compose up -d
./gradlew bootRun
```

Check application and database health at [http://localhost:8080/actuator/health](http://localhost:8080/actuator/health).

Open PostgreSQL in a terminal with `./scripts/db-connect.sh`. Stop the application and run `docker compose down` to stop the database while retaining its data.

## Tests and formatting

```bash
./gradlew check
./gradlew spotlessApply
```

The integration test starts PostgreSQL using Testcontainers, applies Flyway migrations and verifies the example schema. Docker must be running; the Compose database is independent of the test container.

Spotless uses the Eclipse formatter profile in `config/formatter.xml`. Import it in IntelliJ under **Settings → Editor → Code Style → Java → Scheme → Import Scheme → Eclipse XML Profile**.

## GitHub Actions and branch protection

The CI workflow runs `./gradlew check` on pushes to every branch. After the first successful CI run, open the repository's **Settings → Rules → Rulesets → New ruleset → Import a ruleset** and import [`github/rulesets/protect-default-branch.json`](github/rulesets/protect-default-branch.json).

The ruleset protects the default branch, requires a pull request and a successful `verify` status check, and requires the branch to be up to date before merging. Review the settings and save the ruleset. If GitHub asks you to select the check, choose `verify` from GitHub Actions.

GitHub template repositories copy the ruleset file; repository-level rulesets must be imported separately for each new project. Availability depends on repository visibility and GitHub plan.
