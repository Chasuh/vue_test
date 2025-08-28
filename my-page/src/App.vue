<template>
  <div>
    <nav style="padding: 10px; background: #42b983; color: white;">
      <router-link to="/" style="margin-right: 15px; color: white;">Home</router-link>
      <router-link to="/about" style="margin-right: 15px; color: white;">About</router-link>
      <router-link to="/products" style="color: white;">Products</router-link>
    </nav>
    <main style="padding: 20px;">
      <router-view />
    </main>
  </div>
</template>

<script setup>
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
}
</style>
