<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold">Dashboard</h1>
    <p class="mt-2">You are logged in as <b>admin</b>.</p>
    <button @click="logout" class="mt-4 bg-red-500 text-white px-4 py-2 rounded">
      Logout
    </button>
  </div>
</template>

<script setup>
import { useRouter } from "vue-router";
import { setAuth } from "../router";

const router = useRouter();

function logout() {
  setAuth(false);
  router.push("/login");
}
</script>
