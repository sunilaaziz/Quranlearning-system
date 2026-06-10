# 📖 Quran Learning System (ASP.NET Core MVC)

## 📌 Project Overview

The **Quran Learning System** is a web-based application built using **ASP.NET Core MVC**. It is designed to help users learn the Holy Quran online with features like reading Quran, listening to Quran audio, quizzes, and structured learning modules.

---

## 🏗️ Project Structure

```
QuranLearningSystem
│
├── Controllers
│   ├── Quran Controller (Views handling Quran learning features)
│
├── Models
│   ├── Order.cs
│
├── Views
│   ├── Quran
│   │   ├── AddQuiz.cshtml
│   │   ├── Create.cshtml
│   │   ├── Dashboard.cshtml
│   │   ├── Details.cshtml
│   │   ├── Edit.cshtml
│   │   ├── Index.cshtml
│   │   ├── ListenQuran.cshtml
│   │   ├── ReadQuran.cshtml
│   │
│   ├── Shared
│   │   ├── _ViewImports.cshtml
│   │   ├── _ViewStart.cshtml
│
├── wwwroot
│   ├── audio
│   ├── css
│
└── Order.cs
```

---

## ✨ Features

* 📖 Read Quran Online
* 🎧 Listen to Quran Audio
* 📝 Quiz System for Students
* 📊 Dashboard for learning progress
* ✏️ Create, Edit, and View Quran-related content
* 🎨 Responsive UI using CSS
* 🔊 Audio support for recitation

---

## ⚙️ Technologies Used

* ASP.NET Core MVC
* C#
* HTML5 / CSS3
* Bootstrap (if used in layout)
* JavaScript (basic interactivity)
* wwwroot static files (audio, css)

---

## 🚀 How to Run the Project

1. Clone the repository

   ```
   git clone https://github.com/yourusername/QuranLearningSystem.git
   ```

2. Open project in Visual Studio

3. Restore dependencies

4. Run the project using:

   ```
   IIS Express / Kestrel
   ```

5. Open in browser:

   ```
   https://localhost:xxxx
   ```

---

## 📂 Key Modules

### 📖 Quran Module

* Read Quran
* Listen Quran
* Dashboard
* Quiz management

### 📝 Quiz System

* Add Quiz
* Create Quiz
* View Details
* Edit/Delete Quiz

---

## 👨‍💻 Developer Notes

* Follow MVC structure strictly
* Keep views organized under `/Views/Quran`
* Store audio files in `/wwwroot/audio`
* Maintain styling in `/wwwroot/css`

---

## 📌 Future Improvements

* User Authentication (Login/Register)
* Admin Panel
* Database Integration (SQL Server / MySQL)
* Progress tracking system
* Multilingual support

---

## 📜 License

This project is for educational purposes.

---

## 💡 Author

Developed as a learning project for Quran education system using ASP.NET Core MVC.



