<p align="center">

  <a href="https://github.com/shahidazam2020-oss/Libarary-Mangement-System-GCMS/stargazers">
    <img src="https://img.shields.io/github/stars/shahidazam2020-oss/Libarary-Mangement-System-GCMS?style=social&cacheSeconds=60" alt="GitHub Stars">
  </a>
  <a href="https://github.com/shahidazam2020-oss/Libarary-Mangement-System-GCMS/forks">
    <img src="https://img.shields.io/github/forks/shahidazam2020-oss/Libarary-Mangement-System-GCMS?style=social&cacheSeconds=60" alt="GitHub Forks">
  </a>
  <a href="https://github.com/shahidazam2020-oss/Libarary-Mangement-System-GCMS/commits">
    <img src="https://img.shields.io/github/last-commit/shahidazam2020-oss/Libarary-Mangement-System-GCMS?display_timestamp=committer&style=flat-square" alt="Last Commit">
  </a>
</p>

# 📚 Library Management System (GCMS)

## 📌 Project Overview

The **Library Management System (GCMS)** is a database-driven application developed using **Microsoft Access** to manage and organize the daily operations of a library. The system provides a structured way to maintain information about books, authors, categories, library members, staff, and book issuing/returning activities.

The system is designed to reduce manual record-keeping, improve data organization, and make it easier for library staff to search, update, and generate reports from library records.

---

## 🎯 Purpose of the Project

**The main purpose of this project is to provide an efficient database system for managing library resources and transactions.**

**It helps library staff to:**

* Manage book collections
* Store author information
* Organize books according to categories
* Register and manage library members
* Maintain staff information
* Record book issuing transactions
* Record book return dates
* Calculate/manage fines
* Search and analyze library records
* Generate useful library reports

---

## 🗂️ Main Database Components

**The system contains several interconnected tables for storing and managing library information.**

### 📖 Book Collection

The **BookCollection** table stores information about books available in the library, including:

* Book ID
* Book Name
* Author ID
* Category ID
* Purchase Price
* Number of Pages

This allows the library to maintain a complete inventory of its books.

### ✍️ Author Data

The **AuthorData** table maintains information about book authors, including:

* Author ID
* Author Name
* Country
* Life Status
* Monthly Income

**The author information is connected with the books in the collection.**

### 🏷️ Category Management

The **Category** table organizes books into different categories.

It contains:

* Category ID
* Category Name

**This makes it easier to classify and search for books.**

### 👥 Library Members

The **LibraryMember** table maintains information about people registered with the library, including member identification and membership information.

It contains fields such as:

* Member ID
* Membership Date
* Name
* Address
* Phone

### 👨‍💼 Staff Management

The **StaffPErsonnal** table stores information about library staff members, including:

* Staff ID
* Staff Name
* Address
* Phone
* Appointment Date

**This information can also be associated with book issuing transactions.**

### 📚 Book Issue & Return

The **BookIssue** table manages book circulation and records transactions when books are issued to members.

**Important fields include:**

* Issue Number
* Book ID
* Member ID
* Staff ID
* Issue Date
* Return Date
* Fine

**This component allows the library to track which member has borrowed a particular book and when it should be returned.**

---

## 📊 Reports

**The system includes several predefined reports that can help library management analyze its records.**

**Examples include:**

* **Book Issue Between Desired Period**
* **Book Issue by Desired Category**
* **Book Issue by Desired Authors**
* **Book Issue After 30 June 2018**
* **Book Issued by Staff**
* **Member Issued Books**
* **Book Issue by Category**
* **Book Issue by Authors**
* **Category Wise Books**
* **Author Wise Books**

**These reports make it easier to obtain useful information without manually searching through database records.**

---

## 🖥️ Forms

**The project also includes Microsoft Access forms that provide a user-friendly interface for entering and managing information.**

*Available forms include:*

* **Book Issue Form**
* **Book Collection Form**
* **Library Member Form**
* **Book Category Form**
* **Staff Personnel Form**
* **Author Data Form**

**These forms allow users to add, update, and manage database records efficiently.**

---

## 🔗 Database Relationships

**The database uses relationships between its tables to maintain organized and consistent data.**

**The major relationships include:**

```text
AuthorData
     │
     └── BookCollection
              │
              ├── Category
              │
              └── BookIssue
                       ├── LibraryMember
                       └── StaffPErsonnal
```

**For example, a book can be associated with an author and category, while a book issue transaction connects the book with a library member and the staff member who processed the transaction.**

---

## ⚙️ Software & Technologies

* **Microsoft Access**
* **Microsoft Access Database (.accdb)**
* **Relational Database Design**
* **Tables**
* **Forms**
* **Queries**
* **Reports**
* **Database Relationships**

---

## 💡 Use of the Software

This software can be used by:

* 📚 **Libraries** to manage their book collections
* 👨‍💼 **Librarians** to manage issuing and returning books
* 👥 **Library staff** to maintain member records
* 🏫 **Schools and colleges** to manage academic libraries
* 🎓 **Universities** to organize library resources
* 🏢 **Small organizations** that require a basic library database

**The system is particularly useful for libraries that want to replace manual registers or spreadsheets with a structured database solution.**

---

## ⭐ Key Features

* ✅ Book inventory management
* ✅ Author management
* ✅ Category management
* ✅ Member registration
* ✅ Staff management
* ✅ Book issuing management
* ✅ Book return tracking
* ✅ Fine management
* ✅ Multiple database forms
* ✅ Predefined reports
* ✅ Relational database structure
* ✅ Organized and searchable records

---

## 📁 Project File

**The main database file is:**

```text
LibararyMangementSystem GCMS.accdb
```

> **Note:** The filename contains the spelling `LibararyMangementSystem`; this is retained from the original project file.

---

## 🚀 How to Use

1. Install **Microsoft Access**.
2. Download or clone this repository.
3. Open the `.accdb` database file using Microsoft Access.
4. Open the available forms to manage library data.
5. Add or update books, authors, categories, members, and staff.
6. Use the **Book Issue Form** to record book transactions.
7. Use the available reports to analyze library records.

---

## 🎓 Project Objective

This project demonstrates the practical implementation of a **relational database management system** using Microsoft Access. It focuses on database design, relationships, data management, forms, queries, and reporting to provide a complete solution for basic library management.

---

## 👨‍💻 About the Developer

<div align="center">

# Shahid Azam

**Computer Science | Artificial Intelligence | Database Projects**

I am a Computer Science graduate with an interest in Artificial Intelligence, Machine Learning, Python development, and practical software projects.

This repository represents my work on a School Management System database project, demonstrating my interest in structured information management and database technologies.

- 🎓 **Degree / Field:** MS in Computer Science (Specialization in Artificial Intelligence)
- 🏆 **Achievements:** Designed and executed 30+ machine learning and data visualization projects delivering actionable insights
- 🎯 **Focus Areas:** Data Visualization, AI/ML, Big Data Mining
- 📬 **Contact:** shahidazam2020@gmail.com
- <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" width="18" height="18" valign="middle" /> WhatsApp: <a href="https://wa.me/+923412772594" target="_blank">Chat on WhatsApp</a>

### 🔬 Research Interests

📊 Data Analysis • 🔬 Research • 🤖 Machine Learning • 🔐 Cybersecurity • 🌐 IoT

`Artificial Intelligence` · `Machine Learning` · `Deep Learning` · `Healthcare AI` · `Predictive Modeling` · `Explainable AI` · `Natural Language Processing` · `Large Language Models`

---
<br>

<a href="https://github.com/shahidazam2020-oss">
<img src="https://img.shields.io/badge/GitHub-Follow%20My%20Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="Follow on GitHub">
</a>

<a href="https://www.linkedin.com/in/shahid-azam-mughal-787b58235">
<img src="https://img.shields.io/badge/LinkedIn-Connect%20With%20Me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn">
</a>

<a href="https://github.com/shahidazam2020-oss">
<img src="https://img.shields.io/badge/Explore-My%20Repositories-238636?style=for-the-badge&logo=github&logoColor=white" alt="Explore repositories">
</a>

</div>

---

## 🤝 Contributing

**Suggestions and improvements are welcome.**

**If you would like to contribute:**

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your modifications.
5. Submit a pull request describing your improvements.
**For database changes, preserve a backup of the original `.accdb` file before making modifications.**


---
# ⭐ If You Find This Project Useful

If this project helps you understand machine learning for healthcare prediction, consider:

⭐ **Starring the repository**

🍴 **Forking the project**

🐛 **Opening an issue**

## 📜 License

A license has not been specified for this project.

If you intend to make the source and project available for reuse, consider adding an appropriate open-source license. Until then, do not assume that others have permission to redistribute or modify the project.

---
### ⭐ If you find this project interesting, consider starring the repository!

<div align="center">

**Built with Microsoft Access | Developed by Shahid Azam**

*Learning, building, and improving through practical software projects.*

</div>

---
<p align="center">
  <b>🧠 Learn Machine Learning • 💻 Build Models • 📊 Analyze Data • 🚀 Create Projects</b>
</p>

<p align="center">
  Made with ❤️ for learning, experimentation, and continuous improvement.
</p>
