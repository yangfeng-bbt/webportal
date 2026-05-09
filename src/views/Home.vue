<template>
  <div>
    <HeroCarousel />

    <!-- Feature Highlights -->
    <section class="py-10 lg:py-16 bg-white">
      <div class="max-w-7xl mx-auto px-4 lg:px-6">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 lg:gap-8">
          <div v-for="(feat, i) in features" :key="i"
               class="text-center p-6 lg:p-8 rounded-2xl bg-cream/50 hover:bg-cream transition-colors duration-200">
            <div class="w-12 h-12 lg:w-14 lg:h-14 mx-auto mb-4 lg:mb-5 rounded-xl flex items-center justify-center"
                 :class="feat.bg">
              <svg class="w-6 h-6 lg:w-7 lg:h-7" :class="feat.iconColor" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" :d="feat.icon"/>
              </svg>
            </div>
            <h3 class="text-base lg:text-lg font-bold text-gray-900 mb-2">{{ feat.title }}</h3>
            <p class="text-xs lg:text-sm text-warm-gray leading-relaxed">{{ feat.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <VerticalShowcase />

    <!-- Stats Section -->
    <section class="py-10 lg:py-16 bg-leaf text-white">
      <div class="max-w-7xl mx-auto px-4 lg:px-6">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 lg:gap-8 text-center">
          <div v-for="(stat, i) in stats" :key="i">
            <p class="text-2xl lg:text-4xl font-bold mb-1 lg:mb-2" style="font-family: var(--font-display)">
              {{ stat.value }}
            </p>
            <p class="text-white/70 text-xs lg:text-sm">{{ stat.label }}</p>
          </div>
        </div>
      </div>
    </section>

    <ConsultBar />

    <!-- CTA Section -->
    <section class="py-12 lg:py-20 bg-gradient-to-br from-yangmei to-yangmei-dark text-white text-center">
      <div class="max-w-3xl mx-auto px-4 lg:px-6">
        <h2 class="text-2xl lg:text-4xl font-bold mb-4 lg:mb-6" style="font-family: var(--font-display)">
          品尝来自大自然的甜蜜馈赠
        </h2>
        <p class="text-white/80 leading-relaxed mb-6 lg:mb-8 text-sm lg:text-base">
          无论是鲜果直购、批量采购还是采摘体验，鲜尝尝杨梅合作社都能满足您的需求
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <router-link to="/products"
                       class="inline-flex items-center justify-center gap-2 px-8 py-3.5 bg-white text-yangmei
                              font-semibold rounded-full hover:bg-cream transition-colors cursor-pointer">
            浏览产品
          </router-link>
          <router-link to="/contact"
                       class="inline-flex items-center justify-center gap-2 px-8 py-3.5
                              border-2 border-white/40 text-white font-semibold rounded-full
                              hover:bg-white/10 transition-colors cursor-pointer">
            预约采摘
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import HeroCarousel from '../components/HeroCarousel.vue'
import VerticalShowcase from '../components/VerticalShowcase.vue'
import ConsultBar from '../components/ConsultBar.vue'

const features = [
  {
    icon: 'M5 13l4 4L19 7',
    title: '产地直供',
    desc: '从杨梅果园直接采摘发货，省去中间环节，确保新鲜品质',
    bg: 'bg-yangmei/10',
    iconColor: 'text-yangmei',
  },
  {
    icon: 'M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4',
    title: '冷链配送',
    desc: '全程冷链物流，锁住杨梅的新鲜口感和丰富营养',
    bg: 'bg-leaf/10',
    iconColor: 'text-leaf',
  },
  {
    icon: 'M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z',
    title: '品质保障',
    desc: '绿色种植，无农药残留，通过国家有机产品认证',
    bg: 'bg-yangmei/10',
    iconColor: 'text-yangmei',
  },
]

const stats = [
  { value: '500+', label: '种植亩数' },
  { value: '20+', label: '合作农户' },
  { value: '10万+', label: '年产量（斤）' },
  { value: '98%', label: '客户好评率' },
]
</script>
