# 📚 Library API Testing using Postman

This repository contains a Postman collection for testing a Library Management REST API. The project demonstrates API testing fundamentals using Postman, including request automation, dynamic data generation, response validation, and variable management.

---

## 🚀 Project Overview

The collection performs end-to-end testing for the following API operations:

- ➕ Add a new book
- 📖 Retrieve a book by ID
- 🗑️ Delete a book

The generated Book ID is automatically saved after creating a book and reused in the following requests.

---

## 🛠️ Technologies Used

- Postman
- JavaScript (Postman Scripts)
- REST API
- JSON

---

## 📂 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/Addbook.php` | Add a new book |
| GET | `/GetBook.php?ID={BookID}` | Retrieve a book |
| DELETE | `/DeleteBook.php` | Delete a book |

---

## ✅ Features

- Automated API testing using Postman
- Dynamic test data generation
- Pre-request Scripts
- Test Scripts
- Collection Variables
- Automatic ID extraction from responses
- Response validation
- Status code verification

---

## 🧪 Test Workflow

1. Generate random book information.
2. Send a **POST** request to create a new book.
3. Store the generated Book ID as a collection variable.
4. Send a **GET** request using the stored Book ID.
5. Send a **DELETE** request using the same Book ID.
6. Validate API responses using automated Postman tests.

---

## ✔️ Implemented Validations

- Response status code is **200**
- Book creation is successful
- Book deletion is successful
- Generated Book ID is stored and reused automatically

---

## 📁 Project Structure

```
Library API Testing.postman_collection.json
```

---

## 🌐 API Base URL

```
https://rahulshettyacademy.com/Library/
```

---

## 🖥️ Project Website

```
https://asaqa988.github.io/Api-Library-System-/get.html
```

---

## 📌 Learning Objectives

This project was created to practice:

- REST API Testing
- Postman Collections
- Request Chaining
- Collection Variables
- JavaScript Test Scripts
- API Response Validation

---

## 👨‍💻 Author

Amer Nawasreh

GitHub: https://github.com/AmerMoNa
