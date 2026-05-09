<template>
  <section class="py-10 lg:py-16 bg-cream">
    <div class="max-w-7xl mx-auto px-4 lg:px-6">
      <div class="flex flex-col lg:flex-row gap-6 lg:gap-8">
        <!-- Main content area -->
        <div class="flex-1 grid grid-cols-1 md:grid-cols-2 gap-3 lg:gap-6">
          <div v-for="(item, index) in newsItems" :key="index"
               class="group flex gap-3 lg:gap-4 bg-white rounded-xl p-3 lg:p-4 shadow-sm
                      hover:shadow-md transition-shadow duration-200 cursor-pointer">
            <!-- Small thumbnail -->
            <div class="w-20 h-20 lg:w-24 lg:h-24 shrink-0 rounded-lg overflow-hidden bg-gray-100">
              <img :src="item.thumb"
                   :alt="item.title"
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
            </div>
            <div class="flex flex-col justify-center min-w-0">
              <span class="text-xs text-yangmei font-medium mb-1">{{ item.tag }}</span>
              <h4 class="text-sm font-semibold text-gray-900 line-clamp-2 group-hover:text-yangmei transition-colors">
                {{ item.title }}
              </h4>
              <span class="text-xs text-warm-gray mt-2">{{ item.date }}</span>
            </div>
          </div>
        </div>

        <!-- Sidebar: Quick Consultation -->
        <div class="lg:w-80 shrink-0">
          <div class="bg-white rounded-2xl p-6 shadow-sm sticky top-24">
            <h3 class="text-lg font-bold text-gray-900 mb-4" style="font-family: var(--font-display)">
              快速咨询
            </h3>
            <div class="space-y-4">
              <!-- Phone -->
              <a href="tel:40088888888"
                 class="flex items-center gap-3 p-3 rounded-xl bg-yangmei/5 hover:bg-yangmei/10
                        transition-colors cursor-pointer group">
                <div class="w-10 h-10 bg-yangmei rounded-full flex items-center justify-center shrink-0
                            group-hover:scale-105 transition-transform duration-200">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                          d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                  </svg>
                </div>
                <div>
                  <p class="text-sm font-medium text-gray-900">电话咨询</p>
                  <p class="text-xs text-warm-gray">400-888-8888</p>
                </div>
              </a>
              <!-- WeChat -->
              <div class="flex items-center gap-3 p-3 rounded-xl bg-leaf/5 hover:bg-leaf/10
                          transition-colors cursor-pointer group">
                <div class="w-10 h-10 bg-leaf rounded-full flex items-center justify-center shrink-0
                            group-hover:scale-105 transition-transform duration-200">
                  <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M8.691 2.188C3.891 2.188 0 5.476 0 9.53c0 2.212 1.17 4.203 3.002 5.55a.59.59 0 01.213.665l-.39 1.48c-.019.07-.048.141-.048.213 0 .163.13.295.29.295a.326.326 0 00.167-.054l1.903-1.114a.864.864 0 01.717-.098 10.16 10.16 0 002.837.403c.276 0 .543-.027.811-.05-.857-2.578.157-4.972 1.932-6.446 1.703-1.415 3.882-1.98 5.853-1.838-.576-3.583-4.196-6.348-8.596-6.348zM5.785 5.991c.642 0 1.162.529 1.162 1.18a1.17 1.17 0 01-1.162 1.178A1.17 1.17 0 014.623 7.17c0-.651.52-1.18 1.162-1.18zm5.813 0c.642 0 1.162.529 1.162 1.18a1.17 1.17 0 01-1.162 1.178 1.17 1.17 0 01-1.162-1.178c0-.651.52-1.18 1.162-1.18zm5.34 2.867c-1.797-.052-3.746.512-5.28 1.786-1.72 1.428-2.687 3.72-1.78 6.22.942 2.453 3.666 4.229 6.884 4.229.826 0 1.622-.12 2.361-.336a.722.722 0 01.598.082l1.584.926a.272.272 0 00.14.045c.134 0 .24-.111.24-.247 0-.06-.023-.12-.038-.177l-.327-1.233a.582.582 0 01-.023-.156.49.49 0 01.201-.398C23.024 18.48 24 16.82 24 14.98c0-3.21-2.931-5.837-7.062-6.122zM14.033 13.3c.535 0 .969.44.969.982a.976.976 0 01-.969.983.976.976 0 01-.969-.983c0-.542.434-.982.97-.982zm4.844 0c.535 0 .969.44.969.982a.976.976 0 01-.969.983.976.976 0 01-.969-.983c0-.542.434-.982.97-.982z"/>
                  </svg>
                </div>
                <div>
                  <p class="text-sm font-medium text-gray-900">微信咨询</p>
                  <p class="text-xs text-warm-gray">扫码添加客服</p>
                </div>
              </div>
              <!-- Mini QR Code placeholder -->
              <div class="flex justify-center pt-2">
                <div class="w-32 h-32 bg-gray-100 rounded-xl flex items-center justify-center">
                  <img src="https://cdn4.winhlb.com/2026/05/08/69fe03e6e8466.jpeg"
                       alt="微信客服二维码"
                       class="w-full h-full object-cover rounded-xl" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// 咨询栏小图 — 使用 placeholder 占位，部署时替换为真实图片 URL
const newsItems = [
  {
    thumb: 'https://cdn4.winhlb.com/2026/05/08/69fe03e6e8466.jpeg',
    title: '鲜尝尝杨梅基地迎来今年采摘季，产量预计增长20%',
    tag: '合作社动态',
    date: '2026-05-08',
  },
  {
    thumb: 'https://cdn4.winhlb.com/2026/05/08/69fe03e6e8466.jpeg',
    title: '全程冷链物流体系升级，保障杨梅新鲜直达',
    tag: '物流保障',
    date: '2026-05-06',
  },
  {
    thumb: 'https://cdn4.winhlb.com/2026/05/08/69fe03e6e8466.jpeg',
    title: '杨梅深加工产品线扩展：杨梅酒、杨梅汁即将上市',
    tag: '产品上新',
    date: '2026-05-03',
  },
  {
    thumb: 'https://cdn4.winhlb.com/2026/05/08/69fe03e6e8466.jpeg',
    title: '鲜尝尝杨梅荣获"省级示范合作社"称号',
    tag: '荣誉资质',
    date: '2026-04-28',
  },
]
</script>
