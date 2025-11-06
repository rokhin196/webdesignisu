<template>
  <div class="min-h-screen bg-black text-white flex items-center justify-center p-4">
    <div class="max-w-sm w-full">
      <!-- Logout Box -->
      <div class="bg-gray-900 rounded-2xl p-8 border-2 border-gray-700 text-center">
        <!-- Icon -->
        <div class="w-16 h-16 mx-auto mb-4 bg-red-500 rounded-full flex items-center justify-center">
          <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
          </svg>
        </div>

        <!-- Message -->
        <h2 class="text-2xl font-bold text-white mb-2">
          Signed Out
        </h2>
        <p class="text-gray-400 mb-6">
          You have been successfully logged out
        </p>

        <!-- Success Message -->
        <div v-if="showSuccess" class="p-3 bg-green-500/20 border border-green-500 rounded-lg mb-6">
          <p class="text-green-400 text-sm">✓ Logout successful!</p>
        </div>

        <!-- Back to Login Button -->
        <button
          @click="goToLogin"
          class="w-full py-3 bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg transition-colors duration-200"
        >
          Back to Sign In
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const showSuccess = ref(true)

const goToLogin = () => {
  navigateTo('/login')
}

// Hide success message after 3 seconds
setTimeout(() => {
  showSuccess.value = false
}, 3000)
</script>