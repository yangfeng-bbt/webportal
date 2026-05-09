<template>
  <nav class="fixed top-4 left-4 right-4 z-50 transition-all duration-300"
       :class="scrolled ? 'bg-white/90 backdrop-blur-md shadow-lg rounded-2xl' : 'bg-transparent'">
    <div class="max-w-7xl mx-auto px-4 lg:px-6 h-16 flex items-center justify-between">
      <!-- Logo -->
      <router-link to="/" class="flex items-center gap-2 cursor-pointer group">
        <div class="w-9 h-9 bg-yangmei rounded-full flex items-center justify-center
                    group-hover:scale-105 transition-transform duration-200">
          <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 2C8.5 2 6 5 6 8c0 2 1 3.5 2 4.5V20a2 2 0 002 2h4a2 2 0 002-2v-7.5c1-1 2-2.5 2-4.5 0-3-2.5-6-6-6z"/>
          </svg>
        </div>
        <span class="text-lg font-bold"
              :class="scrolled ? 'text-gray-900' : 'text-white'"
              style="font-family: var(--font-display)">
          鲜尝尝杨梅
        </span>
      </router-link>

      <!-- Desktop Nav -->
      <div class="hidden md:flex items-center gap-8">
        <router-link v-for="item in navItems" :key="item.path"
                     :to="item.path"
                     class="text-sm font-medium transition-colors duration-200 cursor-pointer"
                     :class="scrolled ? 'text-gray-700 hover:text-yangmei' : 'text-white/90 hover:text-white'">
          {{ item.label }}
        </router-link>
        <router-link to="/contact"
                     class="px-5 py-2 bg-yangmei text-white text-sm font-medium rounded-full
                            hover:bg-yangmei-dark transition-colors duration-200 cursor-pointer">
          立即咨询
        </router-link>
      </div>

      <!-- Mobile Menu Button -->
      <button @click="mobileOpen = !mobileOpen"
              class="md:hidden w-11 h-11 -mr-2 flex items-center justify-center rounded-xl cursor-pointer"
              :class="scrolled ? 'text-gray-700' : 'text-white'"
              aria-label="菜单">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path v-if="!mobileOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Mobile Menu -->
    <transition name="slide">
      <div v-if="mobileOpen"
           class="md:hidden bg-white rounded-b-2xl shadow-lg px-6 pb-6 pt-2 space-y-4">
        <router-link v-for="item in navItems" :key="item.path"
                     :to="item.path"
                     @click="mobileOpen = false"
                     class="block text-gray-700 hover:text-yangmei font-medium py-2 cursor-pointer">
          {{ item.label }}
        </router-link>
        <router-link to="/contact"
                     @click="mobileOpen = false"
                     class="block text-center px-5 py-2 bg-yangmei text-white font-medium rounded-full">
          立即咨询
        </router-link>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const scrolled = ref(false)
const mobileOpen = ref(false)

const navItems = [
  { label: '首页', path: '/' },
  { label: '关于我们', path: '/about' },
  { label: '产品中心', path: '/products' },
  { label: '联系我们', path: '/contact' },
]

function handleScroll() {
  scrolled.value = window.scrollY > 60
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.slide-enter-active,
.slide-leave-active {
  transition: all 0.25s ease;
}
.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
