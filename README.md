
# Project Title- 👨‍💼 Employee Record Management System

**A Django application for managing employee records, finding relevant department projects, and identifying skills to learn.**

## 📸 Screenshots  

### 🏠 **Home Interface**  
<img width="1902" height="876" alt="home_page" src="https://github.com/user-attachments/assets/13e9e5bc-ca47-4268-b5d8-bc471d6b6f6c" />

### 🏢 **Admin Portal**  
<img width="1898" height="859" alt="admin skills" src="https://github.com/user-attachments/assets/2c6277d0-58ac-4788-badd-f3a677dce0fd" />
<img width="1888" height="870" alt="admin_project" src="https://github.com/user-attachments/assets/6c480f83-3877-474e-8c9e-db205351c258" />

  

### 🆔 **Employee Profile**  
<img width="1899" height="872" alt="emp_project" src="https://github.com/user-attachments/assets/b3b34cee-78b2-4127-ae45-06d4f947d967" />
<img width="1902" height="870" alt="educatio" src="https://github.com/user-attachments/assets/bca090ac-4d5f-4651-a8eb-71445e859645" />
<img width="1897" height="867" alt="emp_skill" src="https://github.com/user-attachments/assets/096d12c6-6abf-4554-b001-5a8c690a0d55" />

### 💼 **Work Experience Interface**  
<img width="1887" height="872" alt="experinece" src="https://github.com/user-attachments/assets/4f023be3-cc3c-4fc1-b899-194d430de79a" />  
### 🎓 **Education Interface**  
<img width="1902" height="870" alt="educatio" src="https://github.com/user-attachments/assets/bca090ac-4d5f-4651-a8eb-71445e859645" /> 

## 🚀 Technolonlgies Used-
 


- 🖥️ **Backend**: ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
- 🎨 **Frontend**: ![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
- 🗄️ **Database**: ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)



---

## 📌 Overview  

The **Employee Record Management System** is a **Django-based** web application designed to help organizations **store, manage, and track employee details** efficiently. It provides **secure login, record management, and data export** for HR teams.  

## ✨ Features

| Employee workspace | Admin workspace |
|---|---|
| Update personal details, education, work history, and skills | Review and manage employee records |
| Discover open projects in the employee’s department | Create department projects with required and preferred skills |
| Ask the Career Assistant which skills a project requires | Rank employee profiles using TF-IDF and cosine similarity |

## 🧠 Skill matching in practice

**For admins**, PeopleFlow recognizes aliases such as `JS` and `JavaScript`, weights skills using TF-IDF, and ranks profiles by cosine similarity.

**For employees**, the assistant shows how many required skills their profile covers. If a project requires **Python, Django, and Docker**, an employee who lists **Python and Django** sees **2 of 3 requirements covered (66.7%)**, with **Docker** suggested next.
## 🚀 Features  


---

### 💼 **Professional Experience Management**  
📋 Record and manage **past work experiences**, including:  
- 🏢 **Company Name**  
- 💰 **Salary**  
- ⏳ **Job Duration**  
- 👔 **Designation**  
- 🏬 **Department**  

---

### 🔧 **Admin Capabilities**  
👨‍💼 **Administrators** have **full control** over employee records:  
- ✏️ **Edit, update, or delete employee details**  
- ✅ **Ensure data accuracy and consistency**  

---

### 📂 **Data Export & Conversion**  
📄 Export employee details to multiple formats:  
- 📝 **PDF**  
- 📊 **Excel**  
- 📜 **CSV**  

---
 






### 📝 **Employee Signup Page**  

---
# 📥 Installation Guide  

🚀 Follow the steps below to set up and run the **Employee Record Management System** on your local machine.

## 📥 **Step 1: Clone the Repository**  

Clone the project from GitHub to your local machine:  

```bash
git clone https://github.com/PranavKulkarnipy/Employee-Record-Management-System.git
```

Navigate to the project directory:  

```bash
cd Employee-Record-Management-System
```

---

## 🏗️ **Step 2: Create a Virtual Environment**  

💡 *Creating a virtual environment ensures dependencies are managed properly.*  

```bash
python -m venv venv
```

### ▶️ **Activate Virtual Environment**  
For **Windows**:  
```bash
venv\Scripts\activate.bat
```

For **Mac/Linux**:  
```bash
source venv/bin/activate
```

---

## 🔧 **Step 3: Install Required Dependencies**  

Install Django and other dependencies:  

```bash
pip install django
```

---

## 📂 **Step 4: Navigate to the Project Directory**  

```bash
cd EmployeeRecordMgmt
```

---

## 🔑 **Step 5: Create a Superuser (Admin Access)**  

Create an admin user to manage employee records:  

```bash
python manage.py createsuperuser
```

📌 *You will be prompted to enter a username, email, and password.*  

---

## 🚀 **Step 6: Run the Development Server**  

Start the Django server:  

```bash
python manage.py runserver
```

📌 **By default, the application runs on:**  
🔗 **http://127.0.0.1:8000/**  

---

## 🛠️ **Step 7: Access the Admin Panel**  

1️⃣ Open your browser and visit:  
   🔗 **http://127.0.0.1:8000/admin/**  

2️⃣ Login using the **superuser credentials** created earlier.

✅ **You can now start managing employee records!** 🎉  

---

## 📌 **Installation Summary**  

| **Step** | **Command** |
|----------|------------|
| 🛠️ Clone Repository | `git clone https://github.com/PranavKulkarnipy/Employee-Record-Management-System.git` |
| 🌍 Navigate to Directory | `cd Employee-Record-Management-System` |
| 🏗️ Create Virtual Environment | `python -m venv venv` |
| ▶️ Activate Virtual Environment (Windows) | `venv\Scripts\activate.bat` |
| ▶️ Activate Virtual Environment (Mac/Linux) | `source venv/bin/activate` |
| 🔧 Install Django | `pip install django` |
| 📂 Navigate to Project Directory | `cd EmployeeRecordMgmt` |
| 🔑 Create Superuser | `python manage.py createsuperuser` |
| 🚀 Run Server | `python manage.py runserver` |
| 🛠️ Open Admin Panel | `http://127.0.0.1:8000/admin/` |

---

## 🎯 **Congratulations!** 🎯  

Your **Employee Record Management System** is now successfully installed and running! 🚀  

⭐ **Star the repository** on GitHub if you found it useful! 😊  



