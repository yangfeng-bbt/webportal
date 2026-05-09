<template>
  <footer class="bg-gray-900 text-white/80 mt-auto">
    <div class="max-w-7xl mx-auto px-4 lg:px-6 py-10 lg:py-16">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8 lg:gap-10">
        <!-- Brand -->
        <div class="md:col-span-1">
          <div class="flex items-center gap-2 mb-4">
            <div class="w-9 h-9 bg-yangmei rounded-full flex items-center justify-center">
              <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2C8.5 2 6 5 6 8c0 2 1 3.5 2 4.5V20a2 2 0 002 2h4a2 2 0 002-2v-7.5c1-1 2-2.5 2-4.5 0-3-2.5-6-6-6z"/>
              </svg>
            </div>
            <span class="text-lg font-bold text-white" style="font-family: var(--font-display)">
              鲜尝尝杨梅
            </span>
          </div>
          <p class="text-sm leading-relaxed text-white/60">
            专注于杨梅种植与销售，产地直供，保障新鲜品质。
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="text-white font-semibold mb-4">快速导航</h4>
          <ul class="space-y-2 text-sm">
            <li><router-link to="/" class="hover:text-yangmei-light transition-colors cursor-pointer">首页</router-link></li>
            <li><router-link to="/about" class="hover:text-yangmei-light transition-colors cursor-pointer">关于我们</router-link></li>
            <li><router-link to="/products" class="hover:text-yangmei-light transition-colors cursor-pointer">产品中心</router-link></li>
            <li><router-link to="/contact" class="hover:text-yangmei-light transition-colors cursor-pointer">联系我们</router-link></li>
          </ul>
        </div>

        <!-- Contact -->
        <div>
          <h4 class="text-white font-semibold mb-4">联系方式</h4>
          <ul class="space-y-2 text-sm text-white/60">
            <li class="flex items-center gap-2">
              <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
              <span>400-888-8888</span>
            </li>
            <li class="flex items-center gap-2">
              <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
              <span>info@xianchangchang.com</span>
            </li>
            <li class="flex items-start gap-2">
              <svg class="w-4 h-4 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
              <span>浙江省台州市仙居县西岙杨梅果园</span>
            </li>
          </ul>
        </div>

        <!-- Hours -->
        <div>
          <h4 class="text-white font-semibold mb-4">营业时间</h4>
          <ul class="space-y-2 text-sm text-white/60">
            <li>周一至周五：8:00 - 18:00</li>
            <li>周六至周日：9:00 - 17:00</li>
            <li class="pt-2">
              <span class="inline-flex items-center gap-1.5 text-leaf-light text-xs font-medium">
                <span class="w-1.5 h-1.5 bg-leaf-light rounded-full animate-pulse"></span>
                杨梅季火热销售中
              </span>
            </li>
          </ul>
        </div>
      </div>

      <div class="border-t border-white/10 mt-8 lg:mt-12 pt-6 lg:pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-white/40">
        <p>&copy; 2026 鲜尝尝杨梅合作社 版权所有</p>
        <p>浙ICP备XXXXXXXX号</p>
      </div>
    </div>
  </footer>
</template>
