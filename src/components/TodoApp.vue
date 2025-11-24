<script setup>
import { ref, watch } from "vue";

const newTodo = ref("");
const todos = ref([]);

// Local storage theke value get kora hocche

try {
  const savedTodos = localStorage.getItem("todos");
  todos.value = savedTodos ? JSON.parse(savedTodos) : [];
} catch (e) {
  console.error("Error loading todos from localStorage:", e);
  todos.value = [];
}

// Ekhane todos change hole save change hobe

watch(
  todos,
  (newVal) => {
    localStorage.setItem("todos", JSON.stringify(newVal));
  },
  { deep: true }
);

// Ekhane Current User er Todo Ana hobe

const currentUser = JSON.parse(localStorage.getItem("currentUser") || "{}");

// Ekhane Todo Add kora hobe

function addTodo() {
  if (newTodo.value.trim() === "") return;
  todos.value.push({
    id: Date.now(), // chaile random o use kora jabe bt ekhane(date use korate) extra library lagtese nah.
    text: newTodo.value,
    completed: false,
  });
  newTodo.value = "";
}

// Eta item er complete structure change kora hoy(cross deya hoy complete hoile)

function toggleTodo(todo) {
  todo.completed = !todo.completed;
}

// Eta Delete er jonne
//filter() use kore matching todo ke list theke ber kore dey

function deleteTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id);
}

// Eta Edit er jonne
//prompt() use kore user theke new value niye oi todo item er text update kore
function editTodo(todo) {
  const updated = prompt("Edit todo", todo.text);
  if (updated !== null && updated.trim() !== "") {
    todo.text = updated;
  }
}

// eta logout er jonno

function logout() {
  localStorage.removeItem("loggedIn");
  localStorage.removeItem("currentUser");
  window.location.reload();
}
</script>

<template>
  <div class="container mt-5 todo-app">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <span class="me-3">Welcome, {{ currentUser.name }}</span>
      </div>
    </div>

    <div class="input-section mb-3 d-flex gap-2">
      <input
        v-model="newTodo"
        placeholder="Add new todo"
        class="form-control"
      />
      <button @click="addTodo" class="btn btn-primary">Add</button>
    </div>

    <ul class="list-group mb-5">
      <li
        v-for="todo in todos"
        :key="todo.id"
        :class="{ 'list-group-item-success': todo.completed }"
      >
        <span @click="toggleTodo(todo)" style="cursor: pointer">{{
          todo.text
        }}</span>
        <div>
          <button @click="editTodo(todo)" class="btn btn-sm btn-warning me-2">
            Edit
          </button>
          <button @click="deleteTodo(todo.id)" class="btn btn-sm btn-danger">
            Delete
          </button>
        </div>
      </li>
    </ul>

    <button class="btn btn-secondary" @click="logout">Logout</button>
  </div>
</template>
