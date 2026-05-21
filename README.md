# Library-management-sys

# 📚 Premier University Library Management System

![Premier University](https://img.shields.io/badge/Premier%20University-Chittagong-blue?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-CSE%203210%20Internet%20Programming-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Tech](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS%20%7C%20Node.js%20%7C%20MongoDB-orange?style=for-the-badge)

---

## 📌 Project Overview

The **Premier University Library Management System** is a full-stack web application developed as the final project for the course **CSE 3210: Internet Programming** at Premier University, Chittagong. The system provides a comprehensive, role-based digital library platform that enables administrators, teachers, and students to manage and access library resources in an efficient, automated, and user-friendly manner.

Traditional library management methods are slow, error-prone, and difficult to scale. This project addresses those limitations by offering a dynamic, responsive, and database-driven solution built entirely using modern web technologies.

---

## 🎯 Objectives

- Design and implement a complete full-stack library management system.
- Apply role-based access control for three distinct user roles: **Admin**, **Teacher**, and **Student**.
- Build a dynamic book catalog with real-time availability tracking.
- Develop an issue and return system with due date and overdue detection.
- Allow teachers to upload course materials and students to download them.
- Provide a notice board, contact form, and feedback collection system.
- Ensure full responsiveness across desktop, tablet, and mobile devices.
- Apply practical knowledge of HTML, CSS, JavaScript, Node.js, Express.js, MongoDB, and REST APIs.

---

## 🧰 Technologies Used

| Technology       | Purpose                                  |
|------------------|------------------------------------------|
| HTML5            | Structure of webpages                    |
| CSS3             | Styling, layout, and responsiveness      |
| JavaScript       | Logic, dynamic content, and AJAX         |
| JSON             | Data format for API communication        |
| Node.js          | Backend runtime environment              |
| Express.js       | Web framework for REST APIs              |
| MongoDB          | Database for storing all data            |
| Mongoose         | ODM for MongoDB                          |
| JWT              | Authentication tokens                    |
| bcryptjs         | Password hashing                         |
| VS Code          | Code editor                              |
| Git              | Version control                          |

---

## 🗂️ Project Structure

```
premier-university-library/
│
├── public/
│   ├── home.html               # Landing page
│   ├── about.html              # About page
│   ├── services.html           # Services page
│   ├── product-list.html       # Book catalog
│   ├── product-details.html    # Book details
│   ├── blog.html               # Library blog
│   ├── faq.html                # FAQ page
│   ├── contact.html            # Contact page
│   ├── index.html              # Login / Signup
│   ├── admin.html              # Admin dashboard
│   ├── student.html            # Student dashboard
│   └── teacher.html            # Teacher dashboard
│
├── models/
│   ├── Book.js                 # Book schema
│   ├── Issue.js                # Issue schema
│   └── User.js                 # User schema
│
├── routes/
│   ├── books.js                # Book API routes
│   ├── issues.js               # Issue/return API routes
│   └── auth.js                 # Authentication routes
│
├── middleware/
│   └── auth.js                 # JWT middleware
│
├── style.css                   # Global stylesheet
├── script.js                   # Frontend JavaScript
└── server.js                   # Express server entry point
```

---

## 👥 User Roles & Features

### 🔴 Admin
- Add, edit, and delete books in the catalog
- Issue books to students and process returns
- Monitor real-time book availability
- Post notices to all dashboards
- Manage user accounts
- View contact messages and feedback

### 🟡 Teacher
- Browse the full book catalog
- Upload course materials (PDFs, documents)
- Manage and delete uploaded files
- View library notices

### 🟢 Student
- Browse and search the book catalog
- View currently issued books and due dates
- Download course materials uploaded by teachers
- View library notices and announcements

---

## ⚙️ Key Implementation Highlights

### Role-Based Authentication (JWT)
Users are authenticated using JSON Web Tokens. Upon successful login, the system identifies the user's role and redirects them to the appropriate dashboard.

```javascript
async function doLogin() {
  const user = document.getElementById('loginUser').value;
  const password = document.getElementById('loginPass').value;
  const response = await PULib.loginAccount({ user, password });

  if (response.token) {
    sessionStorage.setItem('pu_user', JSON.stringify(response.user));
    window.location.href = response.user.role === 'admin' ? 'admin.html' :
                           response.user.role === 'teacher' ? 'teacher.html' : 'student.html';
  }
}
```

### Dynamic Book Catalog
Books are fetched from the MongoDB backend and rendered dynamically with live search and filter functionality.

```javascript
async function renderBooks() {
  const books = await PULib.fetchBooks();
  const search = document.getElementById('bookSearch').value.toLowerCase();
  const filtered = books.filter(b =>
    b.title.toLowerCase().includes(search) ||
    b.author.toLowerCase().includes(search)
  );
  document.getElementById('booksBody').innerHTML = filtered.map(b => `
    <tr>
      <td>${b.id}</td>
      <td><strong>${b.title}</strong></td>
      <td>${b.author}</td>
      <td>${b.category}</td>
      <td>${b.available} / ${b.quantity}</td>
    </tr>
  `).join('');
}
```

### Book Issue & Return API
The backend automatically manages book availability whenever a book is issued or returned.

```javascript
router.post('/', auth, async (req, res) => {
  const { studentId, bookId, dueDate } = req.body;
  const book = await Book.findById(bookId);
  if (book.available < 1) return res.status(400).json({ error: 'No copies available' });

  book.available--;
  await book.save();

  const issue = new Issue({ studentId, bookId, bookTitle: book.title, dueDate });
  await issue.save();
  res.json(issue);
});
```

---

## 📱 Responsive Design

The entire application is fully responsive and adapts to all screen sizes using CSS media queries.

```css
@media (max-width: 900px) {
  .nav-links {
    display: none;
  }
  .hamburger {
    display: flex;
  }
  .section {
    padding: 40px 20px;
  }
  .detail-grid {
    grid-template-columns: 1fr;
  }
}
```

---

## ✅ Testing Summary

| Feature              | Status  |
|----------------------|---------|
| Navigation Links     | ✅ Pass |
| User Login           | ✅ Pass |
| Add Book (Admin)     | ✅ Pass |
| Issue Book           | ✅ Pass |
| Return Book          | ✅ Pass |
| File Upload (Teacher)| ✅ Pass |
| File Download        | ✅ Pass |
| Notice Board         | ✅ Pass |
| Contact Form         | ✅ Pass |
| Mobile Responsiveness| ✅ Pass |

---

## 🐛 Challenges & Solutions

| # | Challenge | Solution |
|---|-----------|----------|
| 1 | API fetch failing due to wrong endpoint | Fixed URL to `/api/books` with async/await |
| 2 | Login not redirecting to correct dashboard | Added role-based redirect logic |
| 3 | Book availability not updating after return | Added `book.available++` before saving |
| 4 | File upload failing for large files | Added 5MB validation check |
| 5 | Mobile menu overlapping page content | Increased z-index to 1000 |
| 6 | Image preview not showing in blog | Implemented `reader.onload` correctly |
| 7 | Session lost after page refresh | Added `requireAuth()` on each dashboard |

---

## 👨‍💻 Team — Loop Infinity

| Name | Student ID | Role |
|------|-----------|------|
| Sakibul Hasan | 0222410005101072 | Project Lead & Frontend Developer |
| Mohammad Fahim | 0222420005101077 | Backend Logic & CRUD Developer |
| Md Tarek Aziz | 022420005101073 | UI/UX & Student Portal Developer |
| Joyanta Chowdhury Obik | 0222420005101054 | Teacher Portal & QA Tester |

---

## 🏛️ Academic Information

| Field | Detail |
|-------|--------|
| University | Premier University, Chittagong |
| Department | Computer Science & Engineering |
| Course | CSE 3210: Internet Programming |
| Semester | 3rd — Spring 2026 |
| Section | B |
| Submitted To | Yakinur Rahman, Lecturer, Dept. of CSE |

---

> *Developed with dedication by Loop Infinity Team — Premier University, Chittagong.*
