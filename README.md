# Kotlin GraphQL Android Template

This project is a base template for Android applications using Kotlin with GraphQL (Apollo Client), MVVM architecture, and modular Clean Architecture.

---

## Features

- Apollo GraphQL configured with authentication headers
- Modular structure (core, features, app)
- Kotlin Coroutines + Flow
- Dependency Injection with Koin
- Configuration via `gradle.properties` (endpoints and tokens)
- Example GraphQL query, UseCase, and ViewModel ready to customize
- Scripts to generate GraphQL schema
- Basic unit tests included

---

## How to use this template

1. **Clone the template**

```bash
git clone https://github.com/yourusername/kotlin-graphql-template.git
cd kotlin-graphql-template
```

## Configure your GraphQL endpoint
### Edit the gradle.properties file and set:
```bash
GRAPHQL_ENDPOINT=https://api.yourendpoint.com/graphql
AUTH_TOKEN=your_auth_token_here
```
**Build the project**
```gradle
./gradlew clean assembleDebug
```

**Customize your GraphQL queries**
Edit .graphql files inside graphql-schema/src/main/graphql
Run ./gradlew :graphql-schema:generateApolloSources to generate updated models

**Contributing**
This template is open for improvements. Feel free to fork, send pull requests, or open issues.

## License
MIT License
