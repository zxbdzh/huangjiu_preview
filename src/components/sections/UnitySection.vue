<template>
  <section id="unity" class="unity-section">
    <div class="background-pattern ancient-texture-cloud"></div>
    
    <div class="ancient-container">
      <!-- 区域标题 -->
      <div class="section-header fade-in-up">
        <h2 class="section-title ancient-text-gradient">互动体验</h2>
        <div class="ancient-decoration-divider"></div>
        <p class="section-subtitle">沉浸式黄酒文化体验</p>
      </div>

      <!-- Unity WebGL 容器 -->
      <div class="unity-container fade-in-up">
        <!-- 桌面端Unity体验 -->
        <div class="unity-desktop">
          <div class="unity-wrapper ancient-card">
            <!-- 装饰边框 -->
            <div class="ancient-decoration top-left"></div>
            <div class="ancient-decoration top-right"></div>
            <div class="ancient-decoration bottom-left"></div>
            <div class="ancient-decoration bottom-right"></div>
            
            <!-- Unity WebGL iframe -->
            <div class="unity-iframe-container">
              <iframe
                ref="unityFrame"
                :src="unityWebglUrl"
                class="unity-iframe"
                frameborder="0"
                allowfullscreen
                scrolling="no"
                @load="onUnityLoad"
                @error="onUnityError"
              ></iframe>
              
              <!-- 加载状态 -->
              <div v-if="isLoading" class="unity-loading">
                <div class="loading-spinner">
                  <div class="spinner-ring"></div>
                  <div class="spinner-ring"></div>
                  <div class="spinner-ring"></div>
                </div>
                <p class="loading-text">正在加载互动体验...</p>
                <div class="loading-progress">
                  <div class="progress-bar" :style="{ width: loadingProgress + '%' }"></div>
                </div>
              </div>
              
              <!-- 错误状态 -->
              <div v-if="hasError" class="unity-error">
                <div class="error-icon">⚠️</div>
                <h3>加载失败</h3>
                <p>{{ errorMessage }}</p>
                <button class="ancient-btn primary" @click="retryLoading">
                  重新加载
                </button>
              </div>
            </div>

            <!-- 控制面板 -->
            <div class="unity-controls" v-if="!isLoading && !hasError">
              <button 
                class="control-btn ancient-btn secondary"
                @click="toggleFullscreen"
                :disabled="!isUnityReady"
              >
                <span class="btn-icon">⛶</span>
                <span>全屏体验</span>
              </button>
              
              <button 
                class="control-btn ancient-btn secondary"
                @click="toggleSound"
                :disabled="!isUnityReady"
              >
                <span class="btn-icon">{{ isSoundOn ? '🔊' : '🔇' }}</span>
                <span>{{ isSoundOn ? '静音' : '开启声音' }}</span>
              </button>
              
              <button 
                class="control-btn ancient-btn secondary"
                @click="restartExperience"
                :disabled="!isUnityReady"
              >
                <span class="btn-icon">↻</span>
                <span>重新开始</span>
              </button>
            </div>
          </div>

          <!-- 体验说明 -->
          <div class="experience-info fade-in-up">
            <div class="info-card ancient-card">
              <h3 class="info-title">
                <span class="info-icon">🎮</span>
                体验说明
              </h3>
              <div class="info-content">
                <div class="info-item">
                  <h4>🖱️ 鼠标操作</h4>
                  <p>使用鼠标拖拽旋转视角，滚轮缩放场景</p>
                </div>
                <div class="info-item">
                  <h4>⌨️ 键盘控制</h4>
                  <p>WASD移动，空格跳跃，ESC退出全屏</p>
                </div>
                <div class="info-item">
                  <h4>📱 触屏操作</h4>
                  <p>单指滑动旋转，双指缩放，点击互动</p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 移动端提示 -->
        <div class="unity-mobile">
          <div class="mobile-notice ancient-card">
            <div class="notice-icon">💻</div>
            <h3 class="notice-title">互动体验</h3>
            <p class="notice-description">
              为获得最佳体验效果，建议使用PC端访问此页面。
              Unity WebGL互动体验需要更大的屏幕和精确的操作控制。
            </p>
            <div class="notice-features">
              <div class="feature-item">
                <span class="feature-icon">🖱️</span>
                <span>精确鼠标控制</span>
              </div>
              <div class="feature-item">
                <span class="feature-icon">⌨️</span>
                <span>完整键盘操作</span>
              </div>
              <div class="feature-item">
                <span class="feature-icon">🖥️</span>
                <span>大屏视觉效果</span>
              </div>
            </div>
            <div class="notice-tip">
              <small>💡 提示：您可以在电脑上访问此网站体验完整的3D互动内容</small>
            </div>
          </div>
        </div>
      </div>

      <!-- 特色功能展示 -->
      <div class="features-section">
        <h3 class="features-title ancient-text-gradient">体验特色</h3>
        <div class="features-grid">
          <div 
            v-for="(feature, index) in experienceFeatures" 
            :key="index"
            class="feature-card ancient-card fade-in-up"
            :style="{ animationDelay: `${index * 0.2}s` }"
          >
            <div class="feature-icon">{{ feature.icon }}</div>
            <h4>{{ feature.title }}</h4>
            <p>{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick } from 'vue'

interface ExperienceFeature {
  icon: string
  title: string
  description: string
}

const unityFrame = ref<HTMLIFrameElement>()
const isLoading = ref(true)
const hasError = ref(false)
const loadingProgress = ref(0)
const isUnityReady = ref(false)
const isSoundOn = ref(true)
const errorMessage = ref('')
const unityWebglUrl = import.meta.env.VITE_UNITY_WEBGL_URL || '/game/'

const experienceFeatures = ref<ExperienceFeature[]>([
  {
    icon: '🏺',
    title: '3D酒坛展示',
    description: '高精度3D建模，360度观察传统黄酒坛的精美细节'
  },
  {
    icon: '🍶',
    title: '酿造过程模拟',
    description: '互动式体验传统酿造工艺，了解每一个制作环节'
  },
  {
    icon: '🎯',
    title: '知识问答',
    description: '趣味问答环节，测试您对黄酒文化的了解程度'
  },
  {
    icon: '🏨',
    title: '文化场景',
    description: '沉浸式古代酒坊场景，感受浓厚的传统文化氛围'
  }
])

const onUnityLoad = () => {
  console.log('Unity WebGL loaded successfully')
  simulateLoadingProgress()
}

const onUnityError = () => {
  console.error('Failed to load Unity WebGL')
  hasError.value = true
  isLoading.value = false
  errorMessage.value = '无法加载互动体验，请检查网络连接后重试'
}

const simulateLoadingProgress = () => {
  let progress = 0
  const interval = setInterval(() => {
    progress += Math.random() * 15
    if (progress >= 100) {
      progress = 100
      loadingProgress.value = progress
      clearInterval(interval)
      
      setTimeout(() => {
        isLoading.value = false
        isUnityReady.value = true
      }, 500)
    } else {
      loadingProgress.value = progress
    }
  }, 300)
}

const retryLoading = () => {
  hasError.value = false
  isLoading.value = true
  loadingProgress.value = 0
  
  // 重新加载iframe
  if (unityFrame.value) {
    unityFrame.value.src = unityFrame.value.src
  }
}

const toggleFullscreen = () => {
  console.log('=== 智能全屏方案 ===')
  
  // 1. 先尝试Unity全屏（保持原有逻辑）
  if (unityFrame.value && unityFrame.value.contentWindow) {
    console.log('1. 发送Unity全屏消息')
    
    const message = { type: 'fullscreen' }
    console.log('2. Unity消息:', message)
    unityFrame.value.contentWindow.postMessage(message, '*')
    
    // 2. 500ms后检查Unity是否响应，如果没响应就用浏览器API
    setTimeout(() => {
      console.log('3. 检查Unity是否响应全屏...')
      
      if (!document.fullscreenElement) {
        console.log('4. Unity未响应，使用浏览器全屏API')
        
        // 尝试浏览器全屏作为备选方案
        const iframe = document.querySelector('.unity-iframe')
        const container = document.querySelector('.unity-iframe-container')
        
        // 优先尝试iframe全屏
        if (iframe?.requestFullscreen) {
          iframe.requestFullscreen().catch(err => {
            console.error('5. iframe全屏失败:', err)
            // 备选容器全屏
            container?.requestFullscreen?.().catch(console.error)
          })
        } else if (container?.requestFullscreen) {
          console.log('6. 使用容器全屏')
          container.requestFullscreen().catch(console.error)
        } else {
          console.warn('7. 浏览器不支持全屏API')
        }
      } else {
        console.log('8. Unity成功响应全屏')
      }
    }, 500)
  } else {
    console.error('0. iframe或contentWindow不存在')
  }
}


const toggleSound = () => {
  isSoundOn.value = !isSoundOn.value
  // 这里可以发送消息到Unity实例控制音量
  console.log('Sound toggled:', isSoundOn.value)
}

const restartExperience = () => {
  // 重新加载Unity实例
  if (unityFrame.value) {
    unityFrame.value.src = unityFrame.value.src
    isLoading.value = true
    isUnityReady.value = false
    simulateLoadingProgress()
  }
}

onMounted(async () => {
  await nextTick()
  
  // 添加页面动画
  setTimeout(() => {
    document.querySelectorAll('.fade-in-up').forEach((el, index) => {
      setTimeout(() => {
        el.classList.add('animated')
      }, index * 200)
    })
  }, 100)
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.unity-section {
  position: relative;
  padding: map-get($spacing, 3xl) 0;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, ivory) 0%, 
    map-get($ancient-colors, cream) 50%, 
    map-get($ancient-colors, ivory) 100%);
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

.unity-container {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: map-get($spacing, 3xl);
  margin-bottom: map-get($spacing, 5xl);

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr;
    gap: map-get($spacing, 2xl);
    justify-items: center; // 居中对齐
  }
}

// 移动端提示样式
.unity-mobile {
  width: 100%;
  max-width: 600px; // 限制最大宽度
  margin: 0 auto; // 水平居中
  
  .mobile-notice {
    text-align: center;
    padding: map-get($spacing, 3xl);
    background: linear-gradient(135deg, 
      map-get($ancient-colors, primary-amber-light) 0%, 
      map-get($ancient-colors, cream) 100%);
    border: 2px solid map-get($ancient-colors, primary-amber);
    
    .notice-icon {
      font-size: 4rem;
      margin-bottom: map-get($spacing, lg);
      display: block;
    }
    
    .notice-title {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, title-large);
      color: map-get($ancient-colors, brown-dark);
      margin-bottom: map-get($spacing, lg);
    }
    
    .notice-description {
      font-size: map-get($font-sizes, body-medium);
      line-height: 1.6;
      color: map-get($ancient-colors, ink-gray);
      margin-bottom: map-get($spacing, 2xl);
    }
    
    .notice-features {
      display: flex;
      flex-direction: column;
      gap: map-get($spacing, md);
      margin-bottom: map-get($spacing, 2xl);
      
      .feature-item {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: map-get($spacing, sm);
        font-size: map-get($font-sizes, body-small);
        color: map-get($ancient-colors, brown-dark);
        
        .feature-icon {
          font-size: map-get($font-sizes, body-medium);
        }
      }
    }
    
    .notice-tip {
      font-family: $font-family-ancient;
      color: map-get($ancient-colors, primary-amber);
      font-style: italic;
    }
  }
}

.unity-wrapper {
  position: relative;
  background: map-get($ancient-colors, ivory);
  border-radius: map-get($border-radius, lg);
  overflow: hidden;
  padding: map-get($spacing, lg);
  min-height: 600px;
}

.unity-iframe-container {
  position: relative;
  width: 100%;
  height: 500px;
  background: map-get($ancient-colors, brown-dark);
  border-radius: map-get($border-radius, md);
  overflow: hidden;
  /* 确保容器本身不产生滚动条 */
  scrollbar-width: none;
  -ms-overflow-style: none;
  
  &::-webkit-scrollbar {
    display: none;
    width: 0;
    height: 0;
  }
}

.unity-iframe {
  width: 100%;
  height: 100%;
  border: none;
  background: transparent;
  /* 强制隐藏所有滚动条 */
  scrolling: no;
  overflow: hidden;
  scrollbar-width: none;
  -ms-overflow-style: none;
  
  &::-webkit-scrollbar {
    display: none !important;
    width: 0 !important;
    height: 0 !important;
    background: transparent !important;
  }
  
  &::-webkit-scrollbar-track {
    display: none !important;
    background: transparent !important;
  }
  
  &::-webkit-scrollbar-thumb {
    display: none !important;
    background: transparent !important;
  }
  
  &::-webkit-scrollbar-corner {
    display: none !important;
    background: transparent !important;
  }
  
  /* 额外的安全措施 */
  &::-webkit-scrollbar {
    -webkit-appearance: none;
    appearance: none;
  }
}

.unity-loading {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(26, 26, 26, 0.9);
  color: map-get($ancient-colors, ivory);
  z-index: 10;
}

.loading-spinner {
  position: relative;
  width: 60px;
  height: 60px;
  margin-bottom: map-get($spacing, lg);
}

.spinner-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 3px solid transparent;
  border-top: 3px solid map-get($ancient-colors, primary-amber);
  border-radius: 50%;
  animation: spin 1s linear infinite;

  &:nth-child(2) {
    width: 80%;
    height: 80%;
    top: 10%;
    left: 10%;
    border-top: 3px solid map-get($ancient-colors, gold);
    animation-duration: 1.2s;
    animation-direction: reverse;
  }

  &:nth-child(3) {
    width: 60%;
    height: 60%;
    top: 20%;
    left: 20%;
    border-top: 3px solid map-get($ancient-colors, primary-amber-light);
    animation-duration: 0.8s;
  }
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.loading-text {
  font-family: $font-family-ancient;
  font-size: map-get($font-sizes, body-large);
  margin-bottom: map-get($spacing, lg);
  color: white;
}

.loading-progress {
  width: 200px;
  height: 4px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: map-get($border-radius, sm);
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, 
    map-get($ancient-colors, primary-amber) 0%, 
    map-get($ancient-colors, gold) 100%);
  transition: width 0.3s ease;
}

.unity-error {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(198, 40, 40, 0.9);
  color: map-get($ancient-colors, ivory);
  z-index: 10;
  text-align: center;
  padding: map-get($spacing, lg);

  .error-icon {
    font-size: 3rem;
    margin-bottom: map-get($spacing, md);
  }

  h3 {
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-medium);
    margin-bottom: map-get($spacing, sm);
  }

  p {
    margin-bottom: map-get($spacing, lg);
    line-height: 1.6;
  }
}

.unity-controls {
  display: flex;
  justify-content: center;
  gap: map-get($spacing, md);
  margin-top: map-get($spacing, lg);
  flex-wrap: wrap;

  .control-btn {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);
    padding: map-get($spacing, sm) map-get($spacing, lg);
    font-size: map-get($font-sizes, body-small);

    .btn-icon {
      font-size: map-get($font-sizes, body-medium);
    }

    &:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
  }
}

.experience-info {
  .info-card {
    padding: map-get($spacing, lg);
    height: 100%;
    background: linear-gradient(135deg, 
      map-get($ancient-colors, primary-amber-light) 0%, 
      map-get($ancient-colors, cream) 100%);
  }

  .info-title {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-medium);
    color: map-get($ancient-colors, brown-dark);
    margin-bottom: map-get($spacing, lg);
  }

  .info-content {
    .info-item {
      margin-bottom: map-get($spacing, lg);

      &:last-child {
        margin-bottom: 0;
      }

      h4 {
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, body-medium);
        color: map-get($ancient-colors, primary-amber);
        margin-bottom: map-get($spacing, xs);
      }

      p {
        line-height: 1.6;
        color: map-get($ancient-colors, ink-gray);
        font-size: map-get($font-sizes, body-small);
      }
    }
  }
}

.features-section {
  margin-top: map-get($spacing, 5xl);

  .features-title {
    text-align: center;
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    margin-bottom: map-get($spacing, 3xl);
  }
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: map-get($spacing, lg);

  .feature-card {
    text-align: center;
    padding: map-get($spacing, xl);
    opacity: 0;
    transform: translateY(30px);
    transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
    
    &.animated {
      opacity: 1;
      transform: translateY(0);
    }

    .feature-icon {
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

.fade-in-up {
  opacity: 0;
  transform: translateY(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }
}

// 桌面端显示Unity，隐藏移动端提示
@media (min-width: map-get($breakpoints, lg)) {
  .unity-desktop {
    display: block;
  }
  
  .unity-mobile {
    display: none;
  }
}

// 移动端隐藏Unity，显示提示
@media (max-width: map-get($breakpoints, lg)) {
  .unity-desktop {
    display: none;
  }
  
  .unity-mobile {
    display: block;
  }
  
  .unity-container {
    grid-template-columns: 1fr;
    gap: map-get($spacing, 2xl);
    justify-items: center; // 仅在移动端居中
  }

  .features-grid {
    grid-template-columns: 1fr;
  }

  // 在移动端隐藏装饰边框
  .unity-wrapper .ancient-decoration {
    display: none !important;
  }
  
  // 强制隐藏所有可能的装饰元素
  .ancient-decoration.top-left,
  .ancient-decoration.top-right,
  .ancient-decoration.bottom-left,
  .ancient-decoration.bottom-right {
    display: none !important;
  }
}

// 小屏幕设备优化
@media (max-width: map-get($breakpoints, md)) {
  .unity-mobile {
    .mobile-notice {
      padding: map-get($spacing, 2xl) map-get($spacing, lg);
      
      .notice-icon {
        font-size: 3rem;
      }
      
      .notice-title {
        font-size: map-get($font-sizes, title-medium);
      }
      
      .notice-description {
        font-size: map-get($font-sizes, body-small);
      }
      
      .notice-features {
        .feature-item {
          font-size: map-get($font-sizes, body-small);
          
          .feature-icon {
            font-size: map-get($font-sizes, body-small);
          }
        }
      }
    }
  }
}
</style>
