# Ecommerce Order Tracking - Setup Instructions

This document provides complete step-by-step instructions to set up and run the Ecommerce Order Tracking project without any errors.

## Project Overview
This is a full-stack e-commerce application with:
- **Backend**: Spring Boot 3.5.13 (Java 21)
- **Frontend**: React 19 with Vite
- **Database**: MySQL
- **Authentication**: JWT (JSON Web Tokens)

---

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### 1. **Java Development Kit (JDK)**
   - **Required Version**: Java 21 or higher
   - **Download**: https://www.oracle.com/java/technologies/downloads/
   - **Verify Installation**:
     ```bash
     java -version
     javac -version
     ```

### 2. **Maven**
   - **Required Version**: 3.6.0 or higher
   - **Download**: https://maven.apache.org/download.cgi
   - **Verify Installation** (if Maven is not installed):
     ```bash
     mvn -version
     ```
   - **Note**: On Windows, Maven wrapper (`mvnw.cmd`) is included, so Maven installation is optional.

### 3. **Node.js and npm**
   - **Required Version**: Node.js 18.0.0 or higher
   - **Download**: https://nodejs.org/
   - **Verify Installation**:
     ```bash
     node -v
     npm -v
     ```

### 4. **MySQL Server**
   - **Required Version**: MySQL 8.0 or higher
   - **Download**: https://www.mysql.com/downloads/
   - **Default Credentials Setup**:
     - Username: `root`
     - Password: `8989`
     - Port: `3307`

---

## Step-by-Step Setup

### Step 1: Clone the Repository
```bash
git clone <your-repository-url>
cd EcommerceOrderTracking
```

### Step 2: MySQL Database Setup

1. **Start MySQL Server**:
   - On Windows: Use MySQL Command Line Client or start the MySQL service
   - On Mac/Linux: 
     ```bash
     sudo systemctl start mysql
     ```

2. **Create Database and User** (if not using existing credentials):
   ```sql
   CREATE DATABASE ecommerce_db;
   USE ecommerce_db;
   ```

3. **Verify Connection**:
   ```bash
   mysql -u root -p -P 3307
   # Enter password: 8989
   ```

### Step 3: Backend Setup

1. **Navigate to Project Root**:
   ```bash
   cd EcommerceOrderTracking
   ```

2. **Configure Application Properties** (Optional - Already configured):
   - The file `src/main/resources/application.properties` is already configured
   - If you need custom settings, update the database connection details:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3307/ecommerce_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
     spring.datasource.username=root
     spring.datasource.password=8989
     ```

3. **Build the Backend**:
   ```bash
   # On Windows (using Maven Wrapper)
   mvnw.cmd clean install
   
   # On Mac/Linux
   ./mvnw clean install
   
   # If Maven is installed globally
   mvn clean install
   ```

4. **Run the Backend Server**:
   ```bash
   # Correct command - Use hyphen, not colon
   mvn spring-boot:run
   
   # OR
   mvnw.cmd spring-boot:run
   ```

   **Expected Output**:
   - Server starts on `http://localhost:8080`
   - Database tables are automatically created

### Step 4: Frontend Setup

1. **Navigate to React Frontend Directory**:
   ```bash
   cd react-frontend
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Run the Development Server**:
   ```bash
   npm run dev
   ```

   **Expected Output**:
   - Frontend runs on `http://localhost:5173` (or another available port)
   - Vite development server starts with hot module replacement

4. **Build for Production** (Optional):
   ```bash
   npm run build
   ```

---

## Running the Complete Project

### Full-Stack Setup (Recommended for Development)

**Terminal 1** - Backend:
```bash
# From project root
mvn spring-boot:run
```

**Terminal 2** - Frontend:
```bash
# From react-frontend directory
cd react-frontend
npm run dev
```

### Access the Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080
- **API Documentation**: http://localhost:8080/swagger-ui.html (if Swagger is configured)

---

## Environment Configuration

### Backend Configuration Files
- **Location**: `src/main/resources/application.properties`
- **Key Properties**:
  - `server.port=8080` - Backend port
  - `spring.datasource.url` - Database connection URL
  - `jwt.secret` - JWT secret key (do NOT commit real secrets)
  - `smtp.username/password` - Email configuration

### Frontend Configuration
- **Environment File**: Create `.env` file in `react-frontend/` if needed:
  ```
  VITE_API_URL=http://localhost:8080
  ```

---

## Common Issues & Troubleshooting

### Issue 1: Maven Plugin Error
**Error**: `No plugin found for prefix 'spring'`
- **Solution**: Use correct command: `mvn spring-boot:run` (with hyphen, not colon)

### Issue 2: MySQL Connection Failed
**Error**: `java.sql.SQLException: Access denied for user 'root'@'localhost'`
- **Solutions**:
  1. Verify MySQL is running
  2. Check username and password in `application.properties`
  3. Verify MySQL port (default: 3306, project uses: 3307)
  4. Create database: `CREATE DATABASE ecommerce_db;`

### Issue 3: Port Already in Use
**Error**: `Address already in use: bind`
- **Solutions**:
  1. Kill process using the port:
     ```bash
     # Windows
     netstat -ano | findstr :8080
     taskkill /PID <PID> /F
     
     # Mac/Linux
     lsof -i :8080
     kill -9 <PID>
     ```
  2. Change port in `application.properties`: `server.port=8081`

### Issue 4: npm Dependencies Installation Failed
**Error**: `npm ERR! code ERESOLVE`
- **Solutions**:
  ```bash
  # Clear npm cache
  npm cache clean --force
  
  # Try installing with legacy peer deps
  npm install --legacy-peer-deps
  ```

### Issue 5: React Hot Module Replacement Not Working
- **Solution**: Ensure no firewall is blocking localhost communication

### Issue 6: Compilation Error with Java 21
**Error**: Target version mismatch
- **Solution**: Verify `pom.xml` has `<java.version>21</java.version>`

---

## Project Structure

```
EcommerceOrderTracking/
├── src/
│   ├── main/
│   │   ├── java/com/ecommerce/
│   │   │   ├── config/          # Configuration classes
│   │   │   ├── controller/      # REST API endpoints
│   │   │   ├── entity/          # JPA entities
│   │   │   ├── dto/             # Data Transfer Objects
│   │   │   ├── service/         # Business logic
│   │   │   ├── repository/      # Database access
│   │   │   └── exception/       # Custom exceptions
│   │   └── resources/
│   │       └── application.properties  # Application config
│   └── test/                    # Test classes
├── react-frontend/              # React + Vite frontend
│   ├── src/
│   │   ├── components/          # React components
│   │   ├── pages/               # Page components
│   │   └── App.jsx
│   └── package.json
├── pom.xml                      # Maven configuration
├── mvnw & mvnw.cmd             # Maven wrapper scripts
└── SETUP_INSTRUCTIONS.md        # This file
```

---

## Deployment Checklist

Before pushing to GitHub:

- [ ] `.gitignore` is properly configured (sensitive files excluded)
- [ ] `application.properties` has dummy/example credentials (not real ones)
- [ ] Backend builds without errors: `mvn clean install`
- [ ] Frontend builds without errors: `npm run build`
- [ ] Database scripts are documented
- [ ] All dependencies are in `pom.xml` and `package.json`
- [ ] No hardcoded credentials in code
- [ ] JWT secret is changed in production
- [ ] Email configuration is updated for production

---

## Important Security Notes

⚠️ **BEFORE PUSHING TO GITHUB**:

1. **Never commit credentials** - `.gitignore` should exclude `application.properties`
2. **Change default credentials**:
   - MySQL password
   - JWT secret key
   - Email/SMTP credentials
3. **Update sensitive data**:
   - Database username/password
   - API keys
   - JWT expiration time
4. **Create `.env` files for sensitive data** and add to `.gitignore`

---

## Additional Commands

### Backend
```bash
# Build only (no tests)
mvn clean package -DskipTests

# Run tests
mvn test

# Debug mode
mvnDebug spring-boot:run
```

### Frontend
```bash
# Run linting
npm run lint

# Preview production build
npm run preview
```

---

## Getting Help

If you encounter any issues:

1. **Check logs**:
   - Backend logs: Console output from `mvn spring-boot:run`
   - Frontend logs: Browser console (F12)

2. **Verify prerequisites** are correctly installed

3. **Try cleaning and reinstalling**:
   ```bash
   # Backend
   mvn clean install
   
   # Frontend
   npm cache clean --force
   npm install
   ```

4. **Check firewall** - Ensure ports 8080 and 5173 are not blocked

---

## Support & References

- **Spring Boot**: https://spring.io/projects/spring-boot
- **React**: https://react.dev
- **Vite**: https://vitejs.dev
- **Maven**: https://maven.apache.org
- **MySQL**: https://dev.mysql.com

---

**Last Updated**: May 1, 2026
**Version**: 1.0
