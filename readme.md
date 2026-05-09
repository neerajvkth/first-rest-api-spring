# First REST API Spring

A Spring Boot REST API application with H2 database, Spring Data JPA, and Swagger UI documentation.

## Technologies Used
- Java 17
- Spring Boot 3.5.14
- Spring Data JPA
- H2 Database
- Swagger UI (springdoc-openapi 2.8.6)
- Lombok
- Maven

## How to Run
1. Clone the repository
2. Open in IntelliJ IDEA
3. Run `FirstRestApiSpringApplication.java`
4. Open Swagger UI at `http://localhost:8080/swagger-ui/index.html`
5. Open H2 Console at `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`)

## Project Structure
src/
└── main/
└── java/
└── pl.edu.vistula.firstrestapispring/
└── product/
├── api/
│   ├── request/
│   │   ├── ProductRequest.java
│   │   └── UpdateProductRequest.java
│   ├── response/
│   │   └── ProductResponse.java
│   └── ProductController.java
├── domain/
│   └── Product.java
├── repository/
│   └── ProductRepository.java
├── service/
│   └── ProductService.java
└── support/
├── exception/
│   └── ProductNotFoundException.java
├── ProductExceptionAdvisor.java
├── ProductExceptionSupplier.java
└── ProductMapper.java

## API Endpoints

### POST /api/v1/products
Creates a new product.

**Request body:**
```json
{
  "name": "First product"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "First product"
}
```

### GET /api/v1/products/{id}
Returns a product by ID.

**URL:** `http://localhost:8080/api/v1/products/1`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "First product"
}
```

### GET /api/v1/products
Returns all products.

**URL:** `http://localhost:8080/api/v1/products`

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "First product"
  }
]
```

### PUT /api/v1/products/{id}
Updates an existing product.

**Request body:**
```json
{
  "name": "Updated product",
  "id": 1
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Updated product"
}
```

### DELETE /api/v1/products/{id}
Deletes a product by ID.

**URL:** `http://localhost:8080/api/v1/products/1`

**Response:** 204 No Content

### Error Handling
If a product is not found, the API returns:

**Response (404 Not Found):**
```json
{
  "message": "Product with 1 not found"
}
```

## How to Test
### Using Swagger UI
1. Open `http://localhost:8080/swagger-ui/index.html`
2. Click on any endpoint
3. Click **Try it out**
4. Fill in the request body
5. Click **Execute**

### Using H2 Console
1. Open `http://localhost:8080/console`
2. Change JDBC URL to `jdbc:h2:mem:testdb`
3. Click **Connect**
4. Run SQL: `SELECT * FROM PRODUCTS`

## Architecture
The application follows a layered architecture:
- **Controller** - handles HTTP requests and responses
- **Service** - contains business logic
- **Repository** - handles database operations using JPA
- **Domain** - entity classes mapped to database tables
- **Support** - helper classes including mapper and exception handling

## Screenshots
![Swagger UI](screenshots/swagger.png)
![H2 Console](screenshots/h2console.png)
![POST request](screenshots/post.png)
![GET request](screenshots/get.png)
![DELETE request](screenshots/delete.png)
![PUT request](screenshots/put.png)
![H2 Console 1](screenshots/h2-product-1.png)

![POST execute](screenshots/post-execute.png)