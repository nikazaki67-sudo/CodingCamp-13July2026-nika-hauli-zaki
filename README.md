# CodingCamp-13July2026-nika-hauli-zaki
mini project Coding Camp 
indigo-500">
                    </div>
                    <div class="flex gap-2 w-full sm:w-auto">
                        <button onclick="filterTasks('all')" id="filter-all" class="flex-1 sm:flex-none px-4 py-2 rounded-xl text-xs font-semibold bg-indigo-50 text-indigo-600 transition-all">Semua</button>
                        <button onclick="filterTasks('active')" id="filter-active" class="flex-1 sm:flex-none px-4 py-2 rounded-xl text-xs font-semibold text-slate-500 hover:bg-slate-50 transition-all">Aktif</button>
                        <button onclick="filterTasks('completed')" id="filter-completed" class="flex-1 sm:flex-none px-4 py-2 rounded-xl text-xs font-semibold text-slate-500 hover:bg-slate-50 transition-all">Selesai</button>
                    </div>
                </div>

                <!-- Container List -->
                <div id="todo-list" class="space-y-3"></div>

                <!-- State Kosong -->
                <div id="empty-state" class="hidden flex flex-col items-center justify-center py-12 text-center">
                    <img src="https://illustrations.popsy.co/slate/tasks.svg" alt="No tasks" class="w-48 h-48 opacity-75 mb-4">
                    <p class="text-slate-500 font-medium">Belum ada tugas yang cocok. Yuk tambah baru!</p>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript Logic -->
    <script>
        let todos = JSON.parse(localStorage.getItem('todos')) || [];
        let currentFilter = 'all';
        let searchQuery = '';

        const todoForm = document.getElementById('todo-form');
        const taskTitleInput = document.getElementById('task-title');
        const taskCategoryInput = document.getElementById('task-category');
        const editIdInput = document.getElementById('edit-id');
        const submitBtn = document.getElementById('submit-btn');
        const formTitle = document.getElementById('form-title');
        const todoListContainer = document.getElementById('todo-list');
        const emptyState = document.getElementById('empty-state');
        const searchInput = document.getElementById('search-input');
        const progressBar = document.getElementById('progress-bar');
        const progressText = document.getElementById('progress-text');

        const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
        document.getElementById('date-string').innerText = new Date().toLocaleDateString('id-ID', options);

        function saveToLocalStorage() {
            localStorage.setItem('todos', JSON.stringify(todos));
            updateProgress();
        }

        function updateProgress() {
            if (todos.length === 0) {
                progressBar.style.width = '0%';
                progressText.innerText = '0% Selesai';
                return;
            }
            const completedCount = todos.filter(todo => todo.completed).length;
            const percent = Math.round((completedCount / todos.length) * 100);
            progressBar.style.width = `${percent}%`;
            progressText.innerText = `${percent}% Selesai (${completedCount}/${todos.length})`;
        }

        function renderTodos() {
            todoListContainer.innerHTML = '';
            
            let filteredTodos = todos.filter(todo => {
                const matchesSearch = todo.title.toLowerCase().includes(searchQuery.toLowerCase());
                if (currentFilter === 'active') return !todo.completed && matchesSearch;
                if (currentFilter === 'completed') return todo.completed && matchesSearch;
                return matchesSearch;
            });

            if (filteredTodos.length === 0) {
                emptyState.classList.remove('hidden');
            } else {
                emptyState.classList.add('hidden');
                
                filteredTodos.forEach(todo => {
                    const isCompleted = todo.completed;
                    const priorityClasses = {
                        'Tinggi': 'bg-red-50 text-red-700 border-red-100',
                        'Sedang': 'bg-amber-50 text-amber-700 border-amber-100',
                        'Rendah': 'bg-green-50 text-green-700 border-green-100'
                    };

                    const todoItem = document.createElement('div');
                    todoItem.className = `flex items-center justify-between p-4 bg-white rounded-2xl border transition-all duration-300 ${isCompleted ? 'border-slate-100 opacity-60' : 'border-slate-100 hover:border-indigo-100 hover:shadow-md'}`;
                    todoItem.innerHTML = `
                        <div class="flex items-center gap-4 flex-1 min-w-0">
                            <button onclick="toggleComplete(${todo.id})" class="w-6 h-6 rounded-lg border-2 flex items-center justify-center transition-all ${isCompleted ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-300 hover:border-indigo-500'}">
                                ${isCompleted ? '<i class="fa-solid fa-check text-xs"></i>' : ''}
                            </button>
                            <div class="truncate flex-1">
                                <p class="font-semibold text-slate-800 ${isCompleted ? 'line-through text-slate-400' : ''} truncate">${todo.title}</p>
                                <div class="flex gap-2 mt-1.5 flex-wrap">
                                    <span class="px-2 py-0.5 rounded-md bg-slate-100 text-[10px] font-bold text-slate-500">${todo.category}</span>
                                    <span class="px-2 py-0.5 rounded-md border text-[10px] font-bold ${priorityClasses[todo.priority]}">${todo.priority}</span>
                                </div>
                            </div>
                        </div>
                        <div class="flex items-center gap-2 ml-4">
                            <button onclick="editTodo(${todo.id})" class="p-2 text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 rounded-lg transition-all" title="Edit">
                                <i class="fa-solid fa-pen-to-square"></i>
                            </button>
                            <button onclick="deleteTodo(${todo.id})" class="p-2 text-slate-400 hover:text-red-600 hover:bg-red-50 rounded-lg transition-all" title="Hapus">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </div>
                    `;
                    todoListContainer.appendChild(todoItem);
                });
            }
            updateProgress();
        }

        todoForm.addEventListener('submit', function(e) {
            e.preventDefault();
            const id = editIdInput.value;
            const title = taskTitleInput.value.trim();
            const category = taskCategoryInput.value;
            const priority = document.querySelector('input[name="priority"]:checked').value;

            if (id) {
                todos = todos.map(todo => {
                    if (todo.id === parseInt(id)) {
                        return { ...todo, title, category, priority };
                    }
                    return todo;
                });
                formTitle.innerText = "Tambah Tugas Baru";
                submitBtn.innerHTML = `<i class="fa-solid fa-plus text-sm"></i> Tambahkan`;
                editIdInput.value = '';
            } else {
                const newTodo = {
                    id: Date.now(),
                    title,
                    category,
                    priority,
                    completed: false
                };
                todos.push(newTodo);
            }

            taskTitleInput.value = '';
            saveToLocalStorage();
            renderTodos();
        });

        window.toggleComplete = function(id) {
            todos = todos.map(todo => {
                if (todo.id === id) {
                    return { ...todo, completed: !todo.completed };
                }
                return todo;
            });
            saveToLocalStorage();
            renderTodos();
        }

        window.editTodo = function(id) {
            const todo = todos.find(t => t.id === id);
            if (todo) {
                taskTitleInput.value = todo.title;
                taskCategoryInput.value = todo.category;
                editIdInput.value = todo.id;
                document.querySelector(`input[name="priority"][value="${todo.priority}"]`).checked = true;
                formTitle.innerText = "Edit Tugas";
                submitBtn.innerHTML = `<i class="fa-solid fa-floppy-disk text-sm"></i> Simpan Perubahan`;
                taskTitleInput.focus();
            }
        }

        window.deleteTodo = function(id) {
            if(confirm("Apakah Anda yakin ingin menghapus tugas ini?")) {
                todos = todos.filter(todo => todo.id !== id);
                saveToLocalStorage();
                renderTodos();
            }
        }

        window.filterTasks = function(filter) {
            currentFilter = filter;
            ['all', 'active', 'completed'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (f === filter) {
                    btn.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl text-xs font-semibold bg-indigo-50 text-indigo-600 transition-all";
                } else {
                    btn.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl text-xs font-semibold text-slate-500 hover:bg-slate-50 transition-all";
                }
            });
            renderTodos();
        }

        searchInput.addEventListener('input', (e) => {
            searchQuery = e.target.value;
            renderTodos();
        });

        renderTodos();
    </script>
</body>
</html>
