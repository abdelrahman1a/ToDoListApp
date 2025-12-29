# 📝 Task Management App

**Live Demo:** [https://resonant-sprinkles-a45bf3.netlify.app/](https://resonant-sprinkles-a45bf3.netlify.app/)

## 📌 Overview

This project is a **Task Management (To-Do) Web Application** built as part of my **Full Stack Development learning journey**.

The main goal of this app is to practice **core front-end fundamentals**, understand **DOM manipulation**, **event handling**, and how application state works using **pure JavaScript**.

---

## 🎯 Learning Objectives

Through this project, I focused on:

* Understanding how JavaScript interacts with HTML & CSS
* Working with events and event delegation
* Managing application state using arrays and objects
* Dynamically rendering UI elements
* Using `data-*` attributes to link UI elements with data
* Applying clean and readable code structure

---

## 🛠️ Tech Stack

* **HTML5** – Structure of the application
* **CSS3** – Styling and layout
* **JavaScript (Vanilla JS)** – Logic, DOM manipulation, and interactivity

> No frameworks or libraries were used. Everything is built from scratch to strengthen fundamentals.

---

## ⚙️ App Features

### ✅ Add New Task

* User can enter a task title
* Task is added dynamically to the list

### ✏️ Edit Task

* Each task has an **Edit** button
* Clicking edit allows updating the task title

### ✔️ Mark Task as Done

* Each task has a **Done** button
* When clicked:

  * Task background turns green
  * Task status toggles between done / not done

### 🗑️ Delete Task

* User can delete a task
* Confirmation message appears before deletion

### 📦 Local Storage Support

* Tasks are saved in **Local Storage**
* Data persists after page refresh

---

## 🧠 How It Works (Concepts Used)

### 🔹 State Management

Tasks are stored in an array of objects:

```js
{
  title: "Task title",
  isDone: false
}
```

### 🔹 Dynamic Rendering

* Tasks are rendered using a loop (`forEach`)
* Each task is displayed with buttons generated dynamically

### 🔹 Data Attributes

Each button stores its task index using:

```html
data-index="0"
```

This allows identifying which task was clicked.

### 🔹 Event Delegation

Instead of adding events to every button, a single event listener is used on the parent container.
This improves performance and keeps code clean.

---

## 📁 Project Structure

```
/project
│
├── index.html
├── style.css
└── script.js
```

---

## 🚀 Future Improvements

* Add task categories
* Add due dates
* Improve UI/UX
* Convert project to React in the future

---

## 👨‍💻 Author

**Abdelrahman Ahmed**
Learning Full Stack Development
Focused on building strong fundamentals before using frameworks

---

## ⭐ Notes

This project is intentionally built using **plain JavaScript** to fully understand how things work under the hood before moving to frameworks like React or Angular.

---

✅ *This README reflects my learning progress and hands-on practice with real code, not just theory.*
