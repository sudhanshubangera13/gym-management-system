# Cafe Management System

A comprehensive Spring Boot web application for managing cafe operations including menu items, customers, and orders.

## Features

- **Menu Management**: Add, edit, delete, and manage menu items with categories and pricing
- **Customer Management**: Maintain customer database with contact information
- **Order Management**: Create orders, track status, and manage order lifecycle
- **Dashboard**: Overview of business metrics and recent activity
- **Responsive Design**: Mobile-friendly interface using Bootstrap

## Technologies Used

- **Backend**: Java 17, Spring Boot 3.1.5
- **Framework**: Spring MVC, Spring Data JPA
- **Template Engine**: Thymeleaf
- **Database**: H2 Database (in-memory)
- **Frontend**: Bootstrap 5, HTML5, CSS3, JavaScript
- **Build Tool**: Maven

## Project Structure

```
cafe-management-system/
├── src/main/java/com/cafe/management/
│   ├── CafeManagementApplication.java
│   ├── controller/
│   │   ├── MenuController.java
│   │   └── MainController.java
│   ├── entity/
│   │   ├── MenuItem.java
│   │   ├── Customer.java
│   │   ├── Order.java
│   │   └── OrderItem.java
│   ├── repository/
│   │   ├── MenuItemRepository.java
│   │   ├── CustomerRepository.java
│   │   ├── OrderRepository.java
│   │   └── OrderItemRepository.java
│   └── service/
│       ├── MenuItemService.java
│       ├── CustomerService.java
│       └── OrderService.java
├── src/main/resources/
│   ├── application.properties
│   ├── data.sql
│   ├── templates/
│   │   ├── index.html
│   │   ├── fragments/
│   │   └── menu/
│   └── static/
│       ├── css/styles.css
│       └── js/app.js
└── pom.xml
```

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

### Installation

1. Clone or download the project
2. Navigate to the project directory
3. Build the project:
   ```bash
   mvn clean install
   ```

### Running the Application

1. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

2. Or run the main class `CafeManagementApplication.java` from your IDE

3. Access the application:
   - **Main Application**: http://localhost:8080
   - **H2 Database Console**: http://localhost:8080/h2-console
     - JDBC URL: `jdbc:h2:mem:cafedb`
     - Username: `sa`
     - Password: (leave blank)

## Usage

### Dashboard
- View business overview with statistics
- Quick access to recent orders and customers
- Navigation to all major sections

### Menu Management
- **View Menu**: Browse all menu items with filtering by category
- **Add Item**: Create new menu items with name, category, price, and description
- **Edit Item**: Update existing menu item details
- **Toggle Availability**: Mark items as available or unavailable

## Database Schema

### Menu Items
- ID, Name, Category, Description, Price, Available

### Customers
- ID, Name, Email, Phone, Created Date

### Orders
- ID, Customer ID, Order Date, Status, Total Amount, Notes

### Order Items
- ID, Order ID, Menu Item ID, Quantity, Unit Price, Subtotal, Special Instructions

## Sample Data

The application includes sample data for demonstration:
- 25+ menu items across categories (Coffee, Tea, Pastry, Salad, Sandwich, Dessert, Beverage)
- 8 sample customers
- 5 sample orders with various statuses

## Configuration

Key configuration in `application.properties`:
- H2 database settings
- JPA/Hibernate configuration
- Thymeleaf settings
- Server port and logging levels

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for educational and demonstration purposes.

## Contact

For questions or feedback about this project implementation, please refer to the code documentation and comments throughout the application.