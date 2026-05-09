<template>
  <div class="pt-24 pb-12 lg:pb-20">
    <div class="max-w-7xl mx-auto px-4 lg:px-6">
      <h1 class="text-2xl lg:text-4xl font-bold text-gray-900 mb-6 lg:mb-8" style="font-family: var(--font-display)">
        产品中心
      </h1>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 lg:gap-6">
        <div v-for="(p, i) in products" :key="i"
             class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition-shadow">
          <img :src="p.image" :alt="p.name" class="w-full aspect-[4/3] object-cover" />
          <div class="p-6">
            <h3 class="text-lg font-bold text-gray-900 mb-2">{{ p.name }}</h3>
            <p class="text-sm text-warm-gray mb-3">{{ p.desc }}</p>
            <p class="text-yangmei font-bold">{{ p.price }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const products = [
  { name: '东魁杨梅', desc: '果大汁多，甜酸适口，单果重达25g以上', price: '¥88 / 斤', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
  { name: '荸荠杨梅', desc: '乌黑发亮，甜而不腻，经典品种', price: '¥68 / 斤', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
  { name: '晚稻杨梅', desc: '晚熟品种，口感细腻，延长品尝期', price: '¥78 / 斤', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
  { name: '杨梅礼盒', desc: '精装礼盒，精选大果，送礼佳选', price: '¥198 / 盒', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
  { name: '杨梅酒', desc: '传统工艺酿制，口感醇厚', price: '¥128 / 瓶', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
  { name: '杨梅汁', desc: '鲜榨工艺，无添加，锁住营养', price: '¥38 / 瓶', image: 'https://cdn4.winhlb.com/2026/05/08/69fe05e4738bd.jpg' },
]
</script>
