<template>
  <div class="min-h-screen bg-black text-white flex items-center justify-center p-4">
    <div class="max-w-sm w-full">
      <!-- Login Box -->
      <div class="bg-gray-900 rounded-2xl p-8 border-2 border-gray-700">
        <!-- Header -->
        <div class="text-center mb-8">
          <h1 class="text-3xl font-bold text-white mb-2">
            Welcome
          </h1>
          <p class="text-gray-400">Enter your credentials</p>
        </div>

        <!-- Login Form -->
        <form @submit.prevent="handleAuth" class="space-y-6">
          <!-- Email Input -->
          <div>
            <input
              v-model="email"
              type="email"
              placeholder="Email"
              class="w-full px-4 py-3 bg-gray-800 border border-gray-600 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:border-blue-500 transition-colors"
            >
          </div>

          <!-- Password Input -->
          <div>
            <input
              v-model="password"
              type="password"
              placeholder="Password"
              class="w-full px-4 py-3 bg-gray-800 border border-gray-600 rounded-lg text-white placeholder-gray-400 focus:outline-none focus:border-blue-500 transition-colors"
            >
          </div>

          <!-- Success Message -->
          <div v-if="showSuccess" class="p-3 bg-green-500/20 border border-green-500 rounded-lg">
            <p class="text-green-400 text-center text-sm">✓ Success! You are logged in.</p>
          </div>

          <!-- Buttons -->
          <div class="flex gap-4">
            <!-- Sign In Button -->
            <button
              type="submit"
              class="flex-1 py-3 bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg transition-colors duration-200"
            >
              Sign In
            </button>

            <!-- Login Button -->
            <button
              type="button"
              @click="handleAuth"
              class="flex-1 py-3 bg-green-500 hover:bg-green-600 text-white font-semibold rounded-lg transition-colors duration-200"
            >
              Login
            </button>
          </div>
        </form>

        <!-- Demo Hint -->
        <p class="text-gray-500 text-center mt-6 text-sm">
          Enter any email and password to test
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const email = ref('')
const password = ref('')
const showSuccess = ref(false)

const handleAuth = () => {
  // Show success message if any data is entered
  if (email.value || password.value) {
    showSuccess.value = true
    
    // Hide success message after 3 seconds
    setTimeout(() => {
      showSuccess.value = false
    }, 3000)
  }
}
</script>

<style scoped>
/* Simple styles for better appearance */
input:focus {
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
}
</style>