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
  
  // 背景色渐入动画
  gsap.fromTo('body', 
    {
      backgroundColor: '#424242' // ink-light颜色
    },
    {
      backgroundColor: '#FFFFF0', // ivory颜色
      duration: 2.5,
      ease: 'power2.out'
    }
  )
  
  // 初始化滚动触发动画
  initScrollAnimations()
})

const initScrollAnimations = () => {
  // 为所有section添加滚动显示动画
  const sections = document.querySelectorAll('section')
  sections.forEach((section, index) => {
    gsap.from(section, {
      opacity: 0,
      y: 60,
      duration: 1.2,
      delay: index * 0.15,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: section,
        start: 'top 80%',
        toggleActions: 'play none none reverse'
      }
    })
  })
  
  // 为卡片添加悬停动画监听
  initCardAnimations()
  
  // 为按钮添加交互动画
  initButtonAnimations()
  
  // 初始化视差效果
  initParallaxEffects()
}

const initParallaxEffects = () => {
  // 背景纹理视差
  const backgroundPatterns = document.querySelectorAll('.background-pattern')
  backgroundPatterns.forEach(pattern => {
    gsap.to(pattern, {
      yPercent: -30,
      ease: 'none',
      scrollTrigger: {
        trigger: '.home-view',
        start: 'top top',
        end: 'bottom top',
        scrub: 1
      }
    })
  })
  
  // 标题视差效果
  const titles = document.querySelectorAll('.section-title')
  titles.forEach(title => {
    gsap.to(title, {
      yPercent: -20,
      ease: 'none',
      scrollTrigger: {
        trigger: title,
        start: 'top bottom',
        end: 'bottom top',
        scrub: 0.8,
      }
    })
  })
}
}

const initCardAnimations = () => {
  const cards = document.querySelectorAll('.ancient-card')
  cards.forEach(card => {
    // 鼠标进入动画
    card.addEventListener('mouseenter', () => {
      gsap.to(card, {
        y: -8,
        scale: 1.02,
        boxShadow: '0 12px 40px rgba(139, 69, 19, 0.25)',
        duration: 0.3,
        ease: 'power2.out'
      })
    })
    
    // 鼠标离开动画
    card.addEventListener('mouseleave', () => {
      gsap.to(card, {
        y: 0,
        scale: 1,
        boxShadow: '0 2px 12px rgba(139, 69, 19, 0.1)',
        duration: 0.3,
        ease: 'power2.out'
      })
    })
  })
}

const initButtonAnimations = () => {
  const buttons = document.querySelectorAll('.ancient-btn')
  buttons.forEach(btn => {
    // 点击涟漪效果
    btn.addEventListener('click', (e: Event) => {
      const mouseEvent = e as MouseEvent
      const ripple = document.createElement('span')
      ripple.className = 'ripple-effect'
      btn.appendChild(ripple)
      
      const rect = btn.getBoundingClientRect()
      const size = Math.max(rect.width, rect.height)
      const x = mouseEvent.clientX - rect.left - size / 2
      const y = mouseEvent.clientY - rect.top - size / 2
      
      ripple.style.width = ripple.style.height = size + 'px'
      ripple.style.left = x + 'px'
      ripple.style.top = y + 'px'
      
      gsap.fromTo(ripple,
        {
          scale: 0,
          opacity: 1
        },
        {
          scale: 2,
          opacity: 0,
          duration: 0.6,
          ease: 'power2.out',
          onComplete: () => ripple.remove()
        }
      )
    })
  })
}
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
