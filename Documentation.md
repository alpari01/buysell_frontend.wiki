## Idea

To create a web-project where people can buy and sell items.

## How will this work?

- User wants to sell or buy something.
- User creates a profile for himself (name, last name, picture, etc).
- User can add a product to sell (description, photo, price).
- Another user can buy this product.
- Buyer and seller can chat with each other.

## Technologies used

- **Java 17**, as backend programming language.
- **Vue.js**, as a framework for frontend development.
- **Spring Boot**, as a framework for backend development.
- **PostgreSQL**, as a database management system.
- **Docker** for deployment automation and as a launch environment.
- **Nginx**, as a reverse proxy.
- **Maven**, as a framework for automating project builds.
- **Liquibase**, as database-independent library for tracking, managing and applying database schema changes.
- **Lombok**, to reduce boilerplate code for model/data objects.
- **MapStruct**, as a code generator that simplifies the implementation of mappings between Java bean types.
- **SonarLint**, as a IDE extension that lets us fix coding issues before they exist.
- **Axios**, as a Javascript library to make HTTP requests from browser.

## CI setup

- Gitlab runner is installed on our production server at 193.40.255.18.
- Runners are registered on both projects in gitlab ([frontend](https://gitlab.cs.ttu.ee/illast/iti0302-2022-client) and [backend](https://gitlab.cs.ttu.ee/alpari/iti0302-2022-server)).
- When making changes to files in the "main" branch on a frontend or backend project, the runner executes the commands described in the .gitlab-ci.yml file ([FE: .gitlab-ci.yml](https://gitlab.cs.ttu.ee/illast/iti0302-2022-client/-/blob/main/.gitlab-ci.yml), [BE: .gitlab-ci.yml](https://gitlab.cs.ttu.ee/alpari/iti0302-2022-server/-/blob/main/.gitlab-ci.yml))
- Following the instructions, the runner builds the project on the server by docker and restarts the docker-compose.yml file.
- Thus, the changes were immediately made to the running website.