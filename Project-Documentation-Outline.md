# Project Title
Resident and Maintenance Tracking System for Strata Councils

---

## 📌 Overview
The application is organized into two main components designed to support Strata Councils in their day‑to‑day responsibilities.

The first component focuses on resident management, providing tools for issuing or replacing FOBs, updating resident contact information in the building’s Enterphone system, scheduling move‑ins and move‑outs, and handling other routine administrative tasks.

The second component provides maintenance management capabilities. These modules support the tracking of scheduled maintenance for major equipment, managing quotes and invoices for maintenance work or projects, and assigning and monitoring tasks for contractors or onsite personnel.


---

## 🏗️ Architecture
### **Tech Stack**
- PHP (version)
- MySQL (version)
- Frontend libraries/frameworks
- Hosting environment

### **System Structure**
- `/public` — public-facing files  
- `/src` — core PHP logic  
- `/assets` — images, CSS, JS  
- `/uploads` — user-uploaded documents  
- `/config` — configuration files  

---

## 🗂️ Database Schema
Brief description of the database design.

### **Tables**
- **projects**
  - id  
  - name  
  - description  
  - status  
  - created_at  

- **documents**
  - id  
  - project_id  
  - filename  
  - file_type  
  - uploaded_at  

(Add more tables as needed.)

---

## 🔧 Installation & Setup
### **Requirements**
- PHP version  
- MySQL version  
- Required extensions (e.g., `pdo_mysql`, `fileinfo`)

### **Steps**
1. Clone the repository  
2. Import the database schema  
3. Configure environment variables  
4. Start the local server  

---

## 📁 File Upload Rules
- Allowed file types  
- Max file size  
- Sanitization rules  
- Storage path  
- Security considerations  

---

## 🚀 Usage
### **How to Add a Project**
Step-by-step instructions.

### **How to Upload Documents**
Step-by-step instructions.

### **Screenshots (optional)**
```
![Dashboard Screenshot](path/to/image.png)
```

---

## 🧪 Testing
- Manual testing steps  
- Automated tests (if applicable)

---

## 📄 License
Specify license type (MIT, GPL, proprietary, etc.)

---

## 🙋 Support / Contact
How users or collaborators can reach you.