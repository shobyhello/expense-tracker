# 💰 Smart Expense Tracker (Java + Spring Boot + AWS + SQL)

A backend project to track users and expenses, built with **Java OOP, Spring Boot, MySQL, and deployed on AWS (RDS + EC2).**  

🌍 **Live Demo:** [http://YOUR-EC2-IP:8080/api/expenses](http://YOUR-EC2-IP:8080/api/expenses)  

---

## 🚀 Features
- User Management (Create, Fetch Users)  
- Expense Management (Add, Fetch Expenses)  
- REST APIs with JSON responses  
- SQL Database with **AWS RDS**  
- Cloud deployment on **AWS EC2**  

---

## 🛠️ Tech Stack
- **Java 17**  
- **Spring Boot 3**  
- **MySQL / AWS RDS**  
- **AWS EC2** (for deployment)  
- **Maven**  
- **Postman** (API testing)  

---

## 📂 Project Structure
```
expense-tracker/
 ├── src/main/java/com/example/expensetracker/
 │   ├── controller/   # REST Controllers
 │   ├── model/        # Entities (User, Expense)
 │   ├── repository/   # JPA Repositories
 │   ├── service/      # Business logic
 │   └── ExpenseTrackerApplication.java
 ├── src/main/resources/
 │   ├── application.properties
 │   ├── schema.sql   # Auto-create tables
 │   └── data.sql     # Sample data
 ├── pom.xml
 └── README.md
```

---

## ▶️ How to Run Locally
1. Clone repo:
   ```bash
   git clone https://github.com/shobyhello/expense-tracker.git
   cd expense-tracker
   ```
2. Setup MySQL database:
   ```sql
   create database expense_db;
   ```
3. Update `application.properties` with your DB credentials.  
4. Run:
   ```bash
   mvn spring-boot:run
   ```
5. Test APIs:
   - `GET http://localhost:8080/api/users`  
   - `POST http://localhost:8080/api/users`  
   - `GET http://localhost:8080/api/expenses`  
   - `POST http://localhost:8080/api/expenses`  

---

## 🌩️ Deploy to AWS

### 1. Setup RDS
- Create **MySQL RDS** instance in AWS.  
- Allow public access (port **3306**).  
- Copy endpoint & credentials.  

### 2. Update Spring Boot Config
In `application.properties`:
```properties
spring.datasource.url=jdbc:mysql://YOUR_RDS_ENDPOINT:3306/expense_db
spring.datasource.username=admin
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```

### 3. Package JAR
```bash
mvn clean package -DskipTests
```

### 4. Launch EC2
- Start an **Ubuntu EC2** instance.  
- Allow **8080** (API) + **22** (SSH).  

### 5. Deploy JAR
```bash
scp -i your-key.pem target/expense-tracker-1.0.0.jar ubuntu@EC2_PUBLIC_IP:/home/ubuntu/
ssh -i your-key.pem ubuntu@EC2_PUBLIC_IP
java -jar expense-tracker-1.0.0.jar
```

### 6. Access API
```bash
http://EC2_PUBLIC_IP:8080/api/expenses
```

---

## 📬 API Examples

### Create User
```http
POST /api/users
Content-Type: application/json

{
  "name": "Alice",
  "email": "alice@example.com"
}
```

### Create Expense
```http
POST /api/expenses
Content-Type: application/json

{
  "category": "Food",
  "amount": 200.5,
  "date": "2025-09-14",
  "user": { "id": 1 }
}
```

---

## 📌 Author
👤 **Shoaib Ahmed**  
🔗 GitHub: [shobyhello](https://github.com/shobyhello)  
