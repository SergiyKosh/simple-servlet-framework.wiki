# Welcome to the Simple Servlet Framework wiki!

This project is being developed for the my learning and simplify web development using Jakarta Servlet API.

If you want to develop web applications but can't use Spring Framework - you can pull this project and write Spring-style code using Servlet's

This project has 3 modules:
1. Core(context, annotations @Component, @Service, @Autowired)
2. MVC(dispatcher servlet, CORS filter, model, controllers, mappings, @PathVariable annotation)
3. Data(connection pool, @ComponentDao annotation, data source, connection factory)

## Tech stack
- Java 11
- Jakarta Servlet as Core
- Apache Tomcat as Servlet container
- Reflections for class search
- Lombok to avoid boilerplate code
- Jackson for JSON mapping
- JDBC for working with the database
- DBCP as connection pool
## Now implemented
1. Dispatcher servlet that handles all http-requests and directs them to controllers;
2. Servlet filter to avoid blocking requests by CORS policy;
3. @Controller and @RestController annotations. Difference between them in the data mapping. @Controller displaying data as jsp page, @RestController - as JSON;
4. @GetMapping, @PutMapping, @PostMapping, @DeleteMapping and @OptionsMapping annotations for handling http-requests;
5. @Component, @Service, @ComponentDao for instantiate singletones (beans) after application deployment;
6. @Autowired for injecting beans;
7. Connection pool;
8. Auto-creation tables in the database;
9. @PathVariable annotation is used on the values of storage path variables.