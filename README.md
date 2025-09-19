# Software Engineer Management API

This is a Spring Boot REST API for managing software engineers. It supports CRUD operations (Create, Read, Update, Delete) and is built using Java and Spring Boot.

---

## Features

* Retrieve all software engineers
* Retrieve a single software engineer by ID
* Add a new software engineer
* Update an existing software engineer
* Delete a software engineer

---

## API Endpoints

### Get All Engineers

```http
GET /api/v1/software-engineers
```

Returns a list of all software engineers.

### Get Engineer by ID

```http
GET /api/v1/software-engineers/{id}
```

Returns details of a specific software engineer.

### Add New Engineer

```http
POST /api/v1/software-engineers
```

**Body Example:**

```json
{
  "id": 1,
  "name": "John Doe",
  "techStack": "Java, Spring Boot"
}
```

### Update Engineer

```http
PUT /api/v1/software-engineers/{id}
```

**Body Example:**

```json
{
  "name": "Jane Smith",
  "techStack": "Python, Django"
}
```

### Delete Engineer

```http
DELETE /api/v1/software-engineers/{id}
```

Deletes the specified software engineer.

---

## Project Structure

```
src/main/java/com/example/springboot/
│── SoftwareEngineerController.java
│── SoftwareEngineerService.java
│── SoftwareEngineerRepository.java
│── SoftwareEngineer.java
```

---

## Setup Instructions

1. Clone this repository

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project folder

   ```bash
   cd springboot-software-engineer
   ```
3. Build the project

   ```bash
   mvn clean install
   ```
4. Run the application

   ```bash
   mvn spring-boot:run
   ```

The application will start at `http://localhost:8080`.

---

## Example Usage with cURL

```bash
curl -X GET http://localhost:8080/api/v1/software-engineers
```

```bash
curl -X POST http://localhost:8080/api/v1/software-engineers \
-H "Content-Type: application/json" \
-d '{"name":"Alice Johnson", "techStack":"React, Node.js"}'
```

---

## Technologies Used

* Java 17+
* Spring Boot
* Maven
* REST API
