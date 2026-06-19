# spring-ai-demo

A small demo application showing how to integrate AI capabilities into a Spring Boot service.

This repository contains a minimal Spring Boot application that demonstrates common patterns for adding AI features to your backend services, including model calls, request/response handling, configuration, and simple endpoints for experimenting.

## Features

- Spring Boot REST API
- Example AI client integration (placeholder for OpenAI / other providers)
- Basic request/response examples
- Configuration via application properties / environment variables

## Prerequisites

- Java 17+ (or the version your Spring Boot project targets)
- Maven or Gradle (repo includes wrapper scripts if using a generated Spring project)
- (Optional) API key for your AI provider (OpenAI or other)

## Getting started

1. Clone the repository

   git clone https://github.com/rajuSinghTech/spring-ai-demo.git
   cd spring-ai-demo

2. Configure credentials

   Provide your AI provider API key via environment variables or application properties. Example using environment variable:

   export AI_API_KEY="your_api_key_here"

   Or add to src/main/resources/application.yml / application.properties:

   ai:
     provider: openai
     apiKey: ${AI_API_KEY}

3. Build and run

   Using Maven wrapper:

   ./mvnw clean package
   ./mvnw spring-boot:run

   Or with Gradle wrapper:

   ./gradlew bootRun

4. Open the demo endpoints

   The app runs on http://localhost:8080 by default.

   Example: GET health

   curl http://localhost:8080/actuator/health

   Example: POST a prompt to the AI demo endpoint (replace with actual path implemented in this repo):

   curl -X POST http://localhost:8080/api/ai/chat -H "Content-Type: application/json" -d '{"prompt":"Hello, AI!"}'

## Configuration

Use application.yml / application.properties or environment variables to configure the AI provider and keys. Example properties you can add or adapt:

ai:
  provider: openai
  apiKey: ${AI_API_KEY:}
  timeoutMs: 30000

spring:
  application:
    name: spring-ai-demo

## Project layout (typical)

- src/main/java  - application code (controllers, services, ai client)
- src/main/resources - configuration
- src/test - tests

## Contributing

Contributions are welcome. Please open issues for bugs or feature requests and send pull requests for improvements.

## License

This project is provided under the MIT License. See LICENSE file for details.

---

If you'd like, I can:
- Add a sample controller and AI client implementation
- Add CI pipeline (GitHub Actions) to run tests and build
- Tweak the README to include exact endpoints implemented in this repository

Tell me what you'd like next.