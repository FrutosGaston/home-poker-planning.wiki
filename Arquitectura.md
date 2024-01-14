# Architecture

## Diagram
![architecture diagram](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/arch.jpg)

## Backend
The Backend utilizes the Hexagonal Architecture model (Ports and Adapters) due to its cleanliness, consistency, and decoupling advantages. The applied technologies include:
- Java: as the main language.
- Spring Boot: as the main framework.
- JDBC: as the communication tool with the database.
- JUnit: as the unit testing tool.
- ArchUnit: as the tool for architecture testing.

### Package Structure

The following package taxonomy was defined:

   - **application:** Encapsulates all business logic and domain model.
        - **domain:** Contains domain entities. Represents the core of the entire application.
        - **usecases:** Abstraction of the system's use cases. Also contains the definition of ports and exceptions.
   - **adapters:** Represents the adapters layer (as the name suggests) that will connect to the ports exposed by the system.
   - **config:** Cross-cutting layer containing various configurations and aspects of the bff.

![alt text](https://github.com/FrutosGaston/home-poker-planning/blob/main/docs/packages.png)

## Frontend
The Frontend is developed with an architecture based on the MVC pattern. The application has built-in Internationalization in Spanish and English. The employed technologies include:
- TypeScript: as the main language.
- Angular 11: as the main framework.
- HTML: as the markup language.
- SCSS: as the styling language.
- Material Design: as the style guideline tool.
- Jasmine: as the unit testing tool.