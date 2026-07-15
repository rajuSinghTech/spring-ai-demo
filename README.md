# Spring AI Demo

A small demo Spring Boot application that demonstrates how to integrate AI capabilities into a backend service.

This repository contains example code, configuration, and documentation to help you experiment with AI integrations (e.g., calling language models, handling prompts/responses, and exposing REST endpoints).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running the application](#running-the-application)
- [Example API](#example-api)
- [Development tips](#development-tips)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

spring-ai-demo is a minimal Spring Boot project that shows common patterns for adding AI-powered features to your services. The repository includes example controllers, a client abstraction for an AI provider, DTOs for requests/responses, and basic configuration.

This is a demo project — do not use any embedded keys or secrets in production. Replace placeholders with your own provider credentials and follow secure secret management practices.

## Features

- Simple Spring Boot REST API
- Placeholder AI client integration (adaptable to OpenAI, Anthropic, Vertex AI, etc.)
- Example endpoints for sending prompts and receiving generated text
- Configuration via application.yml / environment variables
- Basic project layout and test scaffolding

## Prerequisites

- Java 17+ (or the Java version targeted by the project)
- Maven or Gradle (wrapper scripts are included in generated projects)
- Optional: API key for the AI provider you choose

## Getting started

1. Clone the repository

   git clone https://github.com/rajuSinghTech/spring-ai-demo.git
   cd spring-ai-demo

2. Configure credentials

   Provide your AI provider API key via environment variables or application properties. Example (environment variable):

   export AI_API_KEY="your_api_key_here"

   Or add to src/main/resources/application.yml:

   ai:
     provider: openai
     apiKey: ${AI_API_KEY}

   IMPORTANT: Do not commit secrets to version control.

3. Build the project

   Using Maven wrapper:

   ./mvnw clean package

   Or Gradle wrapper:

   ./gradlew build

## Configuration

The application reads AI configuration from application.yml (or environment variables). Example properties you can add or adapt:

ai:
  provider: openai            # name of the provider implementation to use
  apiKey: ${AI_API_KEY:}      # API key for the provider
  endpoint: ""              # optional override for API endpoint
  timeoutMs: 30000

spring:
  application:
    name: spring-ai-demo

Use Spring profiles (application-dev.yml/application-prod.yml) to separate environment-specific config.

## Running the application

- From the command line (Maven):
  ./mvnw spring-boot:run

- Or run the fat jar:
  java -jar target/spring-ai-demo-0.0.1-SNAPSHOT.jar

The app starts on port 8080 by default (configure server.port if needed).

## Example API

The repository contains example endpoints for interacting with the AI client. Adjust paths/payloads to match the actual controllers implemented in this project.

- POST /api/ai/generate
  - Request: { "prompt": "Write a short poem about spring" }
  - Response: { "output": "...generated text..." }

- POST /api/ai/chat
  - Request: { "messages": [{ "role": "user", "content": "Hello" }] }
  - Response: { "messages": [{ "role": "assistant", "content": "..." }] }

- GET /actuator/health
  - Default Spring Boot health endpoint for quick checks

Example curl (replace endpoint/path as implemented):

curl -X POST http://localhost:8080/api/ai/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Hello, AI!"}'

## Development tips

- Follow standard Spring patterns: Controllers -> Services -> Repositories
- Keep provider-specific code behind an interface (e.g., AiClient) so you can swap implementations or mock during tests
- Use application profiles and feature flags to control behavior in different environments
- Securely manage secrets (Vault, environment variables, or cloud secret managers)

## Testing

- Unit tests should be placed under src/test/java
- Use Mockito or MockWebServer to mock external AI provider calls
- Consider integration tests that run against a stubbed provider or a local mock server

## Contributing

Contributions are welcome. Please open an issue to discuss larger changes and submit pull requests for fixes or features. Keep PRs small and focused and include tests when adding behavior.

## License

This project is provided under the MIT License. Add a LICENSE file to the repository to make the license explicit.

## Contact

Maintainer: rajuSinghTech

If you need help or want to suggest improvements, open an issue or create a pull request.
