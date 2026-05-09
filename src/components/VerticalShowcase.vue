<template>
  <section class="py-12 lg:py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 lg:px-6">
      <!-- Section Header -->
      <div class="text-center mb-8 lg:mb-14">
        <span class="inline-block px-4 py-1.5 bg-yangmei/10 text-yangmei text-sm font-medium rounded-full mb-4">
          精选产品
        </span>
        <h2 class="text-2xl lg:text-4xl font-bold text-gray-900 mb-4" style="font-family: var(--font-display)">
          品质杨梅 臻选系列
        </h2>
        <p class="text-warm-gray max-w-2xl mx-auto leading-relaxed text-sm lg:text-base">
          每一款产品都来自精心培育的杨梅果园，确保从采摘到送达的新鲜品质
        </p>
      </div>

      <!-- Vertical Cards Grid -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 lg:gap-6">
        <div v-for="(product, index) in products" :key="index"
             class="group cursor-pointer">
          <div class="relative overflow-hidden rounded-xl lg:rounded-2xl aspect-[4/5] lg:aspect-[9/16] bg-gray-100 mb-2 lg:mb-4">
            <img :src="product.image"
                 :alt="product.name"
                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            <!-- Badge -->
            <div v-if="product.badge"
                 class="absolute top-2 left-2 lg:top-3 lg:left-3 px-2 py-0.5 lg:px-3 lg:py-1 bg-yangmei text-white text-xs font-medium rounded-full">
              {{ product.badge }}
            </div>
            <!-- Overlay on hover (desktop only) -->
            <div class="hidden lg:block absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent
                        opacity-0 group-hover:opacity-100 transition-opacity duration-300
                        flex items-end p-5">
              <router-link to="/products"
                           class="w-full text-center py-2.5 bg-white/90 text-gray-900 font-medium rounded-xl
                                  hover:bg-white transition-colors cursor-pointer text-sm">
                查看详情
              </router-link>
            </div>
          </div>
          <h3 class="text-sm lg:text-lg font-semibold text-gray-900 group-hover:text-yangmei transition-colors duration-200">
            {{ product.name }}
          </h3>
          <p class="text-warm-gray text-xs lg:text-sm mt-0.5 lg:mt-1">{{ product.desc }}</p>
          <p class="text-yangmei font-bold text-sm lg:text-base mt-1 lg:mt-2">{{ product.price }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// 9:16 竖版图 — 使用 placeholder 占位，部署时替换为真实图片 URL
const products = [
  {
    //image: 'https://placehold.co/450x800/C7254E/FFFFFF?text=东魁杨梅',
    image: 'https://cdn4.winhlb.com/2026/05/08/69fdfeeccfbfa.png',
    name: '东魁杨梅',
    desc: '果大汁多，甜酸适口',
    price: '¥88 / 斤',
    badge: '热销',
  },
  {
    //image: 'https://placehold.co/450x800/9E1E3E/FFFFFF?text=荸荠杨梅',
    image: 'https://cdn4.winhlb.com/2026/05/08/69fdfeeccfbfa.png',
    name: '荸荠杨梅',
    desc: '乌黑发亮，甜而不腻',
    price: '¥68 / 斤',
    badge: '推荐',
  },
  {
    //image: 'https://placehold.co/450x800/E8436A/FFFFFF?text=晚稻杨梅',
    image: 'https://cdn4.winhlb.com/2026/05/08/69fdfeeccfbfa.png',
    name: '高山杨梅',
    desc: '晚熟品种，口感细腻',
    price: '¥78 / 斤',
    badge: '',
  },
  {
    //image: 'https://placehold.co/450x800/2D6A4F/FFFFFF?text=杨梅礼盒',
    image: 'https://cdn4.winhlb.com/2026/05/08/69fdfeeccfbfa.png',
    name: '杨梅颗粒装',
    desc: '精装礼盒，送礼佳选',
    price: '¥198 / 盒',
    badge: '新品',
  },
]
</script>
