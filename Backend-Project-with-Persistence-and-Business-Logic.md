Backend Project with Persistence and Business Logic

# 1. Created a base project using Spring Initializr

## Chosen Technologies

Backend Framework: Spring Boot 3.5.5.
Persistence Technology: Spring Data JPA (Java Persistence API).
Database: H2 In-Memory Database (for development).
Build Tool: Maven.
# 2. Created Persistence Layer

## Entities: represent the database tables, including relationships that are defined per UML (OneToMany, ManyToOne, etc.)
User
favorites (1:m)
comments (1:m)
emailNotifications (1:m)
Deal
comments (1:m)
category (m:1)
Favorites (1:m)
Comment
user (m:1)
deal (m:1)
Favorite
user (m:1)
deal (m:1)
Category
deals (1:m)
EmailNotification
user (m:1)
Repositories: provide CRUD operations without writing SQL
DTOs: simple objects used to send & receive data from the frontend.