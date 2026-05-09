<template>
  <section class="relative w-full h-screen overflow-hidden">
    <!-- Slides -->
    <div v-for="(slide, index) in slides" :key="index"
         class="absolute inset-0 transition-opacity duration-1000 ease-in-out"
         :class="currentIndex === index ? 'opacity-100 z-10' : 'opacity-0 z-0'">
      <img :src="slide.image"
           :alt="slide.alt"
           class="w-full h-full object-cover" />
      <!-- Overlay -->
      <div class="absolute inset-0 bg-gradient-to-b from-black/40 via-black/20 to-black/60"></div>
      <!-- Content -->
      <div class="absolute inset-0 flex items-center justify-center text-center px-5 lg:px-6">
        <div class="max-w-3xl">
          <h1 class="text-2xl sm:text-4xl md:text-5xl lg:text-6xl font-bold text-white mb-4 lg:mb-6 leading-tight"
              style="font-family: var(--font-display)"
              :class="currentIndex === index ? 'animate-fade-up' : ''">
            {{ slide.title }}
          </h1>
          <p class="text-sm sm:text-lg md:text-xl text-white/85 mb-6 lg:mb-8 leading-relaxed">
            {{ slide.subtitle }}
          </p>
          <div class="flex flex-col sm:flex-row gap-3 lg:gap-4 justify-center">
            <router-link to="/products"
                         class="inline-flex items-center justify-center gap-2 px-6 py-3 lg:px-8 lg:py-3.5 bg-yangmei text-white
                                text-sm lg:text-base font-medium rounded-full hover:bg-yangmei-dark transition-colors duration-200 cursor-pointer">
              了解产品
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
              </svg>
            </router-link>
            <router-link to="/contact"
                         class="inline-flex items-center justify-center gap-2 px-6 py-3 lg:px-8 lg:py-3.5
                                bg-white/15 backdrop-blur text-white border border-white/30
                                text-sm lg:text-base font-medium rounded-full hover:bg-white/25 transition-colors duration-200 cursor-pointer">
              联系我们
            </router-link>
          </div>
        </div>
      </div>
    </div>

    <!-- Navigation Dots -->
    <div class="absolute bottom-6 lg:bottom-8 left-1/2 -translate-x-1/2 z-20 flex gap-2 lg:gap-2.5">
      <button v-for="(_, index) in slides" :key="index"
              @click="goTo(index)"
              class="w-4 h-4 lg:w-3 lg:h-3 rounded-full transition-all duration-300 cursor-pointer flex items-center justify-center"
              :class="currentIndex === index
                ? 'bg-white w-8 lg:w-8 lg:h-3'
                : 'bg-white/50 hover:bg-white/70'"
              :aria-label="`跳转到第${index + 1}张`">
      </button>
    </div>

    <!-- Arrow Navigation -->
    <button @click="prev"
            class="absolute left-2 md:left-8 top-1/2 -translate-y-1/2 z-20
                   w-9 h-9 md:w-11 md:h-11 rounded-full bg-white/15 backdrop-blur text-white
                   flex items-center justify-center hover:bg-white/25 transition-colors duration-200 cursor-pointer"
            aria-label="上一张">
      <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
      </svg>
    </button>
    <button @click="next"
            class="absolute right-2 md:right-8 top-1/2 -translate-y-1/2 z-20
                   w-9 h-9 md:w-11 md:h-11 rounded-full bg-white/15 backdrop-blur text-white
                   flex items-center justify-center hover:bg-white/25 transition-colors duration-200 cursor-pointer"
            aria-label="下一张">
      <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
      </svg>
    </button>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const currentIndex = ref(0)
let timer = null

// 全屏轮播图 — 使用 placeholder 占位，部署时替换为真实图片 URL
const slides = [
  {
    image: 'https://cdn4.winhlb.com/2026/05/09/69ff2a9461800.png',
    alt: '鲜尝尝杨梅合作社 — 果园全景',
    title: '源自深山的鲜甜',
    subtitle: '精选优质杨梅，从枝头到舌尖，只为那一口极致的新鲜',
  },
  {
    image: 'https://cdn4.winhlb.com/2026/05/09/69ff29df92016.png',
    alt: '新鲜杨梅特写',
    title: '当季鲜果 产地直供',
    subtitle: '每一颗杨梅都经过精心挑选，冷链配送锁住新鲜',
  },
  {
    image: 'https://cdn4.winhlb.com/2026/05/09/69ff29e146b96.png',
    alt: '杨梅采摘体验',
    title: '共享丰收喜悦',
    subtitle: '体验田园采摘乐趣，感受大自然的馈赠',
  },
]

function next() {
  currentIndex.value = (currentIndex.value + 1) % slides.length
  resetTimer()
}

function prev() {
  currentIndex.value = (currentIndex.value - 1 + slides.length) % slides.length
  resetTimer()
}

function goTo(index) {
  currentIndex.value = index
  resetTimer()
}

function resetTimer() {
  clearInterval(timer)
  timer = setInterval(next, 5000)
}

onMounted(() => {
  timer = setInterval(next, 5000)
})

onUnmounted(() => {
  clearInterval(timer)
})
</script>

<style scoped>
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-up {
  animation: fade-up 0.8s ease-out forwards;
}
</style>
