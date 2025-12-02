# antigravity-workspace-junit
This repo contains the code junit test case created by the Google Antigravity for Backend serverside code
# Antigravity Workspace JUnit

This repository contains **JUnit test cases** created for the **Google Antigravity backend server-side code**. It is designed to validate backend logic, ensure reliability, and provide a structured workspace for testing across backend, frontend, and database modules.

---

## 📌 Features
- **[JUnit test cases] for backend server-side code  
- **[Modular workspace] with separate folders for backend, frontend, and database  
- **[Cross-language support]: Java, TypeScript, HTML, and CSS  
- **[Developer tooling]: `.vscode` and Angular cache included for streamlined workflows  

---

## 📂 Project Structure

| Folder | Description |
| ------ | ----------- |
| **[backend] | Contains server-side code and JUnit test cases |
| **[frontend] | Angular/TypeScript-based UI components |
| **[database]| Database scripts and schema definitions |
| **[.vscode] | Editor configuration for consistent development |
| **[.angular/cache]| Angular build cache for faster compilation |

Languages used:
- **Java (56.6%)**
- **TypeScript (19.5%)**
- **HTML (18.5%)**
- **CSS (5.4%)**

---

## ⚙️ Getting Started

### Prerequisites
- **[Java 17+] (for backend and JUnit tests)  
- **[Node.js & Angular CLI] (for frontend)  
- **[Database server](MySQL/PostgreSQL depending on scripts provided)  
- **[VS Code]recommended for development  

### Installation
```bash
# Clone the repository
git clone https://github.com/shdhumale/antigravity-workspace-junit.git

# Navigate into the project
cd antigravity-workspace-junit

# Install frontend dependencies
cd frontend
npm install
```

---

## 🧪 Running Tests
To execute JUnit tests for backend:
```bash
cd backend
mvn clean test
```

Frontend tests (Angular):
```bash
cd frontend
ng test
```

---

## 🚀 Usage
- Use the **backend module** to run server-side logic and validate with JUnit.  
- The **frontend module** provides UI components that interact with backend APIs.  
- The **database module** contains schema and migration scripts to support backend services.  

---

## 📖 Contributing
Contributions are welcome!  
1. Fork the repo  
2. Create a feature branch (`git checkout -b feature-name`)  
3. Commit changes (`git commit -m "Add feature"`)  
4. Push (`git push origin feature-name`)  
5. Open a Pull Request  

---

## 📜 License
