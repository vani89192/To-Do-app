# Enhanced Todo List with localStorage and Search

## 📌 Features
- Add tasks with a single click.
- Each task has:
  - Unique ID
  - Task text
  - Completion status
- Click a task to mark as completed (line-through effect).
- Delete individual tasks.
- Real-time search filters tasks as you type.
- Tasks are saved in localStorage as a JSON array.
- Data stays even after page reload.

---

## 🛠 Tech Used
- HTML
- JavaScript
- localStorage
- DOM Manipulation

---

## 📂 Data Structure
Each task object:
```js
{
  id: 1694523409894,
  text: "Finish assignment",
  completed: false
}
