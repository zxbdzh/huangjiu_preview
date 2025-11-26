<template>
  <div class="home-view">
    <!-- 导航栏 -->
    <AppNavbar />
    
    <!-- 主要内容区域 -->
    <main class="main-content">
      <!-- Hero 区域 -->
      <HeroSection />
      
      <!-- 背景介绍 -->
      <BackgroundSection />
      
      <!-- Unity 作品展示 -->
      <UnitySection />
      
      <!-- 产品展示 -->
      <ProductsSection />
      
      <!-- 购买区域 -->
      <PurchaseSection />
    </main>
    
    <!-- 页脚 -->
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import AppNavbar from '@/components/common/AppNavbar.vue'
import HeroSection from '@/components/sections/HeroSection.vue'
import BackgroundSection from '@/components/sections/BackgroundSection.vue'
import UnitySection from '@/components/sections/UnitySection.vue'
import ProductsSection from '@/components/sections/ProductsSection.vue'
import PurchaseSection from '@/components/sections/PurchaseSection.vue'
import AppFooter from '@/components/common/AppFooter.vue'

// 注册GSAP插件
gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  // 初始化滚动动画
  initScrollAnimations()
  
  // 初始化视差效果
  initParallaxEffects()
})

const initScrollAnimations = () => {
  // 标题渐入动画
  gsap.from('.section-title', {
    y: 50,
    opacity: 0,
    duration: 1,
    stagger: 0.2,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: '.section-title',
      start: 'top 80%',
      toggleActions: 'play none none reverse'
    }
  })

  // 卡片渐入动画
  gsap.from('.ancient-card', {
    y: 80,
    opacity: 0,
    duration: 1.2,
    stagger: 0.15,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: '.ancient-card',
      start: 'top 85%',
      toggleActions: 'play none none reverse'
    }
  })

  // 内容区域渐入动画
  gsap.from('.fade-in-up', {
    y: 60,
    opacity: 0,
    duration: 1,
    stagger: 0.1,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: '.fade-in-up',
      start: 'top 80%',
      toggleActions: 'play none none reverse'
    }
  })
}

const initParallaxEffects = () => {
  // 背景图案视差效果
  gsap.to('.background-pattern', {
    yPercent: -50,
    ease: 'none',
    scrollTrigger: {
      trigger: '.home-view',
      start: 'top top',
      end: 'bottom top',
      scrub: 1
    }
  })

  // Hero区域视差效果
  gsap.to('.hero-content', {
    yPercent: -30,
    ease: 'none',
    scrollTrigger: {
      trigger: '.hero-section',
      start: 'top top',
      end: 'bottom top',
      scrub: 1
    }
  })
}
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.home-view {
  min-height: 100vh;
  background: map-get($ancient-colors, ivory);
}

.main-content {
  // 主内容区域样式
}

// GSAP动画相关样式
.gsap-reveal {
  opacity: 0;
  visibility: hidden;
}

.gsap-reveal.active {
  opacity: 1;
  visibility: visible;
}
</style>
