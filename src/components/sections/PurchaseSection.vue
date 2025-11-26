<template>
  <section id="purchase" class="purchase-section">
    <div class="background-pattern ancient-texture-cloud"></div>
    
    <div class="ancient-container">
      <!-- 区域标题 -->
      <div class="section-header fade-in-up">
        <h2 class="section-title ancient-text-gradient">选购专区</h2>
        <div class="ancient-decoration-divider"></div>
        <p class="section-subtitle">精选佳酿，尊享品质</p>
      </div>

      <!-- 购物车概览 -->
      <div class="cart-overview ancient-card fade-in-up" v-if="cartItems.length > 0">
        <div class="cart-header">
          <h3 class="cart-title">
            <span class="cart-icon">🛒</span>
            我的选购物车
          </h3>
          <div class="cart-summary">
            <span class="item-count">{{ cartItems.length }} 件商品</span>
            <span class="total-price">总计：¥{{ totalPrice }}</span>
          </div>
        </div>
        
        <div class="cart-items">
          <div 
            v-for="(item, index) in cartItems" 
            :key="item.id"
            class="cart-item"
          >
            <div class="item-image">
              <div class="image-placeholder">
                <span>{{ item.icon }}</span>
              </div>
            </div>
            
            <div class="item-info">
              <h4 class="item-name">{{ item.name }}</h4>
              <p class="item-specs">{{ item.year }}年 · {{ item.volume }}ml</p>
            </div>
            
            <div class="item-quantity">
              <button 
                class="quantity-btn ancient-btn secondary small"
                @click="decreaseQuantity(index)"
              >
                -
              </button>
              <span class="quantity-value">{{ item.quantity }}</span>
              <button 
                class="quantity-btn ancient-btn secondary small"
                @click="increaseQuantity(index)"
              >
                +
              </button>
            </div>
            
            <div class="item-price">
              <span class="price">¥{{ item.price * item.quantity }}</span>
              <button 
                class="remove-btn ancient-btn secondary small"
                @click="removeFromCart(index)"
              >
                移除
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 选酒工具 -->
      <div class="selection-tools fade-in-up">
        <div class="tool-card ancient-card">
          <h3 class="tool-title">
            <span class="tool-icon">🎯</span>
            智能选酒推荐
          </h3>
          
          <div class="selection-filters">
            <div class="filter-group">
              <label class="filter-label">使用场合</label>
              <select v-model="filters.occasion" class="ancient-select">
                <option value="">请选择</option>
                <option value="celebration">庆祝聚会</option>
                <option value="gift">礼品赠送</option>
                <option value="daily">日常饮用</option>
                <option value="collection">收藏品鉴</option>
              </select>
            </div>
            
            <div class="filter-group">
              <label class="filter-label">价格区间</label>
              <select v-model="filters.priceRange" class="ancient-select">
                <option value="">不限价格</option>
                <option value="0-200">¥0-200</option>
                <option value="200-500">¥200-500</option>
                <option value="500-1000">¥500-1000</option>
                <option value="1000+">¥1000以上</option>
              </select>
            </div>
            
            <div class="filter-group">
              <label class="filter-label">酒精度数</label>
              <select v-model="filters.alcohol" class="ancient-select">
                <option value="">不限酒精度</option>
                <option value="low">10°-12° (低度)</option>
                <option value="medium">13°-15° (中度)</option>
                <option value="high">16°-20° (高度)</option>
              </select>
            </div>
          </div>
          
          <button class="recommend-btn ancient-btn primary" @click="getRecommendations">
            获取推荐
          </button>
        </div>

        <!-- 推荐结果 -->
        <div class="recommendations fade-in-up" v-if="recommendations.length > 0">
          <h4 class="recommendations-title">为您推荐</h4>
          <div class="recommendation-grid">
            <div 
              v-for="product in recommendations" 
              :key="product.id"
              class="recommendation-card ancient-card"
            >
              <div class="rec-image">
                <div class="image-placeholder">
                  <span>{{ product.icon }}</span>
                </div>
              </div>
              <div class="rec-info">
                <h5>{{ product.name }}</h5>
                <p class="rec-price">¥{{ product.price }}</p>
                <button 
                  class="add-btn ancient-btn primary small"
                  @click="addToCart(product)"
                >
                  加入选购
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 购买流程说明 -->
      <div class="purchase-process fade-in-up">
        <h3 class="process-title ancient-text-gradient">购买流程</h3>
        <div class="process-steps">
          <div 
            v-for="(step, index) in processSteps" 
            :key="index"
            class="process-step"
          >
            <div class="step-number">{{ index + 1 }}</div>
            <div class="step-content">
              <h4>{{ step.title }}</h4>
              <p>{{ step.description }}</p>
            </div>
            <div class="step-arrow" v-if="index < processSteps.length - 1">→</div>
          </div>
        </div>
      </div>

      <!-- 服务保障 -->
      <div class="service-guarantee fade-in-up">
        <h3 class="guarantee-title ancient-text-gradient">服务保障</h3>
        <div class="guarantee-grid">
          <div 
            v-for="(guarantee, index) in serviceGuarantees" 
            :key="index"
            class="guarantee-item ancient-card"
          >
            <div class="guarantee-icon">{{ guarantee.icon }}</div>
            <h4>{{ guarantee.title }}</h4>
            <p>{{ guarantee.description }}</p>
          </div>
        </div>
      </div>

      <!-- 结算区域 -->
      <div class="checkout-area fade-in-up" v-if="cartItems.length > 0">
        <div class="checkout-card ancient-card">
          <div class="checkout-summary">
            <h3 class="checkout-title">订单摘要</h3>
            
            <div class="summary-item">
              <span class="label">商品总数：</span>
              <span class="value">{{ totalItems }} 件</span>
            </div>
            
            <div class="summary-item">
              <span class="label">商品总价：</span>
              <span class="value">¥{{ totalPrice }}</span>
            </div>
            
            <div class="summary-item discount" v-if="discount > 0">
              <span class="label">优惠金额：</span>
              <span class="value">-¥{{ discount }}</span>
            </div>
            
            <div class="summary-divider"></div>
            
            <div class="summary-item total">
              <span class="label">实付金额：</span>
              <span class="value">¥{{ finalPrice }}</span>
            </div>
          </div>
          
          <div class="checkout-actions">
            <button class="clear-btn ancient-btn secondary" @click="clearCart">
              清空选购
            </button>
            <button class="checkout-btn ancient-btn primary large" @click="proceedCheckout">
              立即结算
            </button>
          </div>
          
          <div class="checkout-note">
            <p class="note-text">
              💡 提示：此为展示性购买界面，实际购买请联系客服
            </p>
          </div>
        </div>
      </div>

      <!-- 空购物车状态 -->
      <div class="empty-cart fade-in-up" v-else>
        <div class="empty-icon">🛒</div>
        <h3>选购物车为空</h3>
        <p>快去产品展示区挑选您喜爱的黄酒吧！</p>
        <button class="browse-btn ancient-btn primary" @click="scrollToProducts">
          浏览产品
        </button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

interface CartItem {
  id: string
  name: string
  icon: string
  price: number
  year: number
  volume: number
  quantity: number
}

interface FilterOptions {
  occasion: string
  priceRange: string
  alcohol: string
}

interface ProcessStep {
  title: string
  description: string
}

interface ServiceGuarantee {
  icon: string
  title: string
  description: string
}

interface RecommendationProduct {
  id: string
  name: string
  icon: string
  price: number
  year: number
  volume: number
}

const cartItems = ref<CartItem[]>([])
const recommendations = ref<RecommendationProduct[]>([])
const filters = ref<FilterOptions>({
  occasion: '',
  priceRange: '',
  alcohol: ''
})

const processSteps = ref<ProcessStep[]>([
  {
    title: '选择商品',
    description: '浏览产品展示，选择心仪的黄酒产品'
  },
  {
    title: '加入选购',
    description: '将产品添加到选购物车，调整数量'
  },
  {
    title: '确认订单',
    description: '核对商品信息和价格，填写配送信息'
  },
  {
    title: '完成支付',
    description: '选择支付方式，完成订单支付'
  },
  {
    title: '配送收货',
    description: '专业包装，安全配送，签收确认'
  }
])

const serviceGuarantees = ref<ServiceGuarantee[]>([
  {
    icon: '🛡️',
    title: '正品保证',
    description: '所有产品均为正品，支持防伪查询'
  },
  {
    icon: '🚚',
    title: '安全配送',
    description: '专业包装，全程保险，破损包赔'
  },
  {
    icon: '↩️',
    title: '退换保障',
    description: '7天无理由退换，质量问题包退'
  },
  {
    icon: '🎧',
    title: '客服支持',
    description: '24小时在线客服，专业酒类咨询'
  }
])

const totalItems = computed(() => {
  return cartItems.value.reduce((total, item) => total + item.quantity, 0)
})

const totalPrice = computed(() => {
  return cartItems.value.reduce((total, item) => total + (item.price * item.quantity), 0)
})

const discount = computed(() => {
  if (totalPrice.value >= 1000) return 100
  if (totalPrice.value >= 500) return 50
  return 0
})

const finalPrice = computed(() => {
  return Math.max(0, totalPrice.value - discount.value)
})

const increaseQuantity = (index: number) => {
  const item = cartItems.value[index]
  if (item) {
    item.quantity++
  }
}

const decreaseQuantity = (index: number) => {
  const item = cartItems.value[index]
  if (item && item.quantity > 1) {
    item.quantity--
  }
}

const removeFromCart = (index: number) => {
  cartItems.value.splice(index, 1)
}

const clearCart = () => {
  cartItems.value = []
}

const addToCart = (product: RecommendationProduct) => {
  const existingItem = cartItems.value.find(item => item.id === product.id)
  
  if (existingItem) {
    existingItem.quantity++
  } else {
    cartItems.value.push({
      id: product.id,
      name: product.name,
      icon: product.icon,
      price: product.price,
      year: product.year,
      volume: product.volume,
      quantity: 1
    })
  }
}

const getRecommendations = () => {
  recommendations.value = [
    {
      id: 'rec-001',
      name: '古法花雕',
      icon: '🏺',
      price: 168,
      year: 2020,
      volume: 500
    },
    {
      id: 'rec-002',
      name: '女儿红',
      icon: '🌸',
      price: 388,
      year: 2005,
      volume: 750
    }
  ]
}

const proceedCheckout = () => {
  console.log('进入结算流程')
}

const scrollToProducts = () => {
  const productsSection = document.querySelector('#products')
  if (productsSection) {
    productsSection.scrollIntoView({ behavior: 'smooth' })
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

.purchase-section {
  position: relative;
  padding: map-get($spacing, 3xl) 0 map-get($spacing, 5xl) 0;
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

.cart-overview {
  margin-bottom: map-get($spacing, 4xl);

  .cart-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: map-get($spacing, lg);
    padding-bottom: map-get($spacing, md);
    border-bottom: 2px solid rgba(212, 175, 55, 0.2);

    .cart-title {
      display: flex;
      align-items: center;
      gap: map-get($spacing, sm);
      font-family: $font-family-title;
      font-size: map-get($font-sizes, title-medium);
      color: map-get($ancient-colors, brown-dark);

      .cart-icon {
        font-size: map-get($font-sizes, body-large);
      }
    }

    .cart-summary {
      text-align: right;

      .item-count {
        display: block;
        font-size: map-get($font-sizes, body-small);
        color: map-get($ancient-colors, ink-gray);
      }

      .total-price {
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, title-medium);
        color: map-get($ancient-colors, vermilion);
        font-weight: bold;
      }
    }
  }
}

.cart-item {
  display: grid;
  grid-template-columns: 80px 1fr 120px 150px;
  gap: map-get($spacing, md);
  align-items: center;
  padding: map-get($spacing, md);
  border-bottom: 1px solid rgba(139, 69, 19, 0.1);

  .item-image {
    .image-placeholder {
      width: 60px;
      height: 60px;
      background: linear-gradient(135deg, 
        map-get($ancient-colors, primary-amber-light) 0%, 
        map-get($ancient-colors, primary-amber) 100%);
      border-radius: map-get($border-radius, md);
      display: flex;
      align-items: center;
      justify-content: center;
      color: map-get($ancient-colors, ivory);
      font-size: map-get($font-sizes, body-large);
    }
  }

  .item-info {
    .item-name {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, brown-dark);
      margin-bottom: map-get($spacing, xs);
    }

    .item-specs {
      font-size: map-get($font-sizes, body-small);
      color: map-get($ancient-colors, ink-gray);
    }
  }

  .item-quantity {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);

    .quantity-btn {
      width: 30px;
      height: 30px;
      padding: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: map-get($font-sizes, body-large);
    }

    .quantity-value {
      font-family: $font-family-ancient;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, brown-dark);
      min-width: 30px;
      text-align: center;
    }
  }

  .item-price {
    text-align: right;
    display: flex;
    flex-direction: column;
    gap: map-get($spacing, sm);

    .price {
      font-family: $font-family-ancient;
      font-size: map-get($font-sizes, body-medium);
      color: map-get($ancient-colors, vermilion);
      font-weight: bold;
    }

    .remove-btn {
      font-size: map-get($font-sizes, caption);
    }
  }
}

.selection-tools {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: map-get($spacing, 3xl);
  margin-bottom: map-get($spacing, 4xl);

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr;
  }
}

.tool-card {
  .tool-title {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-medium);
    color: map-get($ancient-colors, brown-dark);
    margin-bottom: map-get($spacing, lg);

    .tool-icon {
      font-size: map-get($font-sizes, body-large);
    }
  }

  .selection-filters {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: map-get($spacing, lg);
    margin-bottom: map-get($spacing, lg);

    .filter-group {
      .filter-label {
        display: block;
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, body-medium);
        color: map-get($ancient-colors, brown-dark);
        margin-bottom: map-get($spacing, sm);
      }

      .ancient-select {
        width: 100%;
        padding: map-get($spacing, sm) map-get($spacing, md);
        font-family: $font-family-modern;
        font-size: map-get($font-sizes, body-medium);
        border: 2px solid map-get($ancient-colors, primary-amber);
        border-radius: map-get($border-radius, md);
        background: map-get($ancient-colors, ivory);
        color: map-get($ancient-colors, brown-dark);
        transition: all map-get($duration, normal) map-get($easing, ease-ancient);

        &:focus {
          outline: none;
          border-color: map-get($ancient-colors, gold);
          box-shadow: 0 0 10px rgba(212, 175, 55, 0.2);
        }
      }
    }
  }

  .recommend-btn {
    width: 100%;
  }
}

.recommendations {
  margin-top: map-get($spacing, 2xl);

  .recommendations-title {
    font-family: $font-family-ancient;
    font-size: map-get($font-sizes, title-medium);
    color: map-get($ancient-colors, primary-amber);
    margin-bottom: map-get($spacing, lg);
  }

  .recommendation-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: map-get($spacing, lg);
  }

  .recommendation-card {
    text-align: center;
    padding: map-get($spacing, lg);

    .rec-image {
      margin-bottom: map-get($spacing, md);

      .image-placeholder {
        width: 80px;
        height: 80px;
        margin: 0 auto;
        background: linear-gradient(135deg, 
          map-get($ancient-colors, primary-amber-light) 0%, 
          map-get($ancient-colors, primary-amber) 100%);
        border-radius: map-get($border-radius, md);
        display: flex;
        align-items: center;
        justify-content: center;
        color: map-get($ancient-colors, ivory);
        font-size: map-get($font-sizes, title-medium);
      }
    }

    .rec-info {
      h5 {
        font-family: $font-family-title;
        font-size: map-get($font-sizes, body-medium);
        color: map-get($ancient-colors, brown-dark);
        margin-bottom: map-get($spacing, sm);
      }

      .rec-price {
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, body-medium);
        color: map-get($ancient-colors, vermilion);
        font-weight: bold;
        margin-bottom: map-get($spacing, md);
      }

      .add-btn {
        width: 100%;
      }
    }
  }
}

.purchase-process {
  margin-bottom: map-get($spacing, 4xl);

  .process-title {
    text-align: center;
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    margin-bottom: map-get($spacing, 3xl);
  }
}

.process-steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: map-get($spacing, 2xl);

  .process-step {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    position: relative;

    .step-number {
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
      margin-bottom: map-get($spacing, md);
      box-shadow: map-get($shadows, ancient);
    }

    .step-content {
      h4 {
        font-family: $font-family-title;
        font-size: map-get($font-sizes, body-medium);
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
      top: 25px;
      right: -40px;
      font-size: map-get($font-sizes, title-large);
      color: map-get($ancient-colors, primary-amber);
      opacity: 0.6;

      @media (max-width: map-get($breakpoints, md)) {
        display: none;
      }
    }
  }
}

.service-guarantee {
  margin-bottom: map-get($spacing, 4xl);

  .guarantee-title {
    text-align: center;
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    margin-bottom: map-get($spacing, 3xl);
  }

  .guarantee-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: map-get($spacing, lg);
  }

  .guarantee-item {
    text-align: center;
    padding: map-get($spacing, xl);

    .guarantee-icon {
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

.checkout-area {
  margin-bottom: map-get($spacing, 4xl);

  .checkout-card {
    max-width: 500px;
    margin: 0 auto;
  }
}

.checkout-summary {
  .checkout-title {
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-medium);
    color: map-get($ancient-colors, brown-dark);
    margin-bottom: map-get($spacing, lg);
    text-align: center;
  }

  .summary-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: map-get($spacing, md);
    font-size: map-get($font-sizes, body-medium);

    &.discount {
      color: map-get($ancient-colors, vermilion);
    }

    &.total {
      font-family: $font-family-ancient;
      font-size: map-get($font-sizes, title-medium);
      font-weight: bold;
      color: map-get($ancient-colors, vermilion);
      margin-top: map-get($spacing, lg);
    }

    .label {
      color: map-get($ancient-colors, ink-gray);
    }

    .value {
      font-weight: bold;
      color: map-get($ancient-colors, brown-dark);
    }
  }

  .summary-divider {
    height: 2px;
    background: linear-gradient(90deg, 
      transparent 0%, 
      map-get($ancient-colors, primary-amber) 50%, 
      transparent 100%);
    margin: map-get($spacing, lg) 0;
  }
}

.checkout-actions {
  display: flex;
  gap: map-get($spacing, lg);
  margin-top: map-get($spacing, xl);

  .checkout-btn {
    flex: 2;
  }

  .clear-btn {
    flex: 1;
  }
}

.checkout-note {
  margin-top: map-get($spacing, lg);
  padding: map-get($spacing, md);
  background: rgba(212, 175, 55, 0.1);
  border-radius: map-get($border-radius, md);
  text-align: center;

  .note-text {
    font-size: map-get($font-sizes, body-small);
    color: map-get($ancient-colors, ink-gray);
    line-height: 1.6;
  }
}

.empty-cart {
  text-align: center;
  padding: map-get($spacing, 5xl);
  color: map-get($ancient-colors, ink-gray);

  .empty-icon {
    font-size: 4rem;
    margin-bottom: map-get($spacing, lg);
    opacity: 0.5;
  }

  h3 {
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-medium);
    margin-bottom: map-get($spacing, sm);
    color: map-get($ancient-colors, brown-dark);
  }

  p {
    line-height: 1.6;
    margin-bottom: map-get($spacing, lg);
  }

  .browse-btn {
    font-size: map-get($font-sizes, body-medium);
    padding: map-get($spacing, md) map-get($spacing, 2xl);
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

@media (max-width: map-get($breakpoints, md)) {
  .cart-item {
    grid-template-columns: 60px 1fr;
    gap: map-get($spacing, sm);

    .item-quantity,
    .item-price {
      grid-column: 1 / -1;
      margin-top: map-get($spacing, sm);
      justify-self: start;
    }
  }

  .selection-tools,
  .process-steps,
  .guarantee-grid {
    grid-template-columns: 1fr;
  }

  .checkout-actions {
    flex-direction: column;

    .checkout-btn,
    .clear-btn {
      flex: 1;
    }
  }
}
</style>
