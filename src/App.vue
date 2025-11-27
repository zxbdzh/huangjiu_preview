<script setup lang="ts">
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import AppNavbar from './components/common/AppNavbar.vue'
import AppFooter from './components/common/AppFooter.vue'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  console.log('App.vue onMounted - 开始初始化动画')
  
  // 首先设置初始背景色
  document.body.style.backgroundColor = '#424242'
  
  // 页面加载完成后的初始化动画
  gsap.from('body', {
    opacity: 0,
    duration: 1,
    ease: 'power2.inOut',
    onStart: () => console.log('body opacity animation started'),
    onComplete: () => console.log('body opacity animation completed')
  })
  
  // 背景色渐入动画 - 使用更强制的方式
  gsap.to('body', {
    backgroundColor: '#FFFFF0', // ivory颜色
    duration: 2.5,
    ease: 'power2.out',
    onStart: () => {
      console.log('background color animation started')
      document.body.style.backgroundColor = '#424242'
    },
    onComplete: () => console.log('background color animation completed')
  })
  
  // 延迟初始化滚动触发动画，确保DOM完全加载
  // 生产环境可能需要更长的等待时间
  setTimeout(() => {
    console.log('开始初始化滚动动画')
    initScrollAnimations()
  }, 1000) // 增加延迟时间到1秒
})

const initScrollAnimations = () => {
  console.log('initScrollAnimations 开始执行')
  
  // 为所有section添加滚动显示动画
  const sections = document.querySelectorAll('section')
  console.log(`找到 ${sections.length} 个 section 元素`)
  sections.forEach((section, index) => {
    console.log(`处理第 ${index + 1} 个 section:`, section.className)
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
  console.log('initParallaxEffects 开始执行')
  
  // 多重选择器策略，确保在生产环境中也能找到元素
  const homeViewSelectors = [
    '.home-view',
    '[data-home-view]',
    '.home-view-container',
    'main > div',
    '.router-view > div'
  ]
  
  let homeViewElement: Element | null = null
  for (const selector of homeViewSelectors) {
    homeViewElement = document.querySelector(selector)
    if (homeViewElement) {
      console.log(`使用选择器 ${selector} 成功找到home-view元素`)
      break
    }
  }
  
  if (!homeViewElement) {
    // 使用重试机制
    let retries = 0
    const maxRetries = 10
    
    const retryFindElement = () => {
      for (const selector of homeViewSelectors) {
        homeViewElement = document.querySelector(selector)
        if (homeViewElement) {
          console.log(`重试第${retries + 1}次，使用选择器 ${selector} 找到home-view元素`)
          break
        }
      }
      
      if (homeViewElement) {
        initParallaxForElement(homeViewElement)
      } else if (retries < maxRetries) {
        retries++
        console.log(`未找到home-view元素，第${retries + 1}次重试`)
        setTimeout(retryFindElement, 200)
      } else {
        console.warn('多次重试后仍无法找到home-view元素，跳过视差效果初始化')
      }
    }
    
    retryFindElement()
    return
  }
  
  initParallaxForElement(homeViewElement)
}

const initParallaxForElement = (homeViewElement: Element) => {
  // 背景纹理视差
  const backgroundPatterns = document.querySelectorAll('.background-pattern')
  console.log(`找到 ${backgroundPatterns.length} 个 .background-pattern 元素`)
  backgroundPatterns.forEach(pattern => {
    gsap.to(pattern, {
      yPercent: -30,
      ease: 'none',
      scrollTrigger: {
        trigger: homeViewElement,
        start: 'top top',
        end: 'bottom top',
        scrub: 1
      }
    })
  })
  
  // 标题视差效果
  const titles = document.querySelectorAll('.section-title')
  console.log(`找到 ${titles.length} 个 .section-title 元素`)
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

const initCardAnimations = () => {
  console.log('initCardAnimations 开始执行')
  const cards = document.querySelectorAll('.ancient-card')
  console.log(`找到 ${cards.length} 个 .ancient-card 元素`)
  cards.forEach((card, index) => {
    console.log(`处理第 ${index + 1} 个 ancient-card`)
    // 鼠标进入动画
    card.addEventListener('mouseenter', () => {
      console.log('鼠标进入卡片')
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
      console.log('鼠标离开卡片')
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
  console.log('initButtonAnimations 开始执行')
  const buttons = document.querySelectorAll('.ancient-btn')
  console.log(`找到 ${buttons.length} 个 .ancient-btn 元素`)
  buttons.forEach((btn, index) => {
    console.log(`处理第 ${index + 1} 个 ancient-btn`)
    // 点击涟漪效果
    btn.addEventListener('click', (e: Event) => {
      console.log('按钮被点击')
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
          onComplete: () => {
            console.log('涟漪动画完成')
            ripple.remove()
          }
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
