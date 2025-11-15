<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TaskMaster - Your Daily Task Manager</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --success: #4cc9f0;
            --danger: #f72585;
            --warning: #f8961e;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #6c757d;
            --border: #dee2e6;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--dark);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            color: white;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }
        
        .subtitle {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .app-container {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        @media (max-width: 768px) {
            .app-container {
                grid-template-columns: 1fr;
            }
        }
        
        .card {
            background: white;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        
        .card-header {
            background: var(--primary);
            color: white;
            padding: 15px 20px;
            font-size: 1.2rem;
            font-weight: 600;
        }
        
        .card-body {
            padding: 20px;
        }
        
        .input-group {
            display: flex;
            margin-bottom: 20px;
        }
        
        .task-input {
            flex: 1;
            padding: 12px 15px;
            border: 2px solid var(--border);
            border-radius: 8px 0 0 8px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        
        .task-input:focus {
            border-color: var(--primary);
            outline: none;
        }
        
        .add-btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 0 20px;
            border-radius: 0 8px 8px 0;
            cursor: pointer;
            font-size: 1.1rem;
            transition: background 0.3s;
        }
        
        .add-btn:hover {
            background: var(--secondary);
        }
        
        .stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .stat-card {
            background: var(--light);
            border-radius: 8px;
            padding: 15px;
            text-align: center;
        }
        
        .stat-value {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: var(--gray);
        }
        
        .task-list {
            max-height: 400px;
            overflow-y: auto;
        }
        
        .task-item {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            border-bottom: 1px solid var(--border);
            transition: background 0.2s;
        }
        
        .task-item:hover {
            background: #f8f9fa;
        }
        
        .task-item:last-child {
            border-bottom: none;
        }
        
        .task-checkbox {
            margin-right: 12px;
            transform: scale(1.2);
        }
        
        .task-content {
            flex: 1;
        }
        
        .task-text {
            font-size: 1rem;
            margin-bottom: 5px;
        }
        
        .task-time {
            font-size: 0.8rem;
            color: var(--gray);
        }
        
        .task-actions {
            display: flex;
            gap: 10px;
        }
        
        .task-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            padding: 5px;
            border-radius: 4px;
            transition: background 0.2s;
        }
        
        .edit-btn {
            color: var(--warning);
        }
        
        .edit-btn:hover {
            background: rgba(248, 150, 30, 0.1);
        }
        
        .delete-btn {
            color: var(--danger);
        }
        
        .delete-btn:hover {
            background: rgba(247, 37, 133, 0.1);
        }
        
        .completed .task-text {
            text-decoration: line-through;
            color: var(--gray);
        }
        
        .empty-state {
            text-align: center;
            padding: 30px;
            color: var(--gray);
        }
        
        .empty-state i {
            font-size: 3rem;
            margin-bottom: 15px;
            opacity: 0.5;
        }
        
        .section-title {
            font-size: 1.3rem;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--border);
            color: var(--secondary);
        }
        
        .tabs {
            display: flex;
            margin-bottom: 20px;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .tab {
            flex: 1;
            text-align: center;
            padding: 12px;
            background: white;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .tab.active {
            background: var(--primary);
            color: white;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .edit-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .modal-content {
            background: white;
            border-radius: 12px;
            width: 90%;
            max-width: 500px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .modal-header {
            display: flex;
            justify-content: between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .modal-title {
            font-size: 1.3rem;
            font-weight: 600;
            color: var(--dark);
        }
        
        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--gray);
        }
        
        .modal-body {
            margin-bottom: 20px;
        }
        
        .modal-actions {
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }
        
        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        
        .btn-primary:hover {
            background: var(--secondary);
        }
        
        .btn-secondary {
            background: var(--light);
            color: var(--dark);
        }
        
        .btn-secondary:hover {
            background: var(--border);
        }
        
        footer {
            text-align: center;
            color: white;
            margin-top: 30px;
            opacity: 0.8;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-tasks"></i> TaskMaster</h1>
            <p class="subtitle">Your daily task management solution</p>
        </header>
        
        <div class="app-container">
            <div class="card">
                <div class="card-header">
                    <i class="fas fa-plus-circle"></i> Add New Task
                </div>
                <div class="card-body">
                    <div class="input-group">
                        <input type="text" class="task-input" id="taskInput" placeholder="Enter a new task...">
                        <button class="add-btn" id="addTaskBtn">
                            <i class="fas fa-plus"></i>
                        </button>
                    </div>
                    
                    <div class="stats">
                        <div class="stat-card">
                            <div class="stat-value" id="totalTasks">0</div>
                            <div class="stat-label">Total Tasks</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-value" id="completedTasks">0</div>
                            <div class="stat-label">Completed</div>
                        </div>
                    </div>
                    
                    <div class="task-list" id="pendingTasksList">
                        <!-- Pending tasks will be added here dynamically -->
                    </div>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">
                    <i class="fas fa-list-alt"></i> Task Overview
                </div>
                <div class="card-body">
                    <div class="tabs">
                        <button class="tab active" data-tab="all">All Tasks</button>
                        <button class="tab" data-tab="pending">Pending</button>
                        <button class="tab" data-tab="completed">Completed</button>
                    </div>
                    
                    <div class="tab-content active" id="all-tasks">
                        <h3 class="section-title">All Tasks</h3>
                        <div class="task-list" id="allTasksList">
                            <!-- All tasks will be added here dynamically -->
                        </div>
                    </div>
                    
                    <div class="tab-content" id="pending-tasks">
                        <h3 class="section-title">Pending Tasks</h3>
                        <div class="task-list" id="pendingOverviewList">
                            <!-- Pending tasks will be added here dynamically -->
                        </div>
                    </div>
                    
                    <div class="tab-content" id="completed-tasks">
                        <h3 class="section-title">Completed Tasks</h3>
                        <div class="task-list" id="completedTasksList">
                            <!-- Completed tasks will be added here dynamically -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>TaskMaster &copy; 2023 - Organize your day, achieve your goals</p>
        </footer>
    </div>
    
    <!-- Edit Task Modal -->
    <div class="edit-modal" id="editModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Edit Task</h3>
                <button class="close-btn" id="closeModal">&times;</button>
            </div>
            <div class="modal-body">
                <input type="text" class="task-input" id="editTaskInput" placeholder="Edit task...">
            </div>
            <div class="modal-actions">
                <button class="btn btn-secondary" id="cancelEdit">Cancel</button>
                <button class="btn btn-primary" id="saveEdit">Save Changes</button>
            </div>
        </div>
    </div>
    
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const taskInput = document.getElementById('taskInput');
            const addTaskBtn = document.getElementById('addTaskBtn');
            const pendingTasksList = document.getElementById('pendingTasksList');
            const allTasksList = document.getElementById('allTasksList');
            const pendingOverviewList = document.getElementById('pendingOverviewList');
            const completedTasksList = document.getElementById('completedTasksList');
            const totalTasksEl = document.getElementById('totalTasks');
            const completedTasksEl = document.getElementById('completedTasks');
            const tabs = document.querySelectorAll('.tab');
            const tabContents = document.querySelectorAll('.tab-content');
            const editModal = document.getElementById('editModal');
            const editTaskInput = document.getElementById('editTaskInput');
            const closeModal = document.getElementById('closeModal');
            const cancelEdit = document.getElementById('cancelEdit');
            const saveEdit = document.getElementById('saveEdit');
            
         
            let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
            let currentEditIndex = null;
            
            function init() {
                renderTasks();
                updateStats();
               
                tabs.forEach(tab => {
                    tab.addEventListener('click', () => {
                        const tabId = tab.getAttribute('data-tab');
                        switchTab(tabId);
                    });
                });
                
                closeModal.addEventListener('click', closeEditModal);
                cancelEdit.addEventListener('click', closeEditModal);
                saveEdit.addEventListener('click', saveTaskEdit);
                
                addTaskBtn.addEventListener('click', addTask);
                taskInput.addEventListener('keypress', function(e) {
                    if (e.key === 'Enter') {
                        addTask();
                    }
                });
            }

            function addTask() {
                const taskText = taskInput.value.trim();
                
                if (taskText === '') {
                    alert('Please enter a task!');
                    return;
                }
                
                const newTask = {
                    id: Date.now(),
                    text: taskText,
                    completed: false,
                    createdAt: new Date().toLocaleString(),
                    completedAt: null
                };
                
                tasks.push(newTask);
                saveTasks();
                renderTasks();
                updateStats();
                
                taskInput.value = '';
                taskInput.focus();
            }
            
            function renderTasks() {
                renderPendingTasks();
                renderAllTasks();
                renderPendingOverview();
                renderCompletedTasks();
            }
       
            function renderPendingTasks() {
                const pendingTasks = tasks.filter(task => !task.completed);
                
                if (pendingTasks.length === 0) {
                    pendingTasksList.innerHTML = `
                        <div class="empty-state">
                            <i class="fas fa-check-circle"></i>
                            <p>No pending tasks!<br>Add a new task to get started.</p>
                        </div>
                    `;
                    return;
                }
                
                pendingTasksList.innerHTML = pendingTasks.map(task => `
                    <div class="task-item" data-id="${task.id}">
                        <input type="checkbox" class="task-checkbox" onchange="toggleTask(${task.id})">
                        <div class="task-content">
                            <div class="task-text">${task.text}</div>
                            <div class="task-time">Added: ${task.createdAt}</div>
                        </div>
                        <div class="task-actions">
                            <button class="task-btn edit-btn" onclick="openEditModal(${task.id})">
                                <i class="fas fa-edit"></i>
                            </button>
                            <button class="task-btn delete-btn" onclick="deleteTask(${task.id})">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }
           
            function renderAllTasks() {
                if (tasks.length === 0) {
                    allTasksList.innerHTML = `
                        <div class="empty-state">
                            <i class="fas fa-clipboard-list"></i>
                            <p>No tasks yet!<br>Add your first task to get started.</p>
                        </div>
                    `;
                    return;
                }
                
                allTasksList.innerHTML = tasks.map(task => `
                    <div class="task-item ${task.completed ? 'completed' : ''}" data-id="${task.id}">
                        <input type="checkbox" class="task-checkbox" ${task.completed ? 'checked' : ''} onchange="toggleTask(${task.id})">
                        <div class="task-content">
                            <div class="task-text">${task.text}</div>
                            <div class="task-time">
                                ${task.completed ? `Completed: ${task.completedAt}` : `Added: ${task.createdAt}`}
                            </div>
                        </div>
                        <div class="task-actions">
                            <button class="task-btn edit-btn" onclick="openEditModal(${task.id})">
                                <i class="fas fa-edit"></i>
                            </button>
                            <button class="task-btn delete-btn" onclick="deleteTask(${task.id})">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }
            
            function renderPendingOverview() {
                const pendingTasks = tasks.filter(task => !task.completed);
                
                if (pendingTasks.length === 0) {
                    pendingOverviewList.innerHTML = `
                        <div class="empty-state">
                            <i class="fas fa-check-circle"></i>
                            <p>No pending tasks!<br>All tasks are completed.</p>
                        </div>
                    `;
                    return;
                }
                
                pendingOverviewList.innerHTML = pendingTasks.map(task => `
                    <div class="task-item" data-id="${task.id}">
                        <input type="checkbox" class="task-checkbox" onchange="toggleTask(${task.id})">
                        <div class="task-content">
                            <div class="task-text">${task.text}</div>
                            <div class="task-time">Added: ${task.createdAt}</div>
                        </div>
                        <div class="task-actions">
                            <button class="task-btn edit-btn" onclick="openEditModal(${task.id})">
                                <i class="fas fa-edit"></i>
                            </button>
                            <button class="task-btn delete-btn" onclick="deleteTask(${task.id})">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }
            
            function renderCompletedTasks() {
                const completedTasks = tasks.filter(task => task.completed);
                
                if (completedTasks.length === 0) {
                    completedTasksList.innerHTML = `
                        <div class="empty-state">
                            <i class="fas fa-tasks"></i>
                            <p>No completed tasks yet.<br>Complete a task to see it here.</p>
                        </div>
                    `;
                    return;
                }
                
                completedTasksList.innerHTML = completedTasks.map(task => `
                    <div class="task-item completed" data-id="${task.id}">
                        <input type="checkbox" class="task-checkbox" checked onchange="toggleTask(${task.id})">
                        <div class="task-content">
                            <div class="task-text">${task.text}</div>
                            <div class="task-time">Completed: ${task.completedAt}</div>
                        </div>
                        <div class="task-actions">
                            <button class="task-btn delete-btn" onclick="deleteTask(${task.id})">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }
            
            function toggleTask(id) {
                const taskIndex = tasks.findIndex(task => task.id === id);
                if (taskIndex !== -1) {
                    tasks[taskIndex].completed = !tasks[taskIndex].completed;
                    tasks[taskIndex].completedAt = tasks[taskIndex].completed ? new Date().toLocaleString() : null;
                    saveTasks();
                    renderTasks();
                    updateStats();
                }
            }
            
            function deleteTask(id) {
                if (confirm('Are you sure you want to delete this task?')) {
                    tasks = tasks.filter(task => task.id !== id);
                    saveTasks();
                    renderTasks();
                    updateStats();
                }
            }
            
            function openEditModal(id) {
                const taskIndex = tasks.findIndex(task => task.id === id);
                if (taskIndex !== -1) {
                    currentEditIndex = taskIndex;
                    editTaskInput.value = tasks[taskIndex].text;
                    editModal.style.display = 'flex';
                    editTaskInput.focus();
                }
            }
            
            function closeEditModal() {
                editModal.style.display = 'none';
                currentEditIndex = null;
            }
            
            function saveTaskEdit() {
                if (currentEditIndex !== null) {
                    const newText = editTaskInput.value.trim();
                    if (newText === '') {
                        alert('Task cannot be empty!');
                        return;
                    }
                    
                    tasks[currentEditIndex].text = newText;
                    saveTasks();
                    renderTasks();
                    closeEditModal();
                }
            }
            
            function switchTab(tabId) {
                tabs.forEach(tab => {
                    if (tab.getAttribute('data-tab') === tabId) {
                        tab.classList.add('active');
                    } else {
                        tab.classList.remove('active');
                    }
                });
                
                tabContents.forEach(content => {
                    if (content.id === `${tabId}-tasks`) {
                        content.classList.add('active');
                    } else {
                        content.classList.remove('active');
                    }
                });
            }
            
            function updateStats() {
                const total = tasks.length;
                const completed = tasks.filter(task => task.completed).length;
                
                totalTasksEl.textContent = total;
                completedTasksEl.textContent = completed;
            }
            
            function saveTasks() {
                localStorage.setItem('tasks', JSON.stringify(tasks));
            }
            
            window.toggleTask = toggleTask;
            window.deleteTask = deleteTask;
            window.openEditModal = openEditModal;
            
            init();
        });
    </script>
</body>
</html>
