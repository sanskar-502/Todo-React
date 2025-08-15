Alright — I’ll give you a **complete README.md** for your Todo app based on the code you shared, with explanations, setup instructions, features, and even code snippets so someone else can run it easily.

---

# 📝 React Todo App with Context API & LocalStorage

A simple yet functional **Todo List Application** built using **React**, **Context API**, and **LocalStorage** for persistent data storage.  
This app allows users to **add, edit, delete, and toggle completion** of todos, with all data saved in the browser.

---

## 📌 Features

- ➕ **Add Todos** — Add new tasks with a title and mark them incomplete by default.
- ✏ **Edit Todos** — Update the text of any todo.
- ✅ **Toggle Complete** — Mark tasks as done/undone.
- ❌ **Delete Todos** — Remove any task from the list.
- 💾 **Persistent Storage** — Todos are stored in `localStorage` so they stay after refresh.
- 🎨 **Styled with Tailwind CSS** — Responsive and minimal UI.
- 🛠 **Global State Management** — Using React's Context API.

---

## 🛠 Tech Stack

- **React** (Hooks: `useState`, `useEffect`, `useContext`)
- **Context API** (Global state management)
- **Tailwind CSS** (Styling)
- **LocalStorage** (Persistent data)

---

## 📂 Project Structure

```

src/
│
├── components/
│   ├── TodoForm.jsx        # Form to add new todos
│   ├── TodoItem.jsx        # Each individual todo item
│
├── contexts/
│   ├── TodoContext.js      # Context, provider, and custom hook
│   ├── index.js            # Exports context utilities
│
├── App.jsx                 # Main app component
└── main.jsx                # Entry point

````

---

## ⚙ Installation & Setup

1️⃣ **Clone the Repository**

```bash
git clone https://github.com/sanskar-502/Todo-React.git
cd react-todo-app
````

2️⃣ **Install Dependencies**

```bash
npm install
```

3️⃣ **Run the Development Server**

```bash
npm run dev
```

4️⃣ **Open in Browser**

Visit [http://localhost:5173](http://localhost:5173) (if using Vite).

---

## 📜 Usage

* Type a todo in the input box and click **Add**.
* Click the **✏️ icon** to edit a todo, then click **📁 icon** to save.
* Click the **checkbox** to mark as complete/incomplete.
* Click **❌ icon** to delete a todo.
* Data automatically saves in browser storage.

---

## 🔍 Code Overview

### Context Setup (`contexts/TodoContext.js`)

```javascript
import { createContext, useContext } from "react";

export const TodoContext = createContext({
    todos: [],
    addTodo: () => {},
    updateTodo: () => {},
    deleteTodo: () => {},
    toggleComplete: () => {}
});

export const useTodo = () => useContext(TodoContext);
export const TodoProvider = TodoContext.Provider;
```

### Adding a Todo (`App.jsx`)

```javascript
const addTodo = (todo) => {
  setTodos((prev) => [{ id: Date.now(), ...todo }, ...prev]);
};
```

### Sync with LocalStorage

```javascript
useEffect(() => {
  const storedTodos = JSON.parse(localStorage.getItem("todos"));
  if (storedTodos?.length) setTodos(storedTodos);
}, []);

useEffect(() => {
  localStorage.setItem("todos", JSON.stringify(todos));
}, [todos]);
```

---

## 🎨 UI Preview

![Todo App Screenshot](https://via.placeholder.com/800x400?text=Todo+App+Screenshot)

---

## 🚀 Deployment

You can deploy this app easily using:

* **Vercel** — [https://vercel.com](https://vercel.com)
* **Netlify** — [https://netlify.com](https://netlify.com)

Example:

```bash
npm run build
# Deploy /dist folder to hosting platform
```

---

## 🧑‍💻 Author

**Your Name**
GitHub: [@sanskar-502](https://github.com/sanskar-502/)

---

## 📄 License

This project is licensed under the **MIT License** — free to use and modify.

```
