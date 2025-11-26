<template>
  <nav class="app-navbar" :class="{ 'scrolled': isScrolled }">
    <div class="ancient-container">
      <div class="navbar-content">
        <!-- Logo 区域 -->
        <div class="logo-section">
          <div class="logo">
            <span class="logo-text ancient-text-gradient">黄酒文化</span>
          </div>
        </div>

        <!-- 导航菜单 -->
        <div class="nav-menu" :class="{ 'mobile-open': isMobileMenuOpen }">
          <a 
            v-for="item in navItems" 
            :key="item.id"
            :href="item.href"
            class="nav-link"
            @click="handleNavClick(item)"
          >
            <span class="nav-text">{{ item.name }}</span>
            <span class="nav-decoration">◆</span>
          </a>
        </div>

        <!-- 移动端菜单按钮 -->
        <button 
          class="mobile-menu-btn"
          @click="toggleMobileMenu"
          :class="{ 'active': isMobileMenuOpen }"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>

    <!-- 装饰边框 -->
    <div class="navbar-decoration">
      <div class="decoration-line"></div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface NavItem {
  id: string
  name: string
  href: string
}

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navItems: NavItem[] = [
  { id: 'home', name: '首页', href: '#home' },
  { id: 'background', name: '文化背景', href: '#background' },
  { id: 'unity', name: '互动体验', href: '#unity' },
  { id: 'products', name: '产品展示', href: '#products' },
  { id: 'purchase', name: '选购专区', href: '#purchase' }
]

const handleNavClick = (item: NavItem) => {
  isMobileMenuOpen.value = false
  // 平滑滚动到目标区域
  const element = document.querySelector(item.href)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.app-navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: linear-gradient(135deg, 
    rgba(255, 255, 240, 0.95) 0%, 
    rgba(244, 228, 188, 0.95) 100%);
  backdrop-filter: blur(10px);
  border-bottom: 2px solid rgba(212, 175, 55, 0.3);
  transition: all map-get($duration, normal) map-get($easing, ease-ancient);

  &.scrolled {
    background: rgba(255, 255, 240, 0.98);
    box-shadow: map-get($shadows, medium);
    border-bottom-color: rgba(212, 175, 55, 0.5);
  }
}

.navbar-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: map-get($spacing, md) 0;
  position: relative;
}

.logo-section {
  .logo {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);

    .logo-text {
      font-family: map-get($font-family-title, title);
      font-size: map-get($font-sizes, title-medium);
      font-weight: bold;
      letter-spacing: 0.1em;
      text-shadow: 2px 2px 4px rgba(139, 69, 19, 0.2);
    }
  }
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: map-get($spacing, xl);

  @media (max-width: map-get($breakpoints, lg)) {
    position: fixed;
    top: 0;
    right: -100%;
    width: 280px;
    height: 100vh;
    background: linear-gradient(135deg, 
      rgba(255, 255, 240, 0.98) 0%, 
      rgba(244, 228, 188, 0.98) 100%);
    backdrop-filter: blur(10px);
    flex-direction: column;
    justify-content: flex-start;
    padding: map-get($spacing, 3xl) map-get($spacing, lg);
    gap: map-get($spacing, lg);
    box-shadow: map-get($shadows, deep);
    transition: right map-get($duration, normal) map-get($easing, ease-ancient);
    border-left: 2px solid map-get($ancient-colors, primary-amber);

    &.mobile-open {
      right: 0;
    }
  }
}

.nav-link {
  display: flex;
  align-items: center;
  gap: map-get($spacing, sm);
  padding: map-get($spacing, sm) map-get($spacing, md);
  font-family: map-get($font-family-ancient, ancient);
  font-size: map-get($font-sizes, body-medium);
  color: map-get($ancient-colors, brown-dark);
  text-decoration: none;
  border-radius: map-get($border-radius, md);
  transition: all map-get($duration, normal) map-get($easing, ease-ancient);
  position: relative;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.2), transparent);
    transition: left map-get($duration, slower) map-get($easing, ease-out-cubic);
  }

  &:hover {
    background-color: rgba(212, 175, 55, 0.1);
    color: map-get($ancient-colors, primary-amber);
    transform: translateY(-2px);

    &::before {
      left: 100%;
    }

    .nav-decoration {
      transform: rotate(180deg) scale(1.2);
    }
  }

  .nav-decoration {
    font-size: map-get($font-sizes, body-small);
    color: map-get($ancient-colors, primary-amber);
    transition: transform map-get($duration, normal) map-get($easing, ease-ancient);
  }
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  justify-content: space-around;
  width: 30px;
  height: 25px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
  z-index: 1001;

  span {
    width: 100%;
    height: 3px;
    background: map-get($ancient-colors, primary-amber);
    border-radius: map-get($border-radius, sm);
    transition: all map-get($duration, normal) map-get($easing, ease-ancient);
    transform-origin: 1px;
  }

  &.active {
    span:nth-child(1) {
      transform: rotate(45deg);
    }

    span:nth-child(2) {
      opacity: 0;
      transform: translateX(20px);
    }

    span:nth-child(3) {
      transform: rotate(-45deg);
    }
  }

  @media (max-width: map-get($breakpoints, lg)) {
    display: flex;
  }
}

.navbar-decoration {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 2px;

  .decoration-line {
    height: 100%;
    background: linear-gradient(90deg, 
      transparent 0%, 
      map-get($ancient-colors, primary-amber) 20%, 
      map-get($ancient-colors, gold) 50%, 
      map-get($ancient-colors, primary-amber) 80%, 
      transparent 100%);
    animation: shimmer 3s ease-in-out infinite;
  }
}

// 移动端遮罩
@media (max-width: map-get($breakpoints, lg)) {
  .app-navbar::after {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(26, 26, 26, 0.5);
    opacity: 0;
    visibility: hidden;
    transition: all map-get($duration, normal) map-get($easing, ease-ancient);
    z-index: 999;
  }

  .app-navbar.scrolled::after {
    opacity: 1;
    visibility: visible;
  }
}
</style>
