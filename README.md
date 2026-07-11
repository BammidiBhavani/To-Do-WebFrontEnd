# To-Do-WebFrontEnd

# 📋 Bhavani's Task Dashboard

A beautiful, interactive task management dashboard built with vanilla HTML, CSS, and JavaScript. This single-page application helps you organize, track, and manage your daily tasks with an intuitive interface.

![Dashboard Preview](https://via.placeholder.com/800x400/1d4e7c/ffffff?text=Bhavani's+Task+Dashboard)

## ✨ Features

### 🎯 Core Functionality
- **Add Tasks** - Quickly add new tasks with title and description
- **Task Status Management** - Track tasks as "Not Started", "In Progress", or "Completed"
- **Edit Tasks** - Modify task titles and descriptions on the fly
- **Delete Tasks** - Remove tasks from any list (pending or completed)
- **Complete Tasks** - Mark tasks as completed with one click

### 📊 Visual Dashboard
- **Real-time Statistics** - View completion percentages for all task statuses
- **Side-by-Side Layout** - Pending tasks on the left, completed tasks and stats on the right
- **Priority Indicators** - Each task shows its priority level (High, Moderate, Low)
- **Status Badges** - Color-coded badges for quick status identification

### 🎨 UI/UX Highlights
- **Modern Design** - Clean, professional interface with subtle shadows and gradients
- **Responsive Layout** - Adapts to different screen sizes
- **Interactive Elements** - Hover effects and smooth transitions
- **User Profile** - Personalized sidebar with avatar and user details

## 🚀 Quick Start

### Installation
1. Clone or download this repository
2. Open `index.html` in your web browser
3. No dependencies or build tools required!

### Basic Usage
1. **Add a Task**: Type your task in the input field and click "Add new task" or press Enter
2. **Complete a Task**: Click the "✅ mark complete" button on any pending task
3. **Edit a Task**: Click the "✎ edit" button on any task card
4. **Delete a Task**: Click the "🗑️ delete" button on any task card

## 📁 Project Structure

```
project/
├── index.html          # Main HTML file with embedded CSS and JavaScript
└── README.md          # Project documentation
```

## 🛠️ Technical Details

### Built With
- **HTML5** - Semantic markup
- **CSS3** - Custom styling with modern design patterns
- **JavaScript (ES6)** - Vanilla JS for all functionality
- **Google Fonts (Inter)** - Clean typography

### Key Features Implemented

#### Task Management
```javascript
// Task object structure
{
    id: 'unique-id',
    title: 'Task Title',
    description: 'Task description',
    priority: 'High' | 'Moderate' | 'Low',
    status: 'Not Started' | 'In Progress' | 'Completed',
    createdOn: 'DD/MM/YYYY',
    completedAt: 'just now' | null
}
```

#### CRUD Operations
- **Create**: Add new tasks via input field
- **Read**: View tasks in pending and completed lists
- **Update**: Edit task details or change status
- **Delete**: Remove tasks from the system

## 🎯 Use Cases

### Personal Task Management
- Daily to-do lists
- Project task tracking
- Priority-based planning

### Team Collaboration
- Share the dashboard for team task visibility
- Track progress across team members
- Quick status updates

### Project Planning
- Break down projects into manageable tasks
- Track completion progress
- Identify bottlenecks

## 🔧 Customization Guide

### Changing User Details
```html
<!-- In the sidebar section -->
<div class="avatar">BB</div>  <!-- Change initials -->
<div class="user-name">Your Name</div>
<div class="user-email">your.email@example.com</div>
```

### Modifying Sample Tasks
```javascript
// In the JavaScript section
let tasks = [
    {
        id: 't1',
        title: 'Your Task Title',
        description: 'Your task description',
        priority: 'High', // or 'Moderate', 'Low'
        status: 'Not Started', // or 'In Progress', 'Completed'
        createdOn: 'DD/MM/YYYY',
        completedAt: null,
    }
    // Add more tasks...
];
```

### Styling Customization
- **Colors**: Modify the `:root` variables or specific CSS properties
- **Layout**: Adjust grid columns in `.task-dashboard-row`
- **Spacing**: Modify `padding` and `margin` values

## 📱 Responsive Design

The dashboard adapts to different screen sizes:
- **Desktop**: Full 2-column layout
- **Tablet**: Flexible grid with adjusted spacing
- **Mobile**: Stacked layout with touch-friendly buttons

## 🔒 Data Persistence

Currently, tasks are stored in memory and reset on page refresh. For persistent storage, you can:
1. **Local Storage**: Save tasks to browser localStorage
2. **Backend API**: Connect to a REST API or database
3. **Export/Import**: Add JSON export/import functionality

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👩‍💻 Author

**Bammidi Bhavani**
- Email: bammidibhavani6@gmail.com

## 🙏 Acknowledgments

- Design inspired by modern dashboard patterns
- Built with vanilla JavaScript for maximum compatibility
- Focused on clean, accessible UI/UX

---

## 📸 Screenshots

### Main Dashboard View
*The complete dashboard showing tasks, stats, and user profile*

### Task Management
*Add, edit, complete, and delete tasks seamlessly*

### Progress Tracking
*Visual statistics showing task completion percentages*

---

**Made with ❤️ by Bammidi Bhavani**
