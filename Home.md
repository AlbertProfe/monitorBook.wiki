Welcome to the **monitorBook** wiki!

# Project Summary

The project involves creating a Spring Boot application with a primary domain focused on "books" and the implementation of a user activity monitoring system through RESTful APIs. The core objective is to develop a platform for managing and tracking user interactions with book-related content.

The "book" domain will encompass features for storing, retrieving, and managing book-related data (all basic **CRUD** operations), including attributes such as title, author, publication date, and genre. This domain will serve as the backbone of the application, facilitating **CRUD** operations on book records.

To monitor user activity, the project will include an activity tracking system that logs and analyzes user interactions with the book domain. This will involve creating RESTful APIs for actions like book views, ratings, reviews, and other user-related activities. These API endpoints will collect and store user activity data, enabling administrators to gain insights into user engagement and behavior.

# Domains

[Domains](https://github.com/AlbertProfe/monitorBook/wiki/Domains)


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
| Version1 | book/activity   |  implement book and activity domains with List(Book, Activity)   |  TH and API rest     |   <s>31/11/2023</s> 26/10/2023    | [Project structure](https://raw.githubusercontent.com/AlbertProfe/monitorBook/master/images/projectStructure.png), [POM](https://github.com/AlbertProfe/monitorBook/blob/master/demoJavaBoot1/pom.xml)  |
|  |  |  |CRUD: read, implement log   | 27/10/2023 |  [monitorBook v1.1 code](https://github.com/AlbertProfe/monitorBook/tree/e045eaca7d14149ecec8b0a1088a2f0804758fab/demoJavaBoot1)  |
| Version2 | database, JPA-H2      |   implement repository and JPA, install H2, create service and queries   |   JPA, H2    |   03/11/2023    |
| Version3 | author, composition      |   domain author   |   composition    |  08/11/2023     |

# endpoints

[monitorBook api Rest documentation](https://documenter.getpostman.com/view/7473960/2s9YXb8559)

# Roles


so far, one-man project (always a bad idea)