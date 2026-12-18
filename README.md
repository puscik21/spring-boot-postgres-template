# Spring Boot PostgreSQL Template

## New project checklist

- [ ] Set `rootProject.name` in `settings.gradle.kts` and `spring.application.name` in `src/main/resources/application.yaml` (both `change-me`).
- [ ] Rename the Java package `io.github.puscik21.changeme` and `ChangeMeApplication` (including its test). Adjust `group` in `build.gradle.kts` if needed.
- [ ] Set the database name (`change_me_db`), user and password consistently in `compose.yaml` and `application.yaml`. Change the host port in both files if 5432 is already in use.
- [ ] Replace the example Flyway migration and its integration test with your schema before first use. Add versioned migrations for subsequent changes to persistent databases.
- [ ] After the first successful startup and verification, update the README for the new project and remove this checklist.

## Run and verify

Requires JDK 25 (also select it as the Gradle JVM in IntelliJ) and running Docker.

```bash
docker compose up -d
./gradlew bootRun
```

- Health: http://localhost:8080/actuator/health
- PostgreSQL shell: `./scripts/db-connect.sh`
- Stop database: `docker compose down` (retains data).
- Verify: `./gradlew check` (Testcontainers needs Docker and starts its own database).
- Format: `./gradlew spotlessApply`

IntelliJ formatter: **Settings → Editor → Code Style → Java → Scheme → Import Scheme → Eclipse XML Profile**, select `config/formatter.xml`.

For non-local environments, supply database settings via `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`.

## GitHub ruleset

After the first successful CI run, open **Settings → Rules → Rulesets → New ruleset → Import a ruleset** and import [`github/rulesets/protect-default-branch.json`](github/rulesets/protect-default-branch.json). Confirm the required `verify` check from GitHub Actions. Rulesets must be imported separately in each new repository.
