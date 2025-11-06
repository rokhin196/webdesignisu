<template>
  <div class="min-h-screen flex flex-col bg-black">
    <!-- Header -->
    <header class="bg-black border-b-2 border-gray-600 w-full relative z-50">
      <div class="flex flex-row w-full max-w-7xl mx-auto">
        <!-- Left spacer -->
        <div class="basis-1/4 max-sm:basis-auto flex"></div>

        <!-- Navigation -->
        <nav 
          class="basis-1/2 flex flex-row items-center justify-center px-8 gap-4 max-sm:fixed max-sm:inset-x-0 max-sm:top-16 max-sm:bg-black max-sm:border-b-2 max-sm:border-gray-600 max-sm:shadow-2xl max-sm:z-40 transition-all duration-500 ease-out"
          :class="{
            'max-sm:translate-y-0 max-sm:opacity-100 max-sm:visible max-sm:backdrop-blur-sm': burger,
            'max-sm:-translate-y-6 max-sm:opacity-0 max-sm:invisible': !burger
          }"
        >
          <NuxtLink 
            to="/" 
            @click="closeMenu" 
            class="nav-button text-white p-3 hover:bg-white hover:text-black rounded-lg border border-transparent hover:border-gray-600 cursor-pointer select-none transition-all duration-300 ease-out transform hover:scale-105 hover:shadow-glow"
          >
            Home
          </NuxtLink>

          <div class="relative">
            <div 
              class="nav-button text-white p-3 hover:bg-white hover:text-black rounded-lg border border-transparent hover:border-gray-600 cursor-pointer select-none transition-all duration-300 ease-out transform hover:scale-105 flex items-center gap-2 hover:shadow-glow"
              @click.stop="toggleSubmenu"
            >
              Labs
              <svg 
                class="w-4 h-4 transition-transform duration-300" 
                :class="{ 'rotate-180': submenu }" 
                fill="none" 
                stroke="currentColor" 
                viewBox="0 0 24 24"
              >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
              </svg>
            </div>

            <div 
              class="absolute top-full left-0 bg-black border-2 border-gray-600 rounded-lg mt-2 shadow-2xl z-50 transition-all duration-300 ease-out origin-top min-w-[200px] backdrop-blur-sm bg-black/95"
              :class="{
                'scale-y-100 opacity-100': submenu,
                'scale-y-0 opacity-0': !submenu
              }"
            >
              <NuxtLink 
                to="/page1" 
                @click="closeMenu" 
                class="block px-6 py-3 text-white hover:bg-white hover:text-black border-b border-gray-600 transition-all duration-200 hover:translate-x-2 hover:font-medium hover:shadow-glow"
              >
                GOAT highlights
              </NuxtLink>
              <NuxtLink 
                to="/page2" 
                @click="closeMenu" 
                class="block px-6 py-3 text-white hover:bg-white hover:text-black border-b border-gray-600 transition-all duration-200 hover:translate-x-2 hover:font-medium hover:shadow-glow"
              >
                Statistic of best players
              </NuxtLink>
              <NuxtLink 
                to="/page3" 
                @click="closeMenu" 
                class="block px-6 py-3 text-white hover:bg-white hover:text-black border-b border-gray-600 transition-all duration-200 hover:translate-x-2 hover:font-medium hover:shadow-glow"
              >
                Champions league
              </NuxtLink>
            </div>
          </div>

          <NuxtLink 
            to="/login" 
            @click="closeMenu" 
            class="nav-button text-white p-3 hover:bg-white hover:text-black rounded-lg border border-transparent hover:border-gray-600 cursor-pointer select-none transition-all duration-300 ease-out transform hover:scale-105 hover:shadow-glow"
          >
            Log in
          </NuxtLink>
          <NuxtLink 
            to="/logout" 
            @click="closeMenu" 
            class="nav-button text-white p-3 hover:bg-white hover:text-black rounded-lg border border-transparent hover:border-gray-600 cursor-pointer select-none transition-all duration-300 ease-out transform hover:scale-105 hover:shadow-glow"
          >
            Log out
          </NuxtLink>
        </nav>

        <!-- Right spacer -->
        <div class="basis-1/4 max-sm:basis-auto flex justify-end">
          <!-- Burger Menu Button -->
          <button
            @click.stop="toggleBurger"
            class="hidden max-sm:flex flex-col justify-center items-center w-12 h-12 p-2 mr-4 my-auto transition-all duration-500 hover:scale-110 focus:outline-none group"
            aria-label="Toggle menu"
            :aria-expanded="burger"
          >
            <span 
              class="w-6 h-0.5 bg-white mb-1.5 transition-all duration-500 transform group-hover:bg-blue-400 group-hover:shadow-glow"
              :class="{ 'rotate-45 translate-y-2 bg-blue-400 shadow-glow': burger }"
            ></span>
            <span 
              class="w-6 h-0.5 bg-white mb-1.5 transition-all duration-300 group-hover:bg-blue-400 group-hover:shadow-glow"
              :class="{ 'opacity-0 scale-0': burger }"
            ></span>
            <span 
              class="w-6 h-0.5 bg-white transition-all duration-500 transform group-hover:bg-blue-400 group-hover:shadow-glow"
              :class="{ '-rotate-45 -translate-y-2 bg-blue-400 shadow-glow': burger }"
            ></span>
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 bg-black">
      <slot/>
    </main>

    <!-- Footer -->
    <footer class="bg-black border-t-2 border-gray-600 w-full py-4">
      <div class="max-w-7xl mx-auto px-4 text-center text-white">
        <!-- Footer content can be added here -->
      </div>
    </footer>

    <!-- Overlay for mobile menu -->
    <div 
      v-if="burger"
      @click="closeMenu"
      class="fixed inset-0 bg-black/70 backdrop-blur-sm z-30 max-sm:block hidden transition-all duration-500 ease-out"
      :class="{
        'opacity-100': burger,
        'opacity-0': !burger
      }"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

const burger = ref(false);
const submenu = ref(false);

const toggleBurger = () => {
  burger.value = !burger.value;
  // Close submenu when closing burger menu
  if (!burger.value) {
    submenu.value = false;
  }
  // Prevent body scroll when menu is open
  if (process.client) {
    document.body.style.overflow = burger.value ? 'hidden' : '';
  }
};

const toggleSubmenu = () => {
  submenu.value = !submenu.value;
};

const closeMenu = () => {
  burger.value = false;
  submenu.value = false;
  if (process.client) {
    document.body.style.overflow = '';
  }
};

// Close menu when clicking outside on mobile
const handleClickOutside = (event: MouseEvent) => {
  if (burger.value) {
    const target = event.target as HTMLElement;
    if (!target.closest('nav') && !target.closest('button[aria-label="Toggle menu"]')) {
      closeMenu();
    }
  }
};

// Close menu on route change
const handleRouteChange = () => {
  closeMenu();
};

// Handle escape key
const handleEscapeKey = (event: KeyboardEvent) => {
  if (event.key === 'Escape') {
    closeMenu();
  }
};

// Handle resize - close menu on large screens
const handleResize = () => {
  if (window.innerWidth > 640) {
    closeMenu();
  }
};

onMounted(() => {
  if (process.client) {
    document.addEventListener('click', handleClickOutside);
    document.addEventListener('keydown', handleEscapeKey);
    window.addEventListener('resize', handleResize);
    
    // Listen for route changes
    const nuxtApp = useNuxtApp();
    nuxtApp.hook('page:finish', handleRouteChange);
  }
});

onUnmounted(() => {
  if (process.client) {
    document.removeEventListener('click', handleClickOutside);
    document.removeEventListener('keydown', handleEscapeKey);
    window.removeEventListener('resize', handleResize);
    document.body.style.overflow = '';
  }
});
</script>

<style scoped>
.nav-button {
  @apply max-sm:w-full max-sm:text-center max-sm:rounded-none max-sm:border-x-0 max-sm:border-t-0 max-sm:border-b-2 max-sm:border-gray-600 max-sm:rounded-none;
}

/* Custom glow effect */
.hover\:shadow-glow:hover {
  box-shadow: 0 0 15px rgba(59, 130, 246, 0.5), 0 0 30px rgba(59, 130, 246, 0.3);
}

.shadow-glow {
  box-shadow: 0 0 10px rgba(59, 130, 246, 0.6), 0 0 20px rgba(59, 130, 246, 0.4);
}

/* Smooth transitions for all interactive elements */
* {
  transition-property: color, background-color, border-color, transform, opacity, visibility, box-shadow;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

/* Improve button focus states */
button:focus {
  outline: 2px solid rgba(59, 130, 246, 0.5);
  outline-offset: 2px;
}

/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}

/* Prevent layout shifts */
nav {
  will-change: transform, opacity;
}

/* Optimize animations */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Ensure mobile menu is properly positioned */
@media (max-width: 640px) {
  nav {
    max-height: calc(100vh - 4rem);
    overflow-y: auto;
    scrollbar-width: thin;
    scrollbar-color: rgba(59, 130, 246, 0.5) transparent;
  }

  nav::-webkit-scrollbar {
    width: 4px;
  }

  nav::-webkit-scrollbar-track {
    background: transparent;
  }

  nav::-webkit-scrollbar-thumb {
    background-color: rgba(59, 130, 246, 0.5);
    border-radius: 2px;
  }

  /* Staggered animation for menu items */
  .nav-button {
    transition: all 0.4s ease-out;
    transition-delay: calc(var(--index, 0) * 0.1s);
  }
}

/* Backdrop blur support */
@supports (backdrop-filter: blur(10px)) {
  .backdrop-blur-sm {
    backdrop-filter: blur(8px);
  }
}

/* Enhanced focus styles for accessibility */
.nav-button:focus-visible {
  outline: 2px solid rgba(59, 130, 246, 0.8);
  outline-offset: 2px;
  box-shadow: 0 0 10px rgba(59, 130, 246, 0.5);
}
</style>