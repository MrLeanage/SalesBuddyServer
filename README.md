<p align="center"><img src="src/lib/images/logo.png" alt="SalesBuddy original logo" width="260"></p>

# SalesBuddy — Server

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk) ![JavaFX](https://img.shields.io/badge/JavaFX-555555) ![RMI](https://img.shields.io/badge/Java-RMI-555555) ![JDBC](https://img.shields.io/badge/JDBC-555555)

SalesBuddy server-side component with Java RMI service packages and JavaFX interface resources.

## Project Purpose

Support store-related requests, book and store discovery, and feedback through a paired desktop client and server. The intended value is to connect users with store information and give administrators a central place to manage requests and records, as suggested by the checked-in modules.

## Related component

[SalesBuddy Client](https://github.com/MrLeanage/SalesBuddyClient)

## Architecture

```mermaid
flowchart LR
  C[JavaFX client] --> R[Java RMI services]
  R --> S[Server service layer]
  S --> D[JDBC data access]
```

Conceptual product architecture based on the paired source directories; runtime connectivity has not been verified.

## Modules and structure

- src/view: Feedback, requests, server, store and user management.
- src/services: RMI services, DAO services and navigation.
- src/model: domain objects.
- src/util: shared utilities.
- src/lib: bundled UI libraries, JDBC driver and JSON resources.

## Development

Historical IntelliJ Java project. Use a compatible Java/JavaFX SDK, configure bundled libraries, and review RMI configuration and database credentials before running. No standalone build manifest was found at the root. Use isolated development data and review authentication and network security before deployment.

No builds or tests were executed.
