<script setup lang="ts">
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import AppNavbar from './components/common/AppNavbar.vue'
import AppFooter from './components/common/AppFooter.vue'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  // 页面加载完成后的初始化动画
  gsap.from('body', {
    opacity: 0,
    duration: 1,
    ease: 'power2.inOut'
  })
})
</script>

<template>
  <div id="app">
    <AppNavbar />
    <main class="main-content">
      <router-view />
    </main>
    <AppFooter />
  </div>
</template>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding-bottom: map-get($spacing, 4xl);
}

.main-content {
  flex: 1;
}
</style>
