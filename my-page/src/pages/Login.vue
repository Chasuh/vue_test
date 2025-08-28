<template>
  <div class="p-8 max-w-md mx-auto text-center">
    <h1 class="text-2xl font-bold mb-4">Login</h1>
    <form @submit.prevent="handleLogin" class="flex flex-col gap-4">
      <input v-model="username" placeholder="Username" class="border p-2 rounded" />
      <input v-model="password" type="password" placeholder="Password" class="border p-2 rounded" />
      <button type="submit" class="bg-blue-500 text-white p-2 rounded">Login</button>
    </form>
    <p v-if="error" class="text-red-500 mt-2">{{ error }}</p>
  </div>
</template>

<script>
import { loginUser } from '../router'
import { useRouter } from 'vue-router'
import { ref } from 'vue'
export default {
  setup() {
    const router = useRouter()
    
    const username = ref('')
    const password = ref('')
    const error = ref('')

    const handleLogin = () => {
      if (username.value === 'admin' && password.value === 'password') {
        loginUser()
        router.push('/home')
      } else {
        error.value = 'Invalid credentials'
      }
    }

    return { username, password, error, handleLogin }
  }
}
</script>
