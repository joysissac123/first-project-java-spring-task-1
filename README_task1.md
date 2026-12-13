# First Spring Boot App

My first Spring Boot web application with a controller and a Thymeleaf view.
Exercise 16, Task 1 at Akademia Finansów i Biznesu Vistula.

**Author:** Joys Issac

## Tech stack
Java 17+, Spring Boot 4.2.0, Spring Web, Thymeleaf, Lombok, Maven

## Run
```bash
./mvnw spring-boot:run
```
App runs on http://localhost:8080

## Endpoints
| URL | Result |
|---|---|
| `/` | Plain text: "Hello Vistula, in my first Spring controller." |
| `/greeting` | HTML page: "Hello, World!" with a picture |
| `/greeting?name=Vistula` | HTML page: "Hello, Vistula!" with a picture |

## Project structure
```
src/main
├── java/pl/edu/vistula/firstprojectjavaspring
│   ├── FirstProjectJavaSpringApplication.java
│   └── controller
│       └── HelloController.java
└── resources
    ├── static/images/vistula.png
    └── templates/greeting.html
```

## @Controller vs @ResponseBody
- `@Controller`: a returned String is the **name of a view** (`"greeting"` shows `templates/greeting.html`).
- `@ResponseBody`: the returned String is **sent directly as the response body**. It is used on `/` so the text is shown as is.
- `@RestController` is `@Controller` + `@ResponseBody` on every method.

## MVC
- **Model:** `Model` object carries `name` to the page.
- **View:** `greeting.html` (Thymeleaf template).
- **Controller:** `HelloController` handles the requests.
