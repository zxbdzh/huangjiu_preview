<template>
  <section id="products" class="products-section">
    <div class="background-pattern ancient-texture-cloud"></div>
    
    <div class="ancient-container">
      <!-- 区域标题 -->
      <div class="section-header fade-in-up">
        <h2 class="section-title ancient-text-gradient">产品展示</h2>
        <div class="ancient-decoration-divider"></div>
        <p class="section-subtitle">匠心酿造，品质传承</p>
      </div>

      <!-- 产品分类标签 -->
      <div class="product-categories fade-in-up">
        <button 
          v-for="(category, index) in categories" 
          :key="index"
          class="category-btn ancient-btn"
          :class="{ 
            'primary': selectedCategory === category.id,
            'secondary': selectedCategory !== category.id
          }"
          @click="selectCategory(category.id)"
        >
          <span class="category-icon">{{ category.icon }}</span>
          <span>{{ category.name }}</span>
        </button>
      </div>

      <!-- 产品网格 -->
      <div class="products-grid">
        <div 
          v-for="(product, index) in filteredProducts" 
          :key="product.id"
          class="product-card ancient-card fade-in-up"
          :style="{ animationDelay: `${index * 0.1}s` }"
          @click="selectProduct(product)"
        >
          <!-- 产品图片占位符 -->
          <div class="product-image">
            <div class="image-placeholder">
              <div class="placeholder-icon">{{ product.icon }}</div>
              <div class="placeholder-text">{{ product.name }}</div>
            </div>
            <div class="product-badge" v-if="product.isFeatured">
              <span class="badge-text">精选</span>
            </div>
          </div>

          <!-- 产品信息 -->
          <div class="product-info">
            <h3 class="product-name">{{ product.name }}</h3>
            <p class="product-description">{{ product.description }}</p>
            
            <!-- 产品特色 -->
            <div class="product-features">
              <span 
                v-for="(feature, idx) in product.features" 
                :key="idx"
                class="feature-tag"
              >
                {{ feature }}
              </span>
            </div>

            <!-- 价格和年份 -->
            <div class="product-meta">
              <div class="price-info">
                <span class="price">¥{{ product.price }}</span>
                <span class="unit">/瓶</span>
              </div>
              <div class="year-info">
                <span class="year">{{ product.year }}年</span>
              </div>
            </div>

            <!-- 操作按钮 -->
            <div class="product-actions">
              <button 
                class="action-btn ancient-btn primary small"
                @click.stop="viewProductDetail(product)"
              >
                查看详情
              </button>
              <button 
                class="action-btn ancient-btn secondary small"
                @click.stop="addToPurchase(product)"
              >
                加入选购
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 空状态 -->
      <div v-if="filteredProducts.length === 0" class="empty-state">
        <div class="empty-icon">🏺</div>
        <h3>暂无产品</h3>
        <p>该分类下暂无产品，请选择其他分类查看</p>
      </div>
    </div>

    <!-- 产品详情模态框 -->
    <div v-if="selectedProductDetail" class="product-modal-overlay" @click="closeProductDetail">
      <div class="product-modal ancient-card" @click.stop>
        <button class="modal-close ancient-btn" @click="closeProductDetail">
          ✕
        </button>
        
        <div class="modal-content">
          <div class="modal-image">
            <div class="image-placeholder large">
              <div class="placeholder-icon large">{{ selectedProductDetail.icon }}</div>
            </div>
          </div>
          
          <div class="modal-info">
            <h2 class="modal-title">{{ selectedProductDetail.name }}</h2>
            <p class="modal-description">{{ selectedProductDetail.fullDescription }}</p>
            
            <div class="modal-features">
              <h4>产品特色</h4>
              <div class="features-list">
                <div 
                  v-for="(feature, index) in selectedProductDetail.detailedFeatures" 
                  :key="index"
                  class="feature-item"
                >
                  <span class="feature-icon">◆</span>
                  <span class="feature-text">{{ feature }}</span>
                </div>
              </div>
            </div>
            
            <div class="modal-specs">
              <h4>产品规格</h4>
              <div class="specs-grid">
                <div class="spec-item">
                  <span class="spec-label">酒精度：</span>
                  <span class="spec-value">{{ selectedProductDetail.alcohol }}°</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">容量：</span>
                  <span class="spec-value">{{ selectedProductDetail.volume }}ml</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">年份：</span>
                  <span class="spec-value">{{ selectedProductDetail.year }}年</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">产地：</span>
                  <span class="spec-value">{{ selectedProductDetail.origin }}</span>
                </div>
              </div>
            </div>
            
            <div class="modal-actions">
              <div class="modal-price">
                <span class="price-large">¥{{ selectedProductDetail.price }}</span>
                <span class="price-unit">/瓶</span>
              </div>
              <button 
                class="modal-btn ancient-btn primary large"
                @click="addToPurchase(selectedProductDetail)"
              >
                加入选购
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

interface ProductCategory {
  id: string
  name: string
  icon: string
}

interface Product {
  id: string
  name: string
  description: string
  fullDescription: string
  icon: string
  price: number
  year: number
  alcohol: number
  volume: number
  origin: string
  category: string
  features: string[]
  detailedFeatures: string[]
  isFeatured: boolean
}

const selectedCategory = ref('all')
const selectedProductDetail = ref<Product | null>(null)

const categories = ref<ProductCategory[]>([
  { id: 'all', name: '全部产品', icon: '🏺' },
  { id: 'classic', name: '经典系列', icon: '🍶' },
  { id: 'premium', name: '珍品系列', icon: '👑' },
  { id: 'special', name: '特色系列', icon: '🎯' }
])

const products = ref<Product[]>([
  {
    id: 'huangjiu-001',
    name: '古法花雕',
    description: '传统工艺酿造，花香浓郁',
    fullDescription: '采用古法花雕工艺，选用优质糯米和鉴湖水，经过18道工序精心酿制。酒体呈琥珀色，花香浓郁，口感醇厚，回味悠长。适合宴请和节日饮用。',
    icon: '🏺',
    price: 168,
    year: 2020,
    alcohol: 15,
    volume: 500,
    origin: '绍兴',
    category: 'classic',
    features: ['花香型', '15°', '500ml'],
    detailedFeatures: ['传统花雕工艺', '18道酿造工序', '陈酿3年', '花香浓郁'],
    isFeatured: true
  },
  {
    id: 'huangjiu-002',
    name: '女儿红',
    description: '女儿出生时酿造，出嫁时开启',
    fullDescription: '遵循古时习俗，女儿出生时酿造，深藏地窖18年，待女儿出嫁时开启。酒色红润，甜香适口，寓意美好，是珍贵的文化传承。',
    icon: '🌸',
    price: 388,
    year: 2005,
    alcohol: 16,
    volume: 750,
    origin: '绍兴',
    category: 'premium',
    features: ['甜香型', '16°', '750ml'],
    detailedFeatures: ['18年陈酿', '地窖深藏', '寓意美好', '珍贵文化'],
    isFeatured: true
  },
  {
    id: 'huangjiu-003',
    name: '状元红',
    description: '金榜题名时饮用，寓意美好',
    fullDescription: '状元红是古代科举高中的庆功酒，选用上等原料精心酿造。酒质醇厚，色泽金黄，口感圆润，是庆祝重要时刻的上佳选择。',
    icon: '🏆',
    price: 268,
    year: 2018,
    alcohol: 14,
    volume: 500,
    origin: '绍兴',
    category: 'classic',
    features: ['醇香型', '14°', '500ml'],
    detailedFeatures: ['传统工艺', '金榜题名寓意', '口感圆润', '色泽金黄'],
    isFeatured: false
  },
  {
    id: 'huangjiu-004',
    name: '竹叶青',
    description: '竹叶清香，口感独特',
    fullDescription: '在传统黄酒基础上加入新鲜竹叶精华，具有独特的清香味道。酒色淡雅，清香怡人，口感清爽，是夏日饮品的理想选择。',
    icon: '🎋',
    price: 198,
    year: 2021,
    alcohol: 12,
    volume: 500,
    origin: '绍兴',
    category: 'special',
    features: ['清香型', '12°', '500ml'],
    detailedFeatures: ['竹叶精华', '独特清香', '口感清爽', '夏日佳品'],
    isFeatured: false
  },
  {
    id: 'huangjiu-005',
    name: '二十年陈酿',
    description: '二十年珍藏，品质卓越',
    fullDescription: '精选优质基酒，在传统陶坛中陈酿20年。酒质醇厚，香味复杂，回味悠长，是黄酒收藏家和品鉴家的珍品。',
    icon: '👑',
    price: 888,
    year: 2003,
    alcohol: 18,
    volume: 1000,
    origin: '绍兴',
    category: 'premium',
    features: ['陈香型', '18°', '1L'],
    detailedFeatures: ['20年陈酿', '传统陶坛', '品质卓越', '收藏珍品'],
    isFeatured: true
  },
  {
    id: 'huangjiu-006',
    name: '糯米酒',
    description: '纯糯米酿造，口感甜润',
    fullDescription: '选用优质糯米，采用传统工艺精心酿造。酒体清亮，口感甜润，糯米香味浓郁，适合初次品尝黄酒的朋友。',
    icon: '🌾',
    price: 128,
    year: 2022,
    alcohol: 10,
    volume: 500,
    origin: '绍兴',
    category: 'special',
    features: ['甜润型', '10°', '500ml'],
    detailedFeatures: ['纯糯米', '口感甜润', '入门佳品', '香味浓郁'],
    isFeatured: false
  }
])

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'all') {
    return products.value
  }
  return products.value.filter(product => product.category === selectedCategory.value)
})

const selectCategory = (categoryId: string) => {
  selectedCategory.value = categoryId
}

const selectProduct = (product: Product) => {
  viewProductDetail(product)
}

const viewProductDetail = (product: Product) => {
  selectedProductDetail.value = product
}

const closeProductDetail = () => {
  selectedProductDetail.value = null
}

const addToPurchase = (product: Product) => {
  // 这里可以添加到购物车的逻辑
  console.log('添加到选购:', product.name)
  // 可以显示一个提示或者跳转到购买页面
}

onMounted(() => {
  // 添加页面动画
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

.products-section {
  position: relative;
  padding: map-get($spacing, 3xl) 0;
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

.product-categories {
  display: flex;
  justify-content: center;
  gap: map-get($spacing, lg);
  margin-bottom: map-get($spacing, 4xl);
  flex-wrap: wrap;
  opacity: 0;
  transform: translateY(30px);
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }

  .category-btn {
    display: flex;
    align-items: center;
    gap: map-get($spacing, sm);
    padding: map-get($spacing, sm) map-get($spacing, lg);

    .category-icon {
      font-size: map-get($font-sizes, body-large);
    }
  }
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: map-get($spacing, 2xl);
  margin-bottom: map-get($spacing, 4xl);
}

.product-card {
  cursor: pointer;
  transition: all map-get($duration, normal) map-get($easing, ease-ancient);
  overflow: hidden;
  opacity: 0;
  transform: translateY(30px);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }

  &:hover {
    transform: translateY(-8px);
    box-shadow: map-get($shadows, deep);
  }

  .product-image {
    position: relative;
    height: 200px;
    background: linear-gradient(135deg, 
      map-get($ancient-colors, primary-amber-light) 0%, 
      map-get($ancient-colors, primary-amber) 100%);
    border-radius: map-get($border-radius, lg) map-get($border-radius, lg) 0 0;
    overflow: hidden;

    .image-placeholder {
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: map-get($ancient-colors, ivory);

      .placeholder-icon {
        font-size: 3rem;
        margin-bottom: map-get($spacing, sm);
      }

      .placeholder-text {
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, body-medium);
        text-align: center;
      }
    }

    .product-badge {
      position: absolute;
      top: map-get($spacing, sm);
      right: map-get($spacing, sm);
      background: map-get($ancient-colors, vermilion);
      color: map-get($ancient-colors, ivory);
      padding: map-get($spacing, xs) map-get($spacing, sm);
      border-radius: map-get($border-radius, full);
      font-size: map-get($font-sizes, caption);
      font-weight: bold;
    }
  }

  .product-info {
    padding: map-get($spacing, lg);

    .product-name {
      font-family: $font-family-title;
      font-size: map-get($font-sizes, title-medium);
      color: map-get($ancient-colors, brown-dark);
      margin-bottom: map-get($spacing, sm);
    }

    .product-description {
      color: map-get($ancient-colors, ink-gray);
      font-size: map-get($font-sizes, body-small);
      line-height: 1.6;
      margin-bottom: map-get($spacing, md);
    }

    .product-features {
      display: flex;
      gap: map-get($spacing, xs);
      margin-bottom: map-get($spacing, md);
      flex-wrap: wrap;

      .feature-tag {
        background: rgba(212, 175, 55, 0.1);
        color: map-get($ancient-colors, primary-amber);
        padding: map-get($spacing, xs) map-get($spacing, sm);
        border-radius: map-get($border-radius, full);
        font-size: map-get($font-sizes, caption);
        border: 1px solid rgba(212, 175, 55, 0.3);
      }
    }

    .product-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: map-get($spacing, lg);

      .price-info {
        .price {
          font-family: $font-family-ancient;
          font-size: map-get($font-sizes, title-medium);
          color: map-get($ancient-colors, vermilion);
          font-weight: bold;
        }

        .unit {
          font-size: map-get($font-sizes, body-small);
          color: map-get($ancient-colors, ink-gray);
        }
      }

      .year-info {
        .year {
          font-family: $font-family-decoration;
          font-size: map-get($font-sizes, body-small);
          color: map-get($ancient-colors, primary-amber);
          background: rgba(212, 175, 55, 0.1);
          padding: map-get($spacing, xs) map-get($spacing, sm);
          border-radius: map-get($border-radius, sm);
        }
      }
    }

    .product-actions {
      display: flex;
      gap: map-get($spacing, sm);

      .action-btn {
        flex: 1;
        font-size: map-get($font-sizes, body-small);
        padding: map-get($spacing, xs) map-get($spacing, sm);
      }
    }
  }
}

.empty-state {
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
  }
}

.product-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(26, 26, 26, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: map-get($spacing, lg);
}

.product-modal {
  position: relative;
  max-width: 800px;
  max-height: 90vh;
  overflow-y: auto;
  background: map-get($ancient-colors, ivory) !important;
  border: 2px solid map-get($ancient-colors, primary-amber);
  box-shadow: map-get($shadows, deep);
  color: map-get($ancient-colors, ink-black) !important; // 确保文字清晰
  
  // 强制覆盖ancient-card的任何透明或背景问题
  &::before {
    background: linear-gradient(90deg, 
      map-get($ancient-colors, primary-amber) 0%, 
      map-get($ancient-colors, gold) 50%, 
      map-get($ancient-colors, primary-amber) 100%) !important;
  }

  .modal-close {
    position: absolute;
    top: map-get($spacing, md);
    right: map-get($spacing, md);
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: map-get($font-sizes, body-large);
    z-index: 10;
  }
}

.modal-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: map-get($spacing, 2xl);
  padding: map-get($spacing, 2xl);

  @media (max-width: map-get($breakpoints, lg)) {
    grid-template-columns: 1fr;
  }
}

.modal-image {
  .image-placeholder {
    height: 300px;
    border-radius: map-get($border-radius, lg);

    &.large .placeholder-icon {
      font-size: 4rem;
    }
  }
}

.modal-info {
  .modal-title {
    font-family: $font-family-title;
    font-size: map-get($font-sizes, title-large);
    color: map-get($ancient-colors, brown-dark);
    margin-bottom: map-get($spacing, lg);
  }

  .modal-description {
    line-height: 1.6;
    color: map-get($ancient-colors, ink-gray);
    margin-bottom: map-get($spacing, lg);
  }

  .modal-features,
  .modal-specs {
    margin-bottom: map-get($spacing, lg);

    h4 {
      font-family: $font-family-ancient;
      font-size: map-get($font-sizes, title-medium);
      color: map-get($ancient-colors, primary-amber);
      margin-bottom: map-get($spacing, md);
    }

    .features-list {
      .feature-item {
        display: flex;
        align-items: center;
        gap: map-get($spacing, sm);
        margin-bottom: map-get($spacing, sm);

        .feature-icon {
          color: map-get($ancient-colors, primary-amber);
          font-size: map-get($font-sizes, body-small);
        }

        .feature-text {
          line-height: 1.6;
          color: map-get($ancient-colors, ink-gray);
        }
      }
    }

    .specs-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: map-get($spacing, sm);

      .spec-item {
        display: flex;
        justify-content: space-between;
        padding: map-get($spacing, sm);
        background: rgba(212, 175, 55, 0.05);
        border-radius: map-get($border-radius, sm);

        .spec-label {
          color: map-get($ancient-colors, ink-gray);
          font-size: map-get($font-sizes, body-small);
        }

        .spec-value {
          font-family: $font-family-ancient;
          color: map-get($ancient-colors, primary-amber);
          font-weight: bold;
        }
      }
    }
  }

  .modal-actions {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: map-get($spacing, lg);
    margin-top: map-get($spacing, lg);

    .modal-price {
      display: flex;
      align-items: baseline;
      gap: map-get($spacing, xs);

      .price-large {
        font-family: $font-family-ancient;
        font-size: map-get($font-sizes, title-large);
        color: map-get($ancient-colors, vermilion);
        font-weight: bold;
      }

      .price-unit {
        font-size: map-get($font-sizes, body-small);
        color: map-get($ancient-colors, ink-gray);
      }
    }

    .modal-btn {
      flex: 1;
    }
  }
}

.fade-in-up {
  transition: all map-get($duration, slower) map-get($easing, ease-out-cubic);
  
  &.animated {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: map-get($breakpoints, md)) {
  .products-grid {
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: map-get($spacing, lg);
  }

  .modal-content {
    padding: map-get($spacing, lg);
  }
}
</style>
