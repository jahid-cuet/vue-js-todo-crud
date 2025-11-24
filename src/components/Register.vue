<script setup>
import { ref } from "vue";

const name = ref("");
const email = ref("");
const password = ref("");

// Ekhane dekhbe je sobgula value diyeche kina ,, jodi nah hoy tahole alert dibe.

function register() {
  if (!name.value || !email.value || !password.value) {
    alert("All fields are required");
    return;
  }

  // Ekhane Existing users gulu nibe then check korbe jodi agee same email thake tahole alert dibe

  let users = JSON.parse(localStorage.getItem("users") || "[]");

  if (users.some((u) => u.email === email.value)) {
    alert("Email already registered");
    return;
  }

  // Register hoye gelo ekhane

  users.push({
    name: name.value,
    email: email.value,
    password: password.value,
  });

  localStorage.setItem("users", JSON.stringify(users));

  alert("Registration successful! Please login.");

  // Switch to login page

  $emit("switchPage");
}
</script>

<template>
  <div class="container mt-5" style="max-width: 400px">
    <h3 class="text-center mb-3">Register</h3>

    <input
      v-model="name"
      type="text"
      placeholder="Full Name"
      class="form-control mb-2"
    />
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

    <button class="btn btn-success w-100 mb-2" @click="register">
      Register
    </button>

    <p class="text-center mt-2">
      Already have an account?
      <a href="#" @click.prevent="$emit('switchPage')">Login</a>
    </p>
  </div>
</template>
