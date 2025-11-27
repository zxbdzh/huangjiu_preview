<template>
  <div class="home-view home-view-container" data-home-view>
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
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import HeroSection from '@/components/sections/HeroSection.vue'
import BackgroundSection from '@/components/sections/BackgroundSection.vue'
import UnitySection from '@/components/sections/UnitySection.vue'
import ProductsSection from '@/components/sections/ProductsSection.vue'
import PurchaseSection from '@/components/sections/PurchaseSection.vue'

onMounted(() => {
  console.log('HomeView 已挂载')
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.home-view {
  min-height: 100vh;
  background: map-get($ancient-colors, ivory);
  position: relative;
  overflow: hidden;
  
  // 添加背景纹理
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-image: map-get($patterns, cloud-pattern);
    background-repeat: repeat;
    opacity: 0.08;
    z-index: 0;
    pointer-events: none;
  }
  
  h1 {
    text-align: center;
    padding: 2rem;
    color: map-get($ancient-colors, brown-dark);
    position: relative;
    z-index: 1;
  }
  
  // 为section添加视差效果
  :deep(section) {
    position: relative;
    z-index: 2;
    transition: transform 0.3s ease-out;
  }
  
  // 为背景图案添加视差
  :deep(.background-pattern) {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 100%;
    opacity: 0.15;
    z-index: 1;
    pointer-events: none;
  }
}

// 响应式调整
@media (max-width: 768px) {
  .home-view {
    &::before {
      opacity: 0.05;
    }
  }
}
</style>
