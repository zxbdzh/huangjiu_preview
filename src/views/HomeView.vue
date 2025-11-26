<template>
  <div class="home-view">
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
  
  h1 {
    text-align: center;
    padding: 2rem;
    color: map-get($ancient-colors, brown-dark);
  }
}
</style>
