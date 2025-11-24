<script setup>
import { ref } from "vue";

const email = ref("");
const password = ref("");

function login() {
  let users = JSON.parse(localStorage.getItem("users") || "[]");

  // ekhane dekhbe given value(email and password) er sathe mile kina?

  const user = users.find(
    (u) => u.email === email.value && u.password === password.value
  );

  //mille loggedIn True kore dibe

  if (user) {
    localStorage.setItem("loggedIn", "true");
    localStorage.setItem("currentUser", JSON.stringify(user));
    window.location.reload();
  } else {
    alert("Invalid email or password");
  }
}
</script>

<template>
  <div class="container mt-5" style="max-width: 400px">
    <h3 class="text-center mb-3">Login</h3>

    <input
      v-model="email"
      type="text"
      placeholder="Email"
      class="form-control mb-2"
    />
    <input
      v-model="password"
      type="password"
      placeholder="Password"
      class="form-control mb-3"
    />

    <button class="btn btn-primary w-100 mb-2" @click="login">Login</button>

    <p class="text-center mt-2">
      Don't have an account?
      <a href="#" @click.prevent="$emit('switchPage')">Register</a>
    </p>
  </div>
</template>
