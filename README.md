# Hotel Management System

A comprehensive JavaFX-based hotel management application designed to streamline hotel operations including room reservations, client management, and employee administration.

## Features

### Admin Panel
- **Dashboard**: Overview of hotel statistics and key metrics
- **User Management**: Add, modify, and manage employee accounts
- **Room Management**: Add, modify, and track room availability
- **Client Management**: View and manage client information
- **Profile Management**: Update admin profile and credentials
- **Leaderboard**: Track employee performance metrics

### Employee Panel
- **Room Search**: Search available rooms based on criteria
- **Reservation Management**: Create and manage room reservations
- **Client Registration**: Register new clients
- **Profile Management**: Update personal information and credentials

### Core Functionality
- **Authentication System**: Secure login for admin and employee users
- **Database Integration**: Oracle Database connectivity with comprehensive data management
- **Modern UI**: JavaFX-based graphical user interface with responsive design
- **Data Validation**: Input validation and error handling throughout the application

## Technology Stack

- **Frontend**: JavaFX 11+ with FXML
- **Backend**: Java 8+
- **Database**: Oracle Database
- **Build Tool**: IntelliJ IDEA Project Structure
- **Dependencies**: 
  - Oracle JDBC Driver
  - JavaFX Controls
  - AnimateFX for UI animations
  - ControlFX for enhanced UI components
  - FontAwesomeFX for icons

## Prerequisites

- Java 8 or higher
- Oracle Database (with XE edition supported)
- IntelliJ IDEA or compatible IDE
- JavaFX SDK (if not bundled with JDK)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Hotel-Management-System
   ```

2. **Database Setup**
   - Install Oracle Database
   - Run the SQL script `src/gestion_hotel.sql` to create the database schema
   - Update database connection details in `src/Main/DataBaseConnection.java`

3. **Configure Database Connection**
   ```java
   String db = "jdbc:oracle:thin:@localhost:1521:xe";
   String username = "your_username";
   String password = "your_password";
   ```

4. **Import Dependencies**
   - Add JAR files from the `lib/` directory to your project classpath
   - Ensure all JavaFX libraries are properly configured

5. **Run the Application**
   - Execute `src/Main/App.java` as the main class
   - The application will start with the login interface

## Project Structure

```
src/
├── Main/                    # Core application classes
│   ├── App.java            # Main application entry point
│   ├── DataBaseConnection.java  # Database connectivity
│   ├── Client.java         # Client data model
│   ├── User.java           # User data model
│   ├── Rooms.java          # Room data model
│   └── reservation.java    # Reservation data model
├── Controllers/            # Application controllers
│   ├── Admin/             # Admin panel controllers
│   ├── Employer/          # Employee panel controllers
│   └── FirstPageController.java
├── Resources/             # Application resources
│   ├── VIEW/              # FXML files for UI
│   ├── IMAGES/            # Image assets
│   └── CSS/               # Stylesheets
└── Config.properties       # Application configuration
```

## Database Schema

The application uses the following main tables:
- **CLIENT**: Stores client information
- **ROOMS**: Manages room details and pricing
- **RESERVATION**: Tracks room reservations
- **EMPLOYEE**: Stores employee data
- **SIGN_UP**: Handles user registration

## Usage

1. **Admin Login**: Use admin credentials to access the administrative panel
2. **Employee Login**: Use employee credentials to access the employee interface
3. **Room Management**: Admins can add/modify rooms and their details
4. **Reservation Process**: Employees can search rooms and create reservations
5. **Client Management**: Register and manage client information

## Configuration

- Update `src/Config.properties` to modify application settings
- Database connection parameters can be modified in `DataBaseConnection.java`
- UI themes and styles can be customized in the CSS files

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For support and questions, please refer to the project documentation or create an issue in the repository.