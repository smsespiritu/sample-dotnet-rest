# C# .NET REST API Sample Application

## Overview
This is a sample ASP.NET Core 8.0 Web API application demonstrating RESTful API best practices. The API provides CRUD operations for managing products with in-memory data storage.

## Project Structure
```
SampleApi/
├── Controllers/          # API Controllers
│   └── ProductsController.cs
├── Models/              # Data models
│   └── Product.cs
├── Services/            # Business logic services
│   ├── IProductService.cs
│   └── ProductService.cs
├── Properties/
├── Program.cs           # Application entry point
└── SampleApi.csproj     # Project file
```

## Features
- **RESTful API endpoints** for Product management
- **CRUD operations**: Create, Read, Update, Delete
- **In-memory data storage** with sample data
- **Swagger/OpenAPI documentation** for API exploration
- **Dependency injection** for services
- **Logging** with ILogger
- **Error handling** with proper HTTP status codes

## API Endpoints

Base URL: `http://localhost:5000`

### Products API (`/api/products`)
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create a new product
- `PUT /api/products/{id}` - Update an existing product
- `DELETE /api/products/{id}` - Delete a product

### Swagger Documentation
- `GET /swagger` - Interactive API documentation

## Sample Product Data
The API comes pre-loaded with three sample products:
1. Laptop - High-performance laptop for developers ($1299.99)
2. Wireless Mouse - Ergonomic wireless mouse ($29.99)
3. Mechanical Keyboard - RGB mechanical keyboard with blue switches ($89.99)

## Technology Stack
- **Framework**: ASP.NET Core 8.0
- **Language**: C# (.NET 8.0)
- **API Documentation**: Swagger/Swashbuckle
- **Data Storage**: In-memory collections
- **Logging**: Microsoft.Extensions.Logging

## Running the Application
The application runs on port 5000 and is started via the "API Server" workflow.

## Recent Changes
- **October 23, 2025**: Initial project creation
  - Created ASP.NET Core Web API project
  - Implemented Product model with Id, Name, Description, Price, Stock, and CreatedAt
  - Created ProductService with in-memory storage and sample data
  - Built ProductsController with full CRUD operations
  - Configured Swagger for API documentation
  - Set up workflow to run on port 5000

## Architecture Decisions
- **Controller-based approach**: Using traditional MVC controllers for clear separation of concerns
- **Service pattern**: Business logic separated into services for better testability
- **Singleton service**: ProductService registered as singleton to maintain in-memory state
- **Async/await**: All operations use async patterns for scalability
- **Logging**: Structured logging throughout the application

## Next Steps (Future Enhancements)
- Add Entity Framework Core with PostgreSQL for persistent storage
- Implement data validation with Data Annotations or FluentValidation
- Add pagination, filtering, and sorting to GET endpoints
- Implement authentication and authorization
- Add unit and integration tests
- Configure CORS for frontend integration
