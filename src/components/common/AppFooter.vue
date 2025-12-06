<template>
  <footer class="app-footer">
    <div class="background-pattern ancient-texture-cloud"></div>
    
    <div class="ancient-container">
      <!-- 主要内容区域 -->
      <div class="footer-content">
        <!-- 公司信息 -->
        <div class="footer-section company-info fade-in-up">
          <div class="section-header">
            <h3 class="section-title ancient-text-gradient">黄酒世家</h3>
            <div class="ancient-decoration-divider"></div>
          </div>
          
          <div class="company-description">
            <p>传承千年酿造技艺，弘扬中华酒文化</p>
            <p>精选优质原料，匠心酿造每一滴佳酿</p>
          </div>
          
          <div class="contact-info">
            <div class="contact-item">
              <span class="contact-icon">📍</span>
              <span>浙江省绍兴市黄酒小镇</span>
            </div>
            <div class="contact-item">
              <span class="contact-icon">📞</span>
              <span>400-888-9999</span>
            </div>
            <div class="contact-item">
              <span class="contact-icon">✉️</span>
              <span>service@huangjiu.com</span>
            </div>
          </div>
        </div>

        <!-- 快速链接 -->
        <div class="footer-section quick-links fade-in-up">
          <div class="section-header">
            <h3 class="section-title ancient-text-gradient">快速导航</h3>
            <div class="ancient-decoration-divider"></div>
          </div>
          
          <div class="links-grid">
            <div class="link-group">
              <h4 class="group-title">产品系列</h4>
              <ul class="link-list">
                <li><a href="#products" class="ancient-link">花雕系列</a></li>
                <li><a href="#products" class="ancient-link">女儿红系列</a></li>
                <li><a href="#products" class="ancient-link">古法酿造</a></li>
                <li><a href="#products" class="ancient-link">珍藏限量</a></li>
              </ul>
            </div>
            
            <div class="link-group">
              <h4 class="group-title">服务支持</h4>
              <ul class="link-list">
                <li><a href="#" class="ancient-link">购买指南</a></li>
                <li><a href="#" class="ancient-link">配送说明</a></li>
                <li><a href="#" class="ancient-link">退换政策</a></li>
                <li><a href="#" class="ancient-link">防伪查询</a></li>
              </ul>
            </div>
          </div>
        </div>

        <!-- 文化传承 -->
        <div class="footer-section cultural-heritage fade-in-up">
          <div class="section-header">
            <h3 class="section-title ancient-text-gradient">文化传承</h3>
            <div class="ancient-decoration-divider"></div>
          </div>
          
          <div class="heritage-content">
            <div class="heritage-item">
              <div class="heritage-icon">🏺</div>
              <h4>千年历史</h4>
              <p>始于春秋，盛于唐宋</p>
            </div>
            
            <div class="heritage-item">
              <div class="heritage-icon">🌾</div>
              <h4>古法工艺</h4>
              <p>传承古法，匠心酿造</p>
            </div>
            
            <div class="heritage-item">
              <div class="heritage-icon">🎭</div>
              <h4>酒文化</h4>
              <p>诗酒人生，雅韵流传</p>
            </div>
          </div>
        </div>

        <!-- 关注我们 -->
        <div class="footer-section follow-us fade-in-up">
          <div class="section-header">
            <h3 class="section-title ancient-text-gradient">关注我们</h3>
            <div class="ancient-decoration-divider"></div>
          </div>
          
          <div class="social-media">
            <div class="social-item">
              <div class="social-icon ancient-card">📱</div>
              <span>微信公众号</span>
            </div>
            <div class="social-item">
              <div class="social-icon ancient-card">🎥</div>
              <span>抖音官方</span>
            </div>
            <div class="social-item">
              <div class="social-icon ancient-card">🛒</div>
              <span>天猫旗舰店</span>
            </div>
            <div class="social-item">
              <div class="social-icon ancient-card">📷</div>
              <span>小红书</span>
            </div>
          </div>
          
          <div class="newsletter">
            <h4>订阅资讯</h4>
            <p>获取最新产品信息和优惠活动</p>
            <div class="newsletter-form">
              <input 
                type="email" 
                placeholder="请输入您的邮箱" 
                class="ancient-input"
                v-model="email"
              />
              <button class="ancient-btn primary" @click="subscribeNewsletter">
                订阅
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 底部信息 -->
      <div class="footer-bottom">
        <div class="bottom-content">
          <div class="copyright">
            <p>&copy; 2024 黄酒世家. 保留所有权利.</p>
            <p>传承千年文化，酿造传世佳酿</p>
          </div>
          
          <div class="legal-links">
            <a href="#" class="ancient-link">隐私政策</a>
            <span class="separator">|</span>
            <a href="#" class="ancient-link">使用条款</a>
            <span class="separator">|</span>
            <a href="#" class="ancient-link">网站地图</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const email = ref('')

const subscribeNewsletter = () => {
  if (email.value) {
    console.log('订阅邮箱:', email.value)
    // 这里可以添加订阅逻辑
    email.value = ''
  }
}

onMounted(() => {
  setTimeout(() => {
    document.querySelectorAll('.fade-in-up').forEach((el, index) => {
      setTimeout(() => {
        el.classList.add('animated')
      }, index * 100)
    })
  }, 100)
})
</script>

<style scoped lang="scss">
@import '@/assets/styles/variables.scss';

.app-footer {
  position: relative;
  background: linear-gradient(135deg, 
    map-get($ancient-colors, ink-gray) 0%, 
    map-get($ancient-colors, ink-black) 50%, 
    map-get($ancient-colors, ink-gray) 100%);
  color: map-get($ancient-colors, ivory);
  overflow: hidden;

  .ancient-container {
    position: relative;
    z-index: 2;
  }
}

.footer-content {
  margin-top: 100px;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  gap: map-get($spacing, 3xl);
  padding: map-get($spacing, 4xl) 0;

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr 1fr;
    gap: map-get($spacing, 2xl);
  }

  @media (max-width: map-get($breakpoints, md)) {
    grid-template-columns: 1fr;
    gap: map-get($spacing, xl);
  }
}

.footer-section {
  .section-header {
    margin-bottom: map-get($spacing, lg);

    .section-title {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, title-medium);
      margin-bottom: map-get($spacing, sm);
    }
  }

  opacity: 0;
  transform: translateY(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }
}

.company-info {
  .company-description {
    margin-bottom: map-get($spacing, lg);
    line-height: 1.6;

    p {
      margin-bottom: map-get($spacing, sm);
      font-family: $font-family-ancient;
      font-size: map-get($font-sizes, body-medium);
      color: rgba(255, 255, 255, 0.9);
    }
  }

  .contact-info {
    .contact-item {
      display: flex;
      align-items: center;
      gap: map-get($spacing, sm);
      margin-bottom: map-get($spacing, md);
      font-size: map-get($font-sizes, body-small);

      .contact-icon {
        font-size: map-get($font-sizes, body-medium);
        opacity: 0.8;
      }
    }
  }
}

.quick-links {
  .links-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: map-get($spacing, lg);
  }

  .link-group {
    .group-title {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, primary-amber);
      margin-bottom: map-get($spacing, md);
    }

    .link-list {
      list-style: none;
      padding: 0;

      li {
        margin-bottom: map-get($spacing, sm);
      }

      .ancient-link {
        color: rgba(255, 255, 255, 0.8);
        text-decoration: none;
        font-size: map-get($font-sizes, body-small);
        transition: color map-get($duration, normal) map-get($easing, ease-ancient);

        &:hover {
          color: map-get($ancient-colors, primary-amber);
        }
      }
    }
  }
}

.cultural-heritage {
  .heritage-content {
    display: grid;
    gap: map-get($spacing, lg);
  }

  .heritage-item {
    text-align: center;
    padding: map-get($spacing, md);

    .heritage-icon {
      font-size: 2rem;
      margin-bottom: map-get($spacing, sm);
      display: block;
    }

    h4 {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, primary-amber);
      margin-bottom: map-get($spacing, xs);
    }

    p {
      font-size: map-get($font-sizes, body-small);
      color: rgba(255, 255, 255, 0.8);
      line-height: 1.4;
    }
  }
}

.follow-us {
  .social-media {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: map-get($spacing, md);
    margin-bottom: map-get($spacing, lg);

    .social-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: map-get($spacing, md);
      border-radius: map-get($border-radius, md);
      transition: all map-get($duration, normal) map-get($easing, ease-ancient);

      &:hover {
        background: rgba(212, 175, 55, 0.1);
        transform: translateY(-2px);
      }

      .social-icon {
        width: 40px;
        height: 40px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: map-get($font-sizes, body-medium);
        margin-bottom: map-get($spacing, sm);
        background: rgba(212, 175, 55, 0.2);
        border: 1px solid rgba(212, 175, 55, 0.3);
      }

      span {
        font-size: map-get($font-sizes, body-small);
        color: rgba(255, 255, 255, 0.9);
      }
    }
  }

  .newsletter {
    h4 {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, primary-amber);
      margin-bottom: map-get($spacing, sm);
    }

    p {
      font-size: map-get($font-sizes, body-small);
      color: rgba(255, 255, 255, 0.8);
      margin-bottom: map-get($spacing, md);
      line-height: 1.4;
    }

    .newsletter-form {
      display: flex;
      gap: map-get($spacing, sm);

      .ancient-input {
        flex: 1;
        padding: map-get($spacing, sm) map-get($spacing, md);
        border: 1px solid rgba(212, 175, 55, 0.3);
        border-radius: map-get($border-radius, md);
        background: rgba(255, 255, 255, 0.1);
        color: map-get($ancient-colors, ivory);
        font-size: map-get($font-sizes, body-small);
        transition: all map-get($duration, normal) map-get($easing, ease-ancient);

        &::placeholder {
          color: rgba(255, 255, 255, 0.5);
        }

        &:focus {
          outline: none;
          border-color: map-get($ancient-colors, primary-amber);
          background: rgba(255, 255, 255, 0.15);
        }
      }

      .ancient-btn {
        padding: map-get($spacing, sm) map-get($spacing, lg);
        font-size: map-get($font-sizes, body-small);
      }
    }
  }
}

.footer-bottom {
  border-top: 1px solid rgba(212, 175, 55, 0.2);
  padding: map-get($spacing, lg) 0 map-get($spacing, 3xl) 0;

  .bottom-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: map-get($spacing, md);

    @media (max-width: map-get($breakpoints, md)) {
      flex-direction: column;
      text-align: center;
    }
  }

  .copyright {
    p {
      margin: 0;
      font-size: map-get($font-sizes, body-small);
      color: rgba(255, 255, 255, 0.7);
      line-height: 1.4;
    }
  }

  .legal-links {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);

    @media (max-width: map-get($breakpoints, md)) {
      flex-wrap: wrap;
      justify-content: center;
    }

    .ancient-link {
      color: rgba(255, 255, 255, 0.7);
      text-decoration: none;
      font-size: map-get($font-sizes, body-small);
      transition: color map-get($duration, normal) map-get($easing, ease-ancient);

      &:hover {
        color: map-get($ancient-colors, primary-amber);
      }
    }

    .separator {
      color: rgba(255, 255, 255, 0.4);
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
</style>
