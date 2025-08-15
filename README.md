# Web Application

This project is a simple web application built using Spring Boot. It demonstrates the use of a REST controller and serves a static HTML page.

## Project Structure

```
webapp
├── pom.xml                  # Maven configuration file
└── src
    └── main
        ├── java
        │   └── com
        │       └── example
        │           └── webapp
        │               ├── WebappApplication.java  # Main application class
        │               └── HelloController.java    # REST controller
        └── resources
            ├── application.yml                        # Application configuration
            └── static
                └── index.html                        # Static HTML landing page
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd webapp
   ```

2. **Build the project:**
   Ensure you have Maven installed, then run:
   ```
   mvn clean install
   ```

3. **Run the application:**
   You can run the application using:
   ```
   mvn spring-boot:run
   ```

4. **Access the application:**
   Open your web browser and navigate to `http://localhost:8080/hello` to see the greeting message. The static HTML page can be accessed at `http://localhost:8080/`.

## Usage

This application provides a simple REST endpoint `/hello` that returns a greeting message. You can modify the `HelloController` class to change the response or add more endpoints as needed.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.