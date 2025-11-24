<script setup>
import TodoApp from './components/TodoApp.vue'
import Login from './components/Login.vue'
import Register from './components/Register.vue'
import { ref } from 'vue'

// ekhane Check korbe je User login kina??

const isLoggedIn = localStorage.getItem('loggedIn') === 'true'

// Track which page to show if not logged in
const page = ref('login')   // 'login' or 'register'


// Function to switch pages
function switchPage(p) {
  page.value = p
}
</script>

<template>

  <div>
    <!-- Login hoile e todo app e dhukbe -->

    <template v-if="isLoggedIn">
      <TodoApp />
    </template>

    <!-- Jodi Login False hoy egula dekhabe -->
    
    <template v-else>
      <Login v-if="page === 'login'" @switchPage="switchPage('register')" />
      <Register v-else @switchPage="switchPage('login')" />
    </template>
  </div>
</template>
