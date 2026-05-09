<template>
  <div class="pt-24 pb-12 lg:pb-20">
    <div class="max-w-7xl mx-auto px-4 lg:px-6">
      <h1 class="text-2xl lg:text-4xl font-bold text-gray-900 mb-6 lg:mb-8" style="font-family: var(--font-display)">
        联系我们
      </h1>
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 lg:gap-10">
        <!-- Contact Form -->
        <div class="bg-white rounded-2xl p-5 lg:p-8 shadow-sm">
          <h2 class="text-lg lg:text-xl font-bold text-gray-900 mb-4 lg:mb-6">在线留言</h2>
          <form class="space-y-5" @submit.prevent="handleSubmit">
            <div>
              <label for="name" class="block text-sm font-medium text-gray-700 mb-1.5">姓名</label>
              <input id="name" v-model="form.name" type="text" placeholder="请输入您的姓名"
                     class="w-full px-4 py-3 border rounded-xl focus:outline-none focus:ring-2 focus:ring-yangmei/30 focus:border-yangmei transition-colors"
                     :class="errors.name ? 'border-red-400' : 'border-warm-border'" />
              <p v-if="errors.name" class="text-red-500 text-xs mt-1">{{ errors.name }}</p>
            </div>
            <div>
              <label for="phone" class="block text-sm font-medium text-gray-700 mb-1.5">电话</label>
              <input id="phone" v-model="form.phone" type="tel" placeholder="请输入联系电话"
                     class="w-full px-4 py-3 border rounded-xl focus:outline-none focus:ring-2 focus:ring-yangmei/30 focus:border-yangmei transition-colors"
                     :class="errors.phone ? 'border-red-400' : 'border-warm-border'" />
              <p v-if="errors.phone" class="text-red-500 text-xs mt-1">{{ errors.phone }}</p>
            </div>
            <div>
              <label for="msg" class="block text-sm font-medium text-gray-700 mb-1.5">留言内容</label>
              <textarea id="msg" v-model="form.message" rows="4" placeholder="请输入您的需求或问题"
                        class="w-full px-4 py-3 border rounded-xl focus:outline-none focus:ring-2 focus:ring-yangmei/30 focus:border-yangmei transition-colors resize-none"
                        :class="errors.message ? 'border-red-400' : 'border-warm-border'"></textarea>
              <p v-if="errors.message" class="text-red-500 text-xs mt-1">{{ errors.message }}</p>
            </div>

            <!-- Success message -->
            <div v-if="submitted"
                 class="p-4 bg-leaf/10 text-leaf rounded-xl text-sm font-medium flex items-center gap-2">
              <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
              </svg>
              留言提交成功！我们会尽快与您联系。
            </div>

            <button type="submit"
                    class="w-full py-3 bg-yangmei text-white font-medium rounded-xl
                           hover:bg-yangmei-dark transition-colors cursor-pointer">
              提交留言
            </button>
          </form>
        </div>

        <!-- Contact Info -->
        <div class="space-y-6">
          <div class="bg-white rounded-2xl p-5 lg:p-8 shadow-sm">
            <h2 class="text-lg lg:text-xl font-bold text-gray-900 mb-4 lg:mb-6">联系方式</h2>
            <div class="space-y-5">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 bg-yangmei/10 rounded-xl flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5 text-yangmei" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                  </svg>
                </div>
                <div>
                  <p class="text-sm font-medium text-gray-900">电话咨询</p>
                  <p class="text-sm text-warm-gray">400-888-8888</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 bg-leaf/10 rounded-xl flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5 text-leaf" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                  </svg>
                </div>
                <div>
                  <p class="text-sm font-medium text-gray-900">电子邮箱</p>
                  <p class="text-sm text-warm-gray">info@xianchangchang.com</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 bg-yangmei/10 rounded-xl flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5 text-yangmei" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                  </svg>
                </div>
                <div>
                  <p class="text-sm font-medium text-gray-900">合作社地址</p>
                  <p class="text-sm text-warm-gray">浙江省台州市仙居县西岙杨梅果园</p>
                </div>
              </div>
            </div>
          </div>
          <!-- Map Placeholder -->
          <div class="bg-white rounded-2xl overflow-hidden shadow-sm">
            <img src="https://cdn4.winhlb.com/2026/05/08/69fe079a696fb.png"
                 alt="合作社位置地图"
                 class="w-full object-cover" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const form = reactive({ name: '', phone: '', message: '' })
const errors = reactive({ name: '', phone: '', message: '' })
const submitted = ref(false)

function validate() {
  errors.name = form.name.trim() ? '' : '请输入姓名'
  errors.phone = /^1[3-9]\d{9}$/.test(form.phone.trim()) ? '' : '请输入正确的手机号码'
  errors.message = form.message.trim() ? '' : '请输入留言内容'
  return !errors.name && !errors.phone && !errors.message
}

function handleSubmit() {
  if (!validate()) return
  submitted.value = true
  form.name = ''
  form.phone = ''
  form.message = ''
  setTimeout(() => { submitted.value = false }, 4000)
}
</script>
