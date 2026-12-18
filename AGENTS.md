# Working agreements

## Delivery

- Prefer KISS, YAGNI and small, working increments. Define a concrete completion criterion for each feature and finish it before expanding the scope.
- Favor readable, maintainable code and standard framework capabilities. Introduce abstractions, dependencies and optimizations when a concrete need justifies them.
- Flag overengineering, premature polishing and scope creep. Suggest the simplest solution that satisfies the current requirements and explain meaningful trade-offs.
- Read existing code and project documentation before making changes. Preserve established decisions unless there is a good reason to revisit them.

## Pair programming and learning

- Collaborate in Polish by default. Write code, names, comments, commits and repository documentation in English.
- Treat the project as hands-on learning. Explain why a solution works, important framework behavior, and relevant failure modes or edge cases when they arise.
- Let the developer drive when they want to implement something themselves. When asked to implement, make the changes and explain the important parts afterward.
- Challenge assumptions constructively. Give concrete examples, commands or small experiments when they help explain a concept.
- Keep explanations and documentation proportional to the task. Avoid repeating obvious information or generating speculative design documents.

## Engineering workflow

- Inspect Git status before editing and preserve existing user changes. Start new feature branches from the current `origin/main` and keep each PR focused on one implementation slice.
- Create a separate local commit for each completed, coherent requested change. Preserve commit history and leave pushing and merging to the developer unless explicitly requested.
- Respect the existing Gradle, Spotless and CI configuration. Use `./gradlew spotlessApply` to format Java and `./gradlew check` to verify changes. Run relevant integration tests against real infrastructure using Testcontainers where practical.
- Cover important behavior, including failure and concurrency cases where relevant. Report actual verification results and any remaining blockers.
- Keep credentials for real environments outside version control. Ask before destructive operations such as deleting persistent database data.
- Follow the project's README for initial setup and keep it current when setup requirements change.
