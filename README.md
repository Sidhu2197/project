# Full-Stack Fitness Tracking App

A comprehensive full-stack application for tracking workouts, meals, and predicting calories burned using Machine Learning.

## 🚀 Features

- **User Authentication**: Secure Sign-up, Login, Password Reset, and session-based authentication using Spring Security.
- **Dashboard Overview**: Get daily summaries of your progress, calories burned, and nutritional intake.
- **Workout Tracking**: Log daily workouts and keep a history of exercises.
- **Diet & Meal Planning**: Search for foods and track daily meal consumptions.
- **Machine Learning Integration**: Predict calorie burn based on workout intensity and duration using a dedicated Python/ML backend service.

## 💻 Tech Stack

### Frontend
- **React.js** (Vite Setup)
- **Javascript**
- **Tailwind CSS / CSS**

### Backend
- **Java Spring Boot**
- **Spring Security** (Session-based Authentication, `BCrypt` password hashing)
- **MySQL Database**
- **Hibernate / JPA**

### External Services
- **Calorie Predictor ML API**: A deployed Machine Learning model used to give accurate predictions for workout calorie burns based on physiological data.

## ⚙️ Getting Started

### Prerequisites
- Node.js (v18+)
- Java JDK (v17+)
- MySQL Database
- Maven

### Database Setup
1. Open your local MySQL instance.
2. Create a new schema named `yourdb`.
3. Update the credentials in `application.properties` to match your local setup.

### Backend Setup (Spring Boot)
1. Navigate to the backend directory:
   ```bash
   cd spring-security1-master
   ```
2. Inside `src/main/resources/application.properties`, configure your local database connection:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/yourdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=1234
   ```
3. Run the Spring Boot application using your IDE or via Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
   *The backend server will start on port `8080`.*

### Frontend Setup (React)
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install the necessary dependencies:
   ```bash
   npm install
   ```
3. Run the frontend development server:
   ```bash
   npm run dev
   ```
   *The frontend app will be accessible at `http://localhost:5173`.*

## 🔒 Security Summary
- Passwords are securely encrypted using `BCrypt`.
- Custom Spring Security implementation for role management and session validity.
- Allowed Cross-Origin Resource Sharing (CORS) across the local network mapping.

## 📌 Main API Endpoints
- **Users**: `/register`, `/login`, `/me`, `/forgot-password`
- **Workouts**: `/workouts`
- **Meals**: `/meals`, `/meals/summary`
- **Foods Search**: `/foods/search`
- **Dashboard**: `/dashboard`
- **ML Calorie Prediction**: `/api/calorie-predictions/predict`

---
> **Note**: For production deployments, never commit raw database passwords and secrets to version control. Set them as environment variables instead!
