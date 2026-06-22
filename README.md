# JavaScript-Logic-State-Management1
/**
 * To-Do List Application
 * --------------------------------------------------
 * Features:
 *  - Full CRUD (Create, Read, Update, Delete)
 *  - localStorage persistence
 *  - Filtering (All / Active / Completed)
 *  - Event delegation for dynamically created DOM nodes
 *  - XSS-safe rendering via escapeHTML()
 */

(function () {
  "use strict";

  // ---------------------------------------------------
  // Constants & State
  // ---------------------------------------------------
  const STORAGE_KEY = "todo-app-tasks-v1";

  /**
   * @typedef {Object} Task
   * @property {string} id
   * @property {string} text
   * @property {boolean} completed
   * @property {number} createdAt
   */

  const state = {
    /** @type {Task[]} */
    tasks: [],
    /** @type {"all"|"active"|"completed"} */
    filter: "all",
  };

  // ---------------------------------------------------
  // DOM References
  // ---------------------------------------------------
  const formEl = document.getElementById("add-form");
  const inputEl = document.getElementById("task-input");
  const listEl = document.getElementById("task-list");
  const emptyStateEl = document.getElementById("empty-state");
  const itemsLeftEl = document.getElementById("items-left");
  const filterBarEl = document.getElementById("filter-bar");
  const clearCompletedBtn = document.getElementById("clear-completed");

  // ---------------------------------------------------
  // Persistence Layer (localStorage)
  // ---------------------------------------------------
  function loadTasks() {
    try {
      const raw = window.localStorage.getItem(STORAGE_KEY);
      return raw ? JSON.parse(raw) : [];
    } catch (err) {
      console.error("Failed to load tasks from localStorage:", err);
      return [];
    }
  }

  function saveTasks() {
    try {
      window.localStorage.setItem(STORAGE_KEY, JSON.stringify(state.tasks));
    } catch (err) {
      console.error("Failed to save tasks to localStorage:", err);
    }
  }

  // ---------------------------------------------------
  // Utilities
  // ---------------------------------------------------

  /** Generates a reasonably unique id without external libraries. */
  function generateId() {
    return "t-" + Date.now().toString(36) + "-" + Math.random().toString(36).slice(2, 9);
  }

  /** Escapes HTML to prevent XSS when inserting user text via innerHTML. */
  function escapeHTML(str) {
    const div = document.createElement("div");
    div.textContent = str;
    return div.innerHTML;
  }

  // ---------------------------------------------------
  // CRUD Operations
  // ---------------------------------------------------

  /** CREATE: adds a new task to the top of the list. */
  function addTask(rawText) {
    const text = rawText.trim();
    if (!text) return;

    /** @type {Task} */
    const newTask = {
      id: generateId(),
      text,
      completed: false,
      createdAt: Date.now(),
    };

    state.tasks.unshift(newTask);
    saveTasks();
    render();
  }

  /** UPDATE: toggles completed status. */
  function toggleTaskCompleted(id) {
    const task = state.tasks.find((t) => t.id === id);
    if (!task) return;
    task.completed = !task.completed;
    saveTasks();
    render();
  }

  /** UPDATE: edits task text (used by inline editing). */
  function updateTaskText(id, newText) {
    const trimmed = newText.trim();
    const task = state.tasks.find((t) => t.id === id);
    if (!task) return;
    if (trimmed) {
      task.text = trimmed;
    }
    saveTasks();
    render();
  }

  /** DELETE: removes a task by id. */
  function deleteTask(id) {
    state.tasks = state.tasks.filter((t) => t.id !== id);
    saveTasks();
    render();
  }

  /** DELETE (bulk): removes all completed tasks. */
  function clearCompleted() {
    state.tasks = state.tasks.filter((t) => !t.completed);
    saveTasks();
    render();
  }

  // ---------------------------------------------------
  // Filtering (READ)
  // ---------------------------------------------------
  function getFilteredTasks() {
    switch (state.filter) {
      case "active":
        return state.tasks.filter((t) => !t.completed);
      case "completed":
        return state.tasks.filter((t) => t.completed);
      default:
        return state.tasks;
    }
  }

  function setFilter(filter) {
    state.filter = filter;
    render();
  }

  // ---------------------------------------------------
  // Rendering
  // ---------------------------------------------------

  function createTaskElement(task) {
    const li = document.createElement("li");
    li.className = "task-item" + (task.completed ? " is-completed" : "");
    li.dataset.id = task.id;

    li.innerHTML = `
      <input
        type="checkbox"
        class="task-item__checkbox"
        ${task.completed ? "checked" : ""}
        aria-label="Mark task as ${task.completed ? "active" : "completed"}"
      />
      <span class="task-item__text" tabindex="0" role="textbox" aria-label="Task text, double-click to edit">
        ${escapeHTML(task.text)}
      </span>
      <div class="task-item__actions">
        <button type="button" class="task-item__icon-btn task-item__icon-btn--edit" aria-label="Edit task" title="Edit">
          &#9998;
        </button>
        <button type="button" class="task-item__icon-btn task-item__icon-btn--delete" aria-label="Delete task" title="Delete">
          &#10005;
        </button>
      </div>
    `;

    return li;
  }

  function render() {
    const filtered = getFilteredTasks();

    // Clear and rebuild the list (simple + reliable for this scale of app)
    listEl.innerHTML = "";

    if (filtered.length === 0) {
      emptyStateEl.hidden = false;
    } else {
      emptyStateEl.hidden = true;
      const fragment = document.createDocumentFragment();
      filtered.forEach((task) => fragment.appendChild(createTaskElement(task)));
      listEl.appendChild(fragment);
    }

    // Update items-left counter
    const remaining = state.tasks.filter((t) => !t.completed).length;
    itemsLeftEl.textContent = `${remaining} item${remaining === 1 ? "" : "s"} left`;

    // Update active filter button styling
    Array.from(filterBarEl.querySelectorAll(".filter-btn")).forEach((btn) => {
      btn.classList.toggle("is-active", btn.dataset.filter === state.filter);
    });

    // Disable "Clear completed" if nothing to clear
    const hasCompleted = state.tasks.some((t) => t.completed);
    clearCompletedBtn.disabled = !hasCompleted;
    clearCompletedBtn.style.opacity = hasCompleted ? "1" : "0.4";
    clearCompletedBtn.style.cursor = hasCompleted ? "pointer" : "default";
  }

  // ---------------------------------------------------
  // Inline Editing
  // ---------------------------------------------------
  function enterEditMode(li, task) {
    const span = li.querySelector(".task-item__text");
    if (!span) return;

    const input = document.createElement("input");
    input.type = "text";
    input.className = "task-item__edit-input";
    input.value = task.text;
    input.maxLength = 200;

    span.replaceWith(input);
    input.focus();
    input.setSelectionRange(input.value.length, input.value.length);

    let committed = false;

    function commit() {
      if (committed) return;
      committed = true;
      updateTaskText(task.id, input.value);
    }

    function cancel() {
      if (committed) return;
      committed = true;
      render(); // discard changes, re-render original state
    }

    input.addEventListener("blur", commit);
    input.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        commit();
      } else if (e.key === "Escape") {
        e.preventDefault();
        cancel();
      }
    });
  }

  // ---------------------------------------------------
  // Event Listeners (with delegation for dynamic content)
  // ---------------------------------------------------

  // CREATE: form submission
  formEl.addEventListener("submit", (e) => {
    e.preventDefault();
    addTask(inputEl.value);
    inputEl.value = "";
    inputEl.focus();
  });

  // Delegated listener for all task-list interactions
  // (checkbox toggle, edit, delete, text click-to-edit)
  listEl.addEventListener("click", (e) => {
    const li = e.target.closest(".task-item");
    if (!li) return;

    const id = li.dataset.id;
    const task = state.tasks.find((t) => t.id === id);
    if (!task) return;

    if (e.target.classList.contains("task-item__checkbox")) {
      toggleTaskCompleted(id);
      return;
    }

    if (e.target.closest(".task-item__icon-btn--delete")) {
      deleteTask(id);
      return;
    }

    if (
      e.target.closest(".task-item__icon-btn--edit") ||
      e.target.classList.contains("task-item__text")
    ) {
      enterEditMode(li, task);
      return;
    }
  });

  // Allow keyboard users to enter edit mode with Enter on focused text
  listEl.addEventListener("keydown", (e) => {
    if (e.key !== "Enter") return;
    const span = e.target.closest(".task-item__text");
    if (!span) return;
    const li = span.closest(".task-item");
    const task = state.tasks.find((t) => t.id === li.dataset.id);
    if (task) enterEditMode(li, task);
  });

  // Filter buttons (delegated)
  filterBarEl.addEventListener("click", (e) => {
    const btn = e.target.closest(".filter-btn");
    if (!btn) return;
    setFilter(btn.dataset.filter);
  });

  // Clear completed
  clearCompletedBtn.addEventListener("click", () => {
    if (clearCompletedBtn.disabled) return;
    clearCompleted();
  });

  // ---------------------------------------------------
  // Init
  // ---------------------------------------------------
  function init() {
    state.tasks = loadTasks();
    render();
  }

  init();
})();
