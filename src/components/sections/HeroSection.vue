<template>
  <section id="home" class="hero-section">
    <div class="hero-background">
      <!-- 背景装饰 -->
      <div class="background-pattern ancient-texture-cloud"></div>
      <div class="floating-elements">
        <div 
          v-for="(element, index) in floatingElements" 
          :key="index"
          class="floating-element"
          :style="{
            left: element.left,
            top: element.top,
            animationDelay: element.delay,
            animationDuration: element.duration
          }"
        >
          {{ element.symbol }}
        </div>
      </div>
    </div>

    <div class="hero-content">
      <div class="ancient-container">
        <div class="hero-grid">
          <!-- 左侧文字内容 -->
          <div class="hero-text">
            <h1 class="hero-title ancient-text-gradient fade-in-down">
              千年黄酒文化
            </h1>
            <p class="hero-subtitle fade-in-up">
              传承古法酿造技艺，品味东方酒韵之美
            </p>
            <div class="hero-description fade-in-up">
              <p>
                黄酒，作为中华民族最古老的酒类之一，承载着千年的文化底蕴。
                从春秋战国时期的祭祀酒礼，到如今成为国家级非物质文化遗产，
                每一滴黄酒都凝聚着古人的智慧与匠心。
              </p>
              <p>
                我们致力于将传统酿造工艺与现代科技相结合，
                让这份珍贵的文化遗产在新时代焕发新的光彩。
              </p>
            </div>
            
            <!-- 行动按钮 -->
            <div class="hero-actions fade-in-up">
              <button class="ancient-btn primary large" @click="scrollToSection('background')">
                <span>探索文化</span>
                <span class="btn-arrow">→</span>
              </button>
              <button class="ancient-btn secondary large" @click="scrollToSection('unity')">
                <span>互动体验</span>
                <span class="btn-arrow">◆</span>
              </button>
            </div>
          </div>

          <!-- 右侧装饰元素 -->
          <div class="hero-visual fade-in-right">
            <div class="wine-jar-container">
              <div class="wine-jar">
                <div class="jar-lid"></div>
                <div class="jar-body">
                  <div class="jar-decoration">
                    <div class="decoration-line"></div>
                    <div class="decoration-pattern"></div>
                  </div>
                </div>
                <div class="jar-shadow"></div>
              </div>
              
              <!-- 酒杯装饰 -->
              <div class="wine-cups">
                <div class="cup cup-1"></div>
                <div class="cup cup-2"></div>
                <div class="cup cup-3"></div>
              </div>
            </div>

            <!-- 传统纹样装饰 -->
            <div class="traditional-pattern">
              <div class="pattern-ring"></div>
              <div class="pattern-center">黄</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 装饰性波浪 -->
    <div class="wave-separator">
      <svg viewBox="0 0 1200 120" preserveAspectRatio="none">
        <path d="M0,0V46.29c47.79,22.2,103.59,32.17,158,28,70.36-5.37,136.33-33.31,206.8-37.5C438.64,32.43,512.34,53.67,583,72.05c69.27,18,138.3,24.88,209.4,13.08,36.15-6,69.85-17.84,104.45-29.34C989.49,25,1113-14.29,1200,52.47V0Z" 
              opacity=".25" 
              fill="currentColor"></path>
        <path d="M0,0V15.81C13,36.92,27.64,56.86,47.69,72.05,99.41,111.27,165,111,224.58,91.58c31.15-10.15,60.09-26.07,89.67-39.8,40.92-19,84.73-46,130.83-49.67,36.26-2.85,70.9,9.42,98.6,31.56,31.77,25.39,62.32,62,103.63,73,40.44,10.79,81.35-6.69,119.13-24.28s75.16-39,116.92-43.05c59.73-5.85,113.28,22.88,168.9,38.84,30.2,8.66,59,6.17,87.09-7.5,22.43-10.89,48-26.93,60.65-49.24V0Z" 
              opacity=".5" 
              fill="currentColor"></path>
        <path d="M0,0V5.63C149.93,59,314.09,71.32,475.83,42.57c43-7.64,84.23-20.12,127.61-26.46,59-8.63,112.48,12.24,165.56,35.4C827.93,77.22,886,95.24,951.2,90c86.53-7,172.46-45.71,248.8-84.81V0Z" 
              fill="currentColor"></path>
      </svg>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface FloatingElement {
  symbol: string
  left: string
  top: string
  delay: string
  duration: string
}

const floatingElements = ref<FloatingElement[]>([
  { symbol: '◆', left: '10%', top: '20%', delay: '0s', duration: '3s' },
  { symbol: '●', left: '85%', top: '15%', delay: '1s', duration: '4s' },
  { symbol: '▲', left: '75%', top: '70%', delay: '2s', duration: '3.5s' },
  { symbol: '■', left: '15%', top: '80%', delay: '1.5s', duration: '4.5s' },
  { symbol: '◇', left: '90%', top: '40%', delay: '2.5s', duration: '3s' },
  { symbol: '○', left: '5%', top: '50%', delay: '3s', duration: '5s' }
])

const scrollToSection = (sectionId: string) => {
  const element = document.querySelector(`#${sectionId}`)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

onMounted(() => {
  // 添加页面加载动画
  setTimeout(() => {
    document.querySelectorAll('.fade-in-down, .fade-in-up, .fade-in-right').forEach((el, index) => {
      setTimeout(() => {
        el.classList.add('animated')
      }, index * 200)
    })
  }, 100)
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.hero-section {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, ivory) 0%, 
    map-get($ancient-colors, cream) 50%, 
    map-get($ancient-colors, ivory) 100%);
  overflow: hidden;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.background-pattern {
  width: 100%;
  height: 100%;
  opacity: 0.3;
}

.floating-elements {
  position: absolute;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.floating-element {
  position: absolute;
  font-size: map-get($font-sizes, title-large);
  color: rgba(212, 175, 55, 0.2);
  animation: float var(--duration, 3s) ease-in-out infinite;
  font-family: map-get($font-family-decoration, decoration);
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  25% { transform: translateY(-10px) rotate(5deg); }
  50% { transform: translateY(0) rotate(0deg); }
  75% { transform: translateY(10px) rotate(-5deg); }
}

.hero-content {
  position: relative;
  z-index: 2;
  padding: map-get($spacing, 5xl) 0;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: map-get($spacing, 4xl);
  align-items: center;

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr;
    gap: map-get($spacing, 3xl);
    text-align: center;
  }
}

.hero-text {
  .hero-title {
    font-family: map-get($font-family-title, title);
    font-size: map-get($font-sizes, title-hero);
    line-height: 1.2;
    margin-bottom: map-get($spacing, lg);
    letter-spacing: 0.05em;
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .hero-subtitle {
    font-family: map-get($font-family-ancient, ancient);
    font-size: map-get($font-sizes, title-medium);
    color: map-get($ancient-colors, brown-dark);
    margin-bottom: map-get($spacing, xl);
    opacity: 0;
    transform: translateY(20px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .hero-description {
    margin-bottom: map-get($spacing, 3xl);
    opacity: 0;
    transform: translateY(20px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }

    p {
      margin-bottom: map-get($spacing, lg);
      line-height: 1.8;
      color: map-get($ancient-colors, ink-gray);
    }
  }

  .hero-actions {
    display: flex;
    gap: map-get($spacing, lg);
    flex-wrap: wrap;
    opacity: 0;
    transform: translateY(20px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: map-get($breakpoints, lg)) {
      justify-content: center;
    }

    .ancient-btn {
      &.large {
        padding: map-get($spacing, md) map-get($spacing, 2xl);
        font-size: map-get($font-sizes, body-large);
      }

      .btn-arrow {
        margin-left: map-get($spacing, sm);
        transition: transform map-get($duration, normal) map-get($easing, ease-ancient);
      }

      &:hover .btn-arrow {
        transform: translateX(5px);
      }
    }
  }
}

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  opacity: 0;
  transform: translateX(50px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateX(0);
  }
}

.wine-jar-container {
  position: relative;
  width: 300px;
  height: 400px;
}

.wine-jar {
  position: relative;
  width: 200px;
  height: 350px;
  margin: 0 auto;
}

.jar-lid {
  position: absolute;
  top: -20px;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 30px;
  background: linear-gradient(180deg, 
    map-get($ancient-colors, brown-dark) 0%, 
    map-get($ancient-colors, brown-medium) 100%);
  border-radius: map-get($border-radius, lg);
  border: 2px solid map-get($ancient-colors, rosewood);
}

.jar-body {
  position: relative;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, rosewood-light) 0%, 
    map-get($ancient-colors, rosewood) 50%, 
    map-get($ancient-colors, brown-dark) 100%);
  border-radius: map-get($border-radius, xl) map-get($border-radius, xl) map-get($border-radius, lg) map-get($border-radius, lg);
  border: 3px solid map-get($ancient-colors, brown-dark);
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    top: 20px;
    left: 50%;
    transform: translateX(-50%);
    width: 140px;
    height: 80px;
    background: linear-gradient(180deg, 
      rgba(139, 69, 19, 0.3) 0%, 
      rgba(212, 175, 55, 0.2) 100%);
    border-radius: 50%;
    filter: blur(20px);
  }
}

.jar-decoration {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 160px;
  height: 200px;

  .decoration-line {
    position: absolute;
    top: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 2px;
    height: 100%;
    background: linear-gradient(180deg, 
      transparent 0%, 
      map-get($ancient-colors, gold) 20%, 
      map-get($ancient-colors, gold) 80%, 
      transparent 100%);
  }

  .decoration-pattern {
    position: absolute;
    top: 30%;
    left: 50%;
    transform: translateX(-50%);
    width: 100px;
    height: 100px;
    border: 2px solid map-get($ancient-colors, gold);
    border-radius: 50%;
    
    &::before {
      content: '黄';
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-family: map-get($font-family-title, title);
      font-size: map-get($font-sizes, title-large);
      color: map-get($ancient-colors, gold);
      text-shadow: 2px 2px 4px rgba(139, 69, 19, 0.3);
    }
  }
}

.jar-shadow {
  position: absolute;
  bottom: -20px;
  left: 50%;
  transform: translateX(-50%);
  width: 160px;
  height: 20px;
  background: rgba(139, 69, 19, 0.2);
  border-radius: 50%;
  filter: blur(10px);
}

.wine-cups {
  position: absolute;
  bottom: 20px;
  right: -80px;
}

.cup {
  position: absolute;
  width: 40px;
  height: 60px;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, cream) 0%, 
    map-get($ancient-colors, primary-amber-light) 100%);
  border: 2px solid map-get($ancient-colors, primary-amber);
  border-radius: map-get($border-radius, sm) map-get($border-radius, sm) map-get($border-radius, lg) map-get($border-radius, lg);

  &.cup-1 {
    transform: rotate(-15deg) translateY(0);
  }

  &.cup-2 {
    transform: rotate(5deg) translateY(-30px) translateX(20px);
  }

  &.cup-3 {
    transform: rotate(10deg) translateY(-60px) translateX(40px);
  }
}

.traditional-pattern {
  position: absolute;
  top: 50%;
  right: -100px;
  transform: translateY(-50%);
  width: 200px;
  height: 200px;

  .pattern-ring {
    width: 100%;
    height: 100%;
    border: 3px solid map-get($ancient-colors, primary-amber);
    border-radius: 50%;
    position: relative;
    animation: rotate 10s linear infinite;

    &::before {
      content: '';
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 20px;
      height: 20px;
      background: map-get($ancient-colors, primary-amber);
      border-radius: 50%;
    }
  }

  .pattern-center {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-family: map-get($font-family-title, title);
    font-size: map-get($font-sizes, title-large);
    color: map-get($ancient-colors, primary-amber);
  }
}

@keyframes rotate {
  from { transform: translateY(-50%) rotate(0deg); }
  to { transform: translateY(-50%) rotate(360deg); }
}

.wave-separator {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  width: 100%;
  height: 120px;
  overflow: hidden;
  line-height: 0;
  color: map-get($ancient-colors, primary-amber-light);
  
  svg {
    position: relative;
    display: block;
    width: calc(100% + 1.3px);
    height: 120px;
  }
}

// 初始动画状态
.fade-in-down {
  opacity: 0;
  transform: translateY(-30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
}

.fade-in-up {
  opacity: 0;
  transform: translateY(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
}

.fade-in-right {
  opacity: 0;
  transform: translateX(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
}
</style>
