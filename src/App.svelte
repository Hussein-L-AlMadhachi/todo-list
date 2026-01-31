<script lang="ts">
  import { flip } from 'svelte/animate';
  import { fade, slide } from 'svelte/transition';

  interface Todo {
    id: number;
    text: string;
    completed: boolean;
  }

  // State
  let todos: Todo[] = [];
  
  try {
    const stored = localStorage.getItem('todos');
    if (stored) {
      todos = JSON.parse(stored);
    } else {
      todos = [
        { id: 1, text: 'Learn Svelte', completed: false },
        { id: 2, text: 'Build a cool app', completed: true },
        { id: 3, text: 'Walk the dog', completed: false }
      ];
    }
  } catch (e) {
    console.warn('Failed to load todos', e);
  }

  let newTodoText = '';
  let editingId: number | null = null;
  let draggingItem: Todo | null = null;
  let draggingIndex: number | null = null;

  // Persist to local storage whenever todos changes
  $: {
    try {
      localStorage.setItem('todos', JSON.stringify(todos));
    } catch (e) {
      console.error('Failed to save todos to localStorage', e);
    }
  }

  // Actions
  function addTodo() {
    if (!newTodoText.trim()) return;
    const newItem = {
      id: Date.now(),
      text: newTodoText,
      completed: false
    };
    todos = [newItem, ...todos];
    newTodoText = '';
  }

  function deleteTodo(id: number) {
    todos = todos.filter(t => t.id !== id);
  }

  function toggleComplete(id: number) {
    todos = todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
  }

  function startEditing(id: number) {
    editingId = id;
  }

  function finishEditing() {
    editingId = null;
  }

  function handleKeydown(e: KeyboardEvent, id: number) {
    if (e.key === 'Enter') {
      finishEditing();
    }
  }

  // Drag and Drop
  function handleDragStart(e: DragEvent, index: number) {
    draggingItem = todos[index];
    draggingIndex = index;
    if (e.dataTransfer) {
      e.dataTransfer.effectAllowed = 'move';
      e.dataTransfer.dropEffect = 'move';
      e.dataTransfer.setData('text/plain', index.toString());
    }
  }

  function handleDragOver(e: DragEvent, index: number) {
    e.preventDefault();
    if (draggingIndex === null || draggingIndex === index) return;
    
    // Reorder array
    const newTodos = [...todos];
    const item = newTodos.splice(draggingIndex, 1)[0];
    newTodos.splice(index, 0, item);
    
    todos = newTodos;
    draggingIndex = index;
  }

  function handleDragEnd() {
    draggingItem = null;
    draggingIndex = null;
  }
</script>

<main class="container">
  <div class="card">
    <header>
      <h1>Tasks</h1>
      <p class="subtitle">{todos.filter(t => !t.completed).length} remaining</p>
    </header>

    <div class="input-group">
      <input 
        type="text" 
        placeholder="Add a new task..." 
        bind:value={newTodoText} 
        on:keydown={(e) => e.key === 'Enter' && addTodo()}
      />
      <button class="btn-add" on:click={addTodo}>
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
      </button>
    </div>

    <ul class="todo-list">
      {#each todos as todo, index (todo.id)}
        <li 
          class="todo-item" 
          class:completed={todo.completed}
          class:dragging={draggingIndex === index}
          draggable="true"
          animate:flip={{ duration: 300 }}
          transition:slide={{ duration: 200 }}
          on:dragstart={(e) => handleDragStart(e, index)}
          on:dragover={(e) => handleDragOver(e, index)}
          on:dragend={handleDragEnd}
        >
          <div class="drag-handle">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="12" r="1"></circle><circle cx="9" cy="5" r="1"></circle><circle cx="9" cy="19" r="1"></circle><circle cx="15" cy="12" r="1"></circle><circle cx="15" cy="5" r="1"></circle><circle cx="15" cy="19" r="1"></circle></svg>
          </div>

          <button class="checkbox" on:click={() => toggleComplete(todo.id)}>
            {#if todo.completed}
              <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
            {/if}
          </button>

          <div class="content">
            {#if editingId === todo.id}
              <input 
                class="edit-input"
                type="text" 
                bind:value={todo.text} 
                on:blur={finishEditing} 
                on:keydown={(e) => handleKeydown(e, todo.id)}
                autofocus
              />
            {:else}
              <span class="text" on:click={() => startEditing(todo.id)} role="button">
                {todo.text}
              </span>
            {/if}
          </div>

          <button class="btn-delete" on:click={() => deleteTodo(todo.id)} aria-label="Delete">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
          </button>
        </li>
      {/each}
    </ul>
    
    {#if todos.length === 0}
      <div class="empty-state" transition:fade>
        <p>No tasks yet. Add one above!</p>
      </div>
    {/if}
  </div>
</main>

<style>
  /* Layout */
  .container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding-top: 4rem;
    min-height: 100vh;
    font-family: var(--font-family, sans-serif);
  }

  .card {
    background: var(--color-bg-card);
    width: 100%;
    max-width: 500px;
    border-radius: var(--radius-lg);
    overflow: hidden;
    padding: 2rem;
    border: 1px solid var(--color-border-light);
  }

  header {
    margin-bottom: 2rem;
  }

  h1 {
    font-size: 2rem;
    font-weight: 700;
    color: var(--color-primary);
    margin-bottom: 0.25rem;
  }

  .subtitle {
    color: var(--color-text-secondary);
    font-size: 0.9rem;
  }

  /* Input Area */
  .input-group {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 2rem;
  }

  .input-group input {
    flex: 1;
    padding: 0.75rem 1rem;
    border-radius: var(--radius-md);
    border: 1px solid var(--color-border-input);
    background: var(--color-bg-input);
    font-size: 1rem;
    color: var(--color-text-primary);
    transition: all 0.2s;
  }

  .input-group input:focus {
    outline: none;
    border-color: var(--color-border-input-focus);
  }

  .btn-add {
    background: var(--color-primary);
    color: var(--color-text-inverse);
    border: none;
    border-radius: var(--radius-md);
    width: 46px;
    height: 46px; /* Match input height roughly */
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background 0.2s;
  }

  .btn-add:hover {
    background: var(--color-primary-hover);
  }

  /* List */
  .todo-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .todo-item {
    display: flex;
    align-items: center;
    padding: 0.75rem;
    background: var(--color-bg-card);
    border: 1px solid var(--color-border-light);
    border-radius: var(--radius-md);
    gap: 0.75rem;
    transition: transform 0.2s;
  }

  .todo-item:hover {
    background-color: var(--color-bg-card-hover);
  }

  .todo-item.dragging {
    opacity: 0.5;
    background: var(--color-bg-input);
    border-style: dashed;
  }

  .drag-handle {
    color: var(--color-border);
    cursor: grab;
    display: flex;
    align-items: center;
  }
  
  .drag-handle:active {
    cursor: grabbing;
    color: var(--color-text-secondary);
  }

  /* Checkbox */
  .checkbox {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid var(--color-border-input);
    background: transparent;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--color-success);
    transition: all 0.2s;
    padding: 0;
  }

  .todo-item.completed .checkbox {
    border-color: var(--color-success);
    background: var(--color-success-light, #e6f4ea); /* Fallback if var missing */
  }
  
  .checkbox:hover {
    border-color: var(--color-primary);
  }

  /* Text Content */
  .content {
    flex: 1;
    overflow: hidden;
  }

  .text {
    display: block;
    cursor: text;
    color: var(--color-text-primary);
    transition: color 0.2s;
    user-select: none;
  }

  .todo-item.completed .text {
    text-decoration: line-through;
    color: var(--color-text-muted);
  }

  .edit-input {
    width: 100%;
    padding: 0.25rem 0.5rem;
    font-size: 1rem;
    border: 1px solid var(--color-border-input-focus);
    border-radius: var(--radius-sm);
    outline: none;
  }

  /* Delete Button */
  .btn-delete {
    background: transparent;
    border: none;
    color: var(--color-text-primary);
    cursor: pointer;
    padding: 0.25rem;
    border-radius: var(--radius-sm);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0; /* Hidden by default */
    transition: all 0.2s;
  }

  .todo-item:hover .btn-delete, .todo-item:focus-within .btn-delete {
    opacity: 1;
  }

  .btn-delete:hover {
    background: var(--color-danger-light);
    color: var(--color-danger);
  }

  /* Empty State */
  .empty-state {
    text-align: center;
    padding: 2rem;
    color: var(--color-text-muted);
    font-style: italic;
  }
</style>

