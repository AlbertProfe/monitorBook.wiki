Welcome to the **monitorBook** wiki!

# Project Summary

The project involves creating a Spring Boot application with a primary domain focused on "books" and the implementation of a user activity monitoring system through RESTful APIs. The core objective is to develop a platform for managing and tracking user interactions with book-related content.

The "book" domain will encompass features for storing, retrieving, and managing book-related data (all basic **CRUD** operations), including attributes such as title, author, publication date, and genre. This domain will serve as the backbone of the application, facilitating **CRUD** operations on book records.

To monitor user activity, the project will include an activity tracking system that logs and analyzes user interactions with the book domain. This will involve creating RESTful APIs for actions like book views, ratings, reviews, and other user-related activities. These API endpoints will collect and store user activity data, enabling administrators to gain insights into user engagement and behavior.

# Domains

## RestController

In a Spring Boot application, the RestController acts as the presentation layer responsible for handling incoming HTTP requests. It receives requests from clients, processes them, and returns responses as RESTful web services. This component typically maps HTTP methods (GET, POST, PUT, DELETE) to specific methods and serves as a bridge between the client and the application's core logic.

## Controller
The Controller in Spring Boot serves as the intermediary between the user interface (e.g., a web page) and the application's backend.

It processes user input, triggers corresponding actions, and orchestrates the flow of data. Controllers often contain business logic and route requests to the appropriate services for further processing.

## Service
The Service layer encapsulates the application's core business logic and domain-specific operations. 

It serves as the intermediary between controllers and repositories, handling the application's high-level functionality. Services are responsible for implementing and managing the business rules and application-specific operations, ensuring separation of concerns within the application.

## Repository
The Repository layer in Spring Boot is responsible for data access and database interactions. It abstracts the underlying data source (e.g., a database) and provides methods for CRUD operations.

It typically uses technologies like JPA, Hibernate, or Spring Data to simplify data access and management, promoting database abstraction and data integrity.

## Model
The Model represents the data structure of the application, defining the object's attributes and relationships. It often corresponds to database entities and is used for data storage and retrieval.

In Spring Boot, Models are often annotated with JPA or Hibernate annotations to facilitate database mapping and object-relational mapping (ORM).


## Utilities
Utilities are helper classes or methods that provide reusable functionalities to various parts of the application. In Spring Boot, utilities can encompass a wide range of tasks, such as data validation, date/time formatting, encryption, or custom data transformations. They help streamline code, improve code reusability, and enhance the overall maintainability of the application.


# Model

## book

```
    private String id; 
    private String title; 
    private int pages; 
    private String language; 
    private String author; 
```

# Iterations

| Version  | What  | How  | Much  | When  |  Project  |
|--------- |-------|------|-------|-------|-------|
| Version0 | sandbox  | Just a project to play with the new tools and **really** understand the project's goal | Spring Boot, TH, API rest, postman, wiki, github, idea |   <s>27/10/2023</s> 25/10/2023    |   |
| Version1 | book/activity   |  implement book and activity domains with List(Book, Activity)   |  TH and API rest     |   <s>31/11/2023</s> 30/10/2023    | [Project structure](https://raw.githubusercontent.com/AlbertProfe/monitorBook/master/images/projectStructure.png), [POM](https://github.com/AlbertProfe/monitorBook/blob/master/demoJavaBoot1/pom.xml)  |
| Version2 | database, JPA-H2      |   implement repository and JPA, install H2, create service and queries   |   JPA, H2    |   03/11/2023    |
| Version3 | author, composition      |   domain author   |   composition    |  08/11/2023     |

# endpoints

to-do

# Roles


so far, one-man project (always a bad idea)