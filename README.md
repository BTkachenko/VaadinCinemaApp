# 🎬 Multikino - Cinema Management System

A modern cinema management web application built with **Spring Boot** and **Vaadin**. This system provides comprehensive functionality for managing movie theaters, including film scheduling, ticket booking, user management, and administrative controls.

## 🚀 Features

### 🎭 Core Functionality
- **Movie Management**: Add, edit, and manage film catalog with details like genre, duration, ratings
- **Screening Schedule**: Create and manage movie sessions with different time slots
- **Ticket Booking**: User-friendly ticket purchasing system with real-time availability
- **User Management**: Registration, authentication, and role-based access control

### 👥 User Roles
- **Customer**: Browse movies, book tickets, view purchase history
- **Cashier**: Manage ticket sales and customer transactions  
- **Manager**: Full administrative access including user management and system configuration

### 🛠 Technical Features
- Responsive web interface built with Vaadin
- RESTful architecture with Spring Boot
- JPA/Hibernate for database operations
- Role-based security system
- File upload support for movie posters
- Real-time session management

## 🏗 Tech Stack

- **Backend**: Java 17, Spring Boot 3.4.5, Spring Data JPA, Spring Security
- **Frontend**: Vaadin 24.7.6 (Java-based UI framework)
- **Database**: MySQL (Production), H2 (Development/Testing)
- **Build Tool**: Maven
- **Containerization**: Docker
- **Additional**: Lombok, Testcontainers, ArchUnit

## 📋 Prerequisites

- Java 17 or higher
- Maven 3.6+
- MySQL 8.0+ (for production)
- Docker (optional, for containerized deployment)

## 🚀 Quick Start

### Development Mode

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd DAtabaSE
   ```

2. **Configure Database** (Optional - uses H2 by default)
   ```properties
   # Update src/main/resources/application.properties
   spring.datasource.url=jdbc:mysql://localhost:3306/multikino_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   ```

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

4. **Access the application**
   - Open browser and navigate to: `http://localhost:8080`
   - The application will automatically open in development mode

### Production Build

```bash
./mvnw clean package -Pproduction
java -jar target/multikino-1.0-SNAPSHOT.jar
```

## 🐳 Docker Deployment

### Using Docker Compose (Recommended)

Create a `docker-compose.yml` file:

```yaml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: multikino_db
      MYSQL_USER: multikino_user
      MYSQL_PASSWORD: SecurePass123
      MYSQL_ROOT_PASSWORD: rootpass
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  multikino:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - mysql
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/multikino_db
      - SPRING_DATASOURCE_USERNAME=multikino_user
      - SPRING_DATASOURCE_PASSWORD=SecurePass123

volumes:
  mysql_data:
```

Run with:
```bash
docker-compose up -d
```

### Manual Docker Build

```bash
# Build the image
docker build -t multikino-app .

# Run the container
docker run -p 8080:8080 multikino-app
```

## 🗄 Database Schema

The application manages the following main entities:
- **Film**: Movie information (title, director, genre, duration, rating)
- **Seans**: Movie screenings/sessions
- **Bilet**: Tickets with user and session references
- **User**: System users with role-based permissions
- **Sala**: Cinema halls/rooms

## 🔧 Configuration

### Key Application Properties

```properties
# Server configuration
server.port=8080

# Database
spring.datasource.url=jdbc:mysql://localhost:3306/multikino_db
spring.jpa.hibernate.ddl-auto=update

# File uploads
spring.servlet.multipart.max-file-size=50MB

# Vaadin
vaadin.development-mode=false
```

## 🧪 Testing

```bash
# Run all tests
./mvnw test

# Run with coverage
./mvnw test jacoco:report
```

## 📁 Project Structure

```
src/main/java/net/ratdik/multikino/
├── domain/          # JPA entities
├── dto/             # Data transfer objects
├── repository/      # Data access layer
├── service/         # Business logic
└── ui/view/         # Vaadin UI components
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## 🎯 Future Enhancements

- [ ] Email notifications
- [ ] Seat selection interface
- [ ] Advanced reporting dashboard
- [ ] Multi-language support


