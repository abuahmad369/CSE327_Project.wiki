# 💻 Architectural Design Pattern for Campuscast E Voting System: Model View Controller (MVC)

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>

## 🎯 Overview
The **Campuscast E Voting System** is a secure and reliable web based voting platform designed for universities.  
It allows three main types of users:
- **Voter** – can register, log in, and cast a secure vote.
- **Candidate** – can view election results and performance.
- **Admin** – manages elections, candidates, and voters.

The system’s goal is to provide a tamper proof, hacker free, and user friendly electronic voting experience.

## ⭐ Chosen Architectural Design Pattern
### **Model View Controller (MVC)**

---

# **How CampusCast Fits MVC**

## **Model**
Our Model is **Supabase**:

- Database tables like `users`
- Fields such as `email`, `role`, `password_hash`
- Data is fetched using:
  - `.select()`
  - `.eq()`
  - `.single()`

This represents the **data layer**.

## **View**
Your View is the **HTML and CSS**:

- `login.html`
- `reg.html`
- `style.css`

These files render:

- Forms
- Inputs
- Messages
- Dashboards

This represents what the user interacts with.

## **Controller**
Your Controller is your **JavaScript logic**:

- `loginValidation.js`
- `loginUser()` function inside the login page
- Form submit handlers
- Routing based on user role

This layer connects the View and the Model.

---

## 🔹 Reason for Choosing MVC
The MVC architecture cleanly separates the application into three major layers:

| **Layer** | **Purpose** | **Campuscast Example** |
|-----------|-------------|------------------------|
| **Model** | Represents the data and database operations. | Handles entities such as `User`, `Voter`, `Candidate`, `Election`, and `Vote`. |
| **View** | The front end user interface that displays information and receives input. | HTML, CSS, and JS pages where users log in, vote, and view results. |
| **Controller** | Contains the business logic and connects Models and Views. | `VoteController`, `AuthController`, and `ElectionController` manage logic and validation. |

This structure makes the system:
- **Modular**
- **Maintainable**
- **Secure**
- **Scalable**

---

## 🔐 Security Enhanced Layered MVC Architecture
To ensure the system is hacker free, the MVC pattern is combined with additional security layers.  
This structure aligns with a three tier architecture.

### 🛡️ Security Features

| **Security Feature** | **Description** |
|----------------------|-----------------|
| **Authentication and Authorization** | Confirms user identity and grants access based on roles. |
| **Role Based Access Control (RBAC)** | Prevents unauthorized actions. |
| **Encryption** | Passwords are hashed and votes can be encrypted before storage. |
| **Audit Logging** | Tracks system actions for transparency. |
| **Input Validation and Sanitization** | Prevents SQL Injection, XSS, and CSRF attacks. |
| **Database Constraints** | Ensures one vote per user and maintains integrity. |

---

## 🧱 Supporting Design Patterns
In addition to MVC, supporting patterns can be integrated for a cleaner structure:

- **Repository Pattern**  
- **Observer Pattern**  
- **Singleton Pattern**

---

## ⚙️ Example Data Flow
1. Voter logs in through the View and Controller authenticates credentials through the Model.  
2. Voter casts a vote and the Controller stores the encrypted vote through the Model.  
3. Candidate views results fetched by the Controller and rendered through the View.  
4. Admin manages the election through Controller logic connected to the Model.

---

## 📊 Benefits

| **Benefit** | **Description** |
|--------------|----------------|
| **Separation of Concerns** | Each component has a clear responsibility. |
| **Enhanced Security** | Sensitive logic is centralized in the Controller. |
| **Scalability** | Supports additional elections or reporting modules. |
| **Maintainability** | Simplifies debugging and updates. |
| **Framework Compatibility** | Works with Django, Laravel, Spring Boot, Express, and others. |

---

## 🧮 Visual Overview
<img width="1435" height="498" alt="mvc-diagram" src="https://github.com/user-attachments/assets/42226b4e-11f2-434e-9f5f-87cf79bacc75" />
