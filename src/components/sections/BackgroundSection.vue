<template>
  <section id="background" class="background-section">
    <div class="background-pattern ancient-texture-cloud"></div>
    
    <div class="ancient-container">
      <!-- 区域标题 -->
      <div class="section-header fade-in-up">
        <h2 class="section-title ancient-text-gradient">文化背景</h2>
        <div class="ancient-decoration-divider"></div>
        <p class="section-subtitle">千年传承，匠心独运</p>
      </div>

      <!-- 主要内容区域 -->
      <div class="background-content">
        <!-- 左侧历史介绍 -->
        <div class="history-section">
          <div class="timeline">
            <div 
              v-for="(era, index) in historicalEras" 
              :key="index"
              class="timeline-item"
              :class="{ 'fade-in-left': true, 'animated': animated }"
              :style="{ animationDelay: `${index * 0.2}s` }"
            >
              <div class="timeline-marker">
                <div class="marker-dot"></div>
                <div class="marker-line" v-if="index < historicalEras.length - 1"></div>
              </div>
              <div class="timeline-content ancient-card">
                <h3>{{ era.title }}</h3>
                <p>{{ era.description }}</p>
                <span class="era-period">{{ era.period }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 右侧文化特色 -->
        <div class="culture-section">
          <div class="culture-grid">
            <div 
              v-for="(culture, index) in culturalFeatures" 
              :key="index"
              class="culture-card ancient-card fade-in-right"
              :style="{ animationDelay: `${index * 0.3}s` }"
            >
              <div class="culture-icon">{{ culture.icon }}</div>
              <h4>{{ culture.title }}</h4>
              <p>{{ culture.description }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 酿造工艺展示 -->
      <div class="brewing-section">
        <h3 class="brewing-title ancient-text-gradient">传统酿造工艺</h3>
        
        <div class="brewing-steps">
          <div 
            v-for="(step, index) in brewingSteps" 
            :key="index"
            class="brewing-step"
            :class="{ 'fade-in-up': true, 'animated': animated }"
            :style="{ animationDelay: `${index * 0.2}s` }"
          >
            <div class="step-number">{{ String(index + 1).padStart(2, '0') }}</div>
            <div class="step-content">
              <h4>{{ step.title }}</h4>
              <p>{{ step.description }}</p>
            </div>
            <div class="step-arrow" v-if="index < brewingSteps.length - 1">→</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface HistoricalEra {
  title: string
  period: string
  description: string
}

interface CulturalFeature {
  icon: string
  title: string
  description: string
}

interface BrewingStep {
  title: string
  description: string
}

const animated = ref(false)

const historicalEras = ref<HistoricalEra[]>([
  {
    title: '春秋战国',
    period: '公元前770-221年',
    description: '黄酒作为祭祀和宴饮的重要酒类，在《周礼》中就有详细记载，是当时社会礼仪文化的重要组成部分。'
  },
  {
    title: '汉唐盛世',
    period: '公元前206-907年',
    description: '黄酒酿造技术日趋成熟，出现了多种香型和特色，成为文人墨客吟诗作赋的灵感源泉。'
  },
  {
    title: '宋元明清',
    period: '960-1912年',
    description: '黄酒酿造工艺达到顶峰，各地形成了独特的酿造流派，黄酒文化深入人心。'
  },
  {
    title: '现代传承',
    period: '1949年至今',
    description: '传统工艺与现代科技相结合，黄酒被评为国家级非物质文化遗产，走向世界舞台。'
  }
])

const culturalFeatures = ref<CulturalFeature[]>([
  {
    icon: '🏺',
    title: '古法酿造',
    description: '沿用千年传统工艺，坚持手工酿造，确保每一滴黄酒都蕴含着古人的智慧。'
  },
  {
    icon: '🌾',
    title: '精选原料',
    description: '选用优质糯米、小麦和鉴湖水，严格把控原料质量，追求完美品质。'
  },
  {
    icon: '🍶',
    title: '陈年窖藏',
    description: '遵循传统窖藏工艺，让黄酒在时光中沉淀，醇香越发浓郁。'
  },
  {
    icon: '🎋',
    title: '文化内涵',
    description: '黄酒不仅是饮品，更是中华文化的载体，承载着深厚的历史底蕴。'
  }
])

const brewingSteps = ref<BrewingStep[]>([
  {
    title: '选料浸泡',
    description: '精选优质糯米，用清水浸泡12小时，使其充分吸水膨胀。'
  },
  {
    title: '蒸煮制曲',
    description: '将糯米蒸煮至熟透，加入传统酒曲，充分搅拌均匀。'
  },
  {
    title: '入缸发酵',
    description: '将原料放入陶缸，在恒温恒湿环境中自然发酵。'
  },
  {
    title: '压榨澄清',
    description: '发酵完成后进行压榨，分离酒液和酒糟，初步澄清。'
  },
  {
    title: '陈酿窖藏',
    description: '将酒液装入陶坛，入窖陈酿，定期翻动，促进陈化。'
  },
  {
    title: '勾兑装瓶',
    description: '根据不同年份和香型进行勾兑调味，最后装瓶上市。'
  }
])

onMounted(() => {
  // 观察元素进入视口时触发动画
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        animated.value = true
        observer.disconnect()
      }
    })
  }, { threshold: 0.1 })

  const section = document.querySelector('.background-section')
  if (section) {
    observer.observe(section)
  }
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.background-section {
  position: relative;
  padding: map-get($spacing, 5xl) 0;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, cream) 0%, 
    map-get($ancient-colors, ivory) 50%, 
    map-get($ancient-colors, cream) 100%);
  overflow: hidden;
}

.section-header {
  text-align: center;
  margin-bottom: map-get($spacing, 4xl);
  opacity: 0;
  transform: translateY(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }

  .section-title {
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    margin-bottom: map-get($spacing, lg);
  }

  .section-subtitle {
    font-family: $font-family-ancient;
    font-size: map-get($font-sizes, body-large);
    color: map-get($ancient-colors, brown-dark);
    margin-top: map-get($spacing, lg);
  }
}

.background-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: map-get($spacing, 4xl);
  margin-bottom: map-get($spacing, 5xl);

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr;
    gap: map-get($spacing, 3xl);
  }
}

.history-section {
  .timeline {
    position: relative;
    padding-left: map-get($spacing, lg);
  }

  .timeline-item {
    position: relative;
    margin-bottom: map-get($spacing, 3xl);
    display: flex;
    align-items: flex-start;
    gap: map-get($spacing, lg);
    opacity: 0;
    transform: translateX(-30px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateX(0);
    }

    .timeline-marker {
      position: relative;
      flex-shrink: 0;

      .marker-dot {
        width: 20px;
        height: 20px;
        background: map-get($ancient-colors, primary-amber);
        border: 3px solid map-get($ancient-colors, gold);
        border-radius: 50%;
        position: relative;
        z-index: 2;
        box-shadow: 0 0 10px rgba(212, 175, 55, 0.3);
      }

      .marker-line {
        position: absolute;
        top: 20px;
        left: 50%;
        transform: translateX(-50%);
        width: 2px;
        height: calc(100% + 4rem);
        background: linear-gradient(180deg, 
          map-get($ancient-colors, primary-amber) 0%, 
          transparent 100%);
        opacity: 0.5;
      }
    }

    .timeline-content {
      flex: 1;
      padding: map-get($spacing, lg);
      background: map-get($ancient-colors, ivory);
      border-left: 4px solid map-get($ancient-colors, primary-amber);

      h3 {
        font-family: $font-family-title;
        font-size: map-get($font-sizes, title-medium);
        color: map-get($ancient-colors, brown-dark);
        margin-bottom: map-get($spacing, sm);
      }

      p {
        line-height: 1.6;
        color: map-get($ancient-colors, ink-gray);
        margin-bottom: map-get($spacing, sm);
      }

      .era-period {
        font-family: $font-family-decoration;
        font-size: map-get($font-sizes, body-small);
        color: map-get($ancient-colors, primary-amber);
        font-weight: bold;
      }
    }
  }
}

.culture-section {
  .culture-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: map-get($spacing, lg);
  }

  .culture-card {
    text-align: center;
    padding: map-get($spacing, lg);
    opacity: 0;
    transform: translateX(30px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateX(0);
    }

    .culture-icon {
      font-size: 3rem;
      margin-bottom: map-get($spacing, md);
      display: block;
    }

    h4 {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, title-medium);
      color: map-get($ancient-colors, brown-dark);
      margin-bottom: map-get($spacing, sm);
    }

    p {
      line-height: 1.6;
      color: map-get($ancient-colors, ink-gray);
      font-size: map-get($font-sizes, body-small);
    }
  }
}

.brewing-section {
  margin-top: map-get($spacing, 5xl);

  .brewing-title {
    text-align: center;
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    margin-bottom: map-get($spacing, 3xl);
  }
}

.brewing-steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: map-get($spacing, lg);

  .brewing-step {
    display: flex;
    align-items: center;
    gap: map-get($spacing, md);
    position: relative;
    opacity: 0;
    transform: translateY(30px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }

    .step-number {
      flex-shrink: 0;
      width: 50px;
      height: 50px;
      background: linear-gradient(135deg, 
        map-get($ancient-colors, primary-amber) 0%, 
        map-get($ancient-colors, gold) 100%);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: $font-family-title;
      font-size: map-get($font-sizes, body-large);
      color: map-get($ancient-colors, ivory);
      font-weight: bold;
      box-shadow: map-get($shadows, ancient);
    }

    .step-content {
      flex: 1;

      h4 {
        font-family: $font-family-title;
        font-size: map-get($font-sizes, title-medium);
        color: map-get($ancient-colors, brown-dark);
        margin-bottom: map-get($spacing, sm);
      }

      p {
        line-height: 1.6;
        color: map-get($ancient-colors, ink-gray);
        font-size: map-get($font-sizes, body-small);
      }
    }

    .step-arrow {
      position: absolute;
      right: -25px;
      top: 50%;
      transform: translateY(-50%);
      font-size: map-get($font-sizes, title-large);
      color: map-get($ancient-colors, primary-amber);
      opacity: 0.6;

      @media (max-width: map-get($breakpoints, md)) {
        display: none;
      }
    }
  }
}

@media (max-width: map-get($breakpoints, lg)) {
  .culture-grid {
    grid-template-columns: 1fr;
  }

  .brewing-steps {
    grid-template-columns: 1fr;
  }
}
</style>
