To-Do List Web Application
A simple, elegant, and fully functional To-Do List application built with vanilla JavaScript, HTML, and CSS. This project demonstrates core front-end development concepts without relying on any external frameworks or libraries.

🚀 Features
Add New Tasks: Quickly add tasks with the input field

Mark Tasks Complete: Toggle task completion with checkboxes

Delete Tasks: Remove tasks with confirmation

Filter Tasks: View All, Active, or Completed tasks

Persistent Storage: Tasks are saved in browser's localStorage

Task Statistics: Real-time count of total, active, and completed tasks

Responsive Design: Works seamlessly across different devices

Clean UI: Modern, intuitive interface with smooth animations

🛠️ Technologies Used
HTML5: Semantic structure

CSS3: Modern styling with flexbox and transitions

Vanilla JavaScript: DOM manipulation and event handling

LocalStorage: Data persistence

📁 Project Structure
text
todo-list/
│
├── index.html          # Main HTML file (contains all code)
├── (Optional separated files):
│   ├── style.css       # Stylesheet (if separated)
│   └── script.js       # JavaScript (if separated)
🎯 Core Learning Objectives
This project demonstrates:

DOM Manipulation: Dynamically creating, updating, and removing elements

Event Handling: Click, submit, and change events

State Management: Managing application state with JavaScript objects

Local Storage: Persisting data between browser sessions

Array Methods: Filter, map, and forEach for data manipulation

CSS Transitions: Smooth UI interactions

🚀 Quick Start
Method 1: Single HTML File
Save the provided code as index.html

Open directly in a browser or use a local server

Method 2: Using Live Server (Recommended)
bash
# Install live-server globally
npm install -g live-server

# Navigate to project directory and run
live-server
Method 3: VS Code Live Server
Open the project in VS Code

Install the "Live Server" extension

Right-click index.html and select "Open with Live Server"

📖 How to Use
Adding Tasks:

Type your task in the input field

Click "Add Task" or press Enter

Completing Tasks:

Click the checkbox next to any task

Completed tasks will be visually distinguished

Deleting Tasks:

Click the "Delete" button on any task

Confirm deletion in the dialog

Filtering Tasks:

Use the filter buttons to view:

All: All tasks

Active: Incomplete tasks only

Completed: Finished tasks only

💡 Key JavaScript Concepts Demonstrated
Event Listeners
javascript
addBtn.addEventListener('click', addTask);
taskInput.addEventListener('keypress', handleEnterKey);
DOM Manipulation
javascript
const taskItem = document.createElement('li');
taskItem.className = `task-item ${task.completed ? 'completed' : ''}`;
taskList.appendChild(taskItem);
Array Methods
javascript
// Filter active tasks
const activeTasks = tasks.filter(task => !task.completed);

// Toggle completion status
tasks = tasks.map(task => task.id === id ? 
  { ...task, completed: !task.completed } : task
);
Local Storage
javascript
// Save tasks
localStorage.setItem('tasks', JSON.stringify(tasks));

// Load tasks
const tasks = JSON.parse(localStorage.getItem('tasks')) || [];
🎨 Customization
Changing Colors
Modify the CSS variables in the style section:

css
/* Primary color */
background-color: #3498db;

/* Success color for completed tasks */
border-left-color: #27ae60;

/* Danger color for delete buttons */
background-color: #e74c3c;
Adding New Features
Due dates for tasks

Task categories or tags

Drag and drop reordering

Task editing functionality

Dark mode toggle

🔧 Browser Compatibility
Chrome (recommended)

Firefox

Safari

Edge

*Note: Requires a modern browser with ES6+ support*

🚀 Potential Enhancements
Task editing functionality

Due dates and reminders

Task categories/tags

Drag and drop reordering

Keyboard shortcuts

Export/import tasks

Dark/Light theme toggle

Task search functionality

📄 License
This project is open source and available under the MIT License.

🤝 Contributing
Feel free to fork this project and submit pull requests for any improvements!

