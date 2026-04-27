# Paste Bin API

![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
A high-performance, in-memory Pastebin-style API built with Java 21 and Spring Boot 3.4.

## Features
- Create text pastes with syntax language tagging.
- Burn-after-read support.
- View tracking and automatic cleanup.
- Lightweight and fast.

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
1. `mvn install`
2. `./mvnw spring-boot:run`

## API Reference
| Method | Path | Description |
|---|---|---|
| GET | /api/pastes | List all pastes |
| POST | /api/pastes | Create a new paste |
| GET | /api/pastes/{id} | Get detail (increments view) |
| DELETE | /api/pastes/{id} | Remove a paste |

## Project Structure
- src/main/java/dev/edx0n/pastebinapi/controller/
- src/main/java/dev/edx0n/pastebinapi/service/
- src/main/java/dev/edx0n/pastebinapi/store/
- src/main/java/dev/edx0n/pastebinapi/model/

## Available Scripts
- `./mvnw spring-boot:run`

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)