<template>
  <section class="products-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">{{ t('products.title') }}</h2>
        <p class="section-subtitle">{{ t('products.subtitle') }}</p>
      </div>

      <div class="filters">
        <div class="filter-group">
          <span class="filter-label">{{ t('products.category') }}:</span>
          <div class="filter-buttons">
            <button
              v-for="cat in categories"
              :key="cat.value"
              :class="['filter-btn', { active: selectedCategory === cat.value }]"
              @click="selectedCategory = cat.value"
            >
              {{ t(`products.${cat.label}`) }}
            </button>
          </div>
        </div>
      </div>

      <div class="products-grid">
        <div
          v-for="product in filteredProducts"
          :key="product.id"
          class="product-card"
        >
          <div class="product-image">
            <img :src="product.image" :alt="locale === 'zh' ? product.name : product.nameEn" />
            <div class="product-overlay">
              <button class="overlay-btn" @click="$emit('view-details', product)">
                {{ t('products.details') }}
              </button>
            </div>
          </div>

          <div class="product-content">
            <div class="product-category">
              {{ t(`products.${product.category}`) }}
            </div>
            <h3 class="product-name">
              {{ locale === 'zh' ? product.name : product.nameEn }}
            </h3>
            <p class="product-description">
              {{ locale === 'zh' ? product.description : product.descriptionEn }}
            </p>

            <div class="product-features">
              <span
                v-for="(feature, index) in product.features"
                :key="index"
                class="feature-tag"
              >
                {{ feature }}
              </span>
            </div>

            <div class="product-footer">
              <div class="product-price">
                <span class="price-label">{{ t('products.price') }}:</span>
                <span class="price-value">${{ product.price }}</span>
              </div>
              <div class="product-moq">
                <span class="moq-label">{{ t('products.moq') }}:</span>
                <span class="moq-value">{{ product.moq }} {{ locale === 'zh' ? '件' : 'pcs' }}</span>
              </div>
            </div>

            <button class="inquiry-btn">
              {{ t('products.inquiry') }}
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"/>
              </svg>
            </button>
          </div>
        </div>
      </div>

      <div v-if="filteredProducts.length === 0" class="empty-state">
        <p>{{ t('common.no_data') }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

const props = defineProps({
  products: {
    type: Array,
    default: () => []
  }
})

defineEmits(['view-details'])

const selectedCategory = ref('all')

const categories = [
  { value: 'all', label: 'all' },
  { value: 'electronics', label: 'electronics' },
  { value: 'clothing', label: 'clothing' },
  { value: 'home', label: 'home' },
  { value: 'machinery', label: 'machinery' }
]

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'all') {
    return props.products
  }
  return props.products.filter(p => p.category === selectedCategory.value)
})
</script>

<style scoped>
.products-section {
  padding: 80px 0;
  background: var(--bg-secondary);
}

.section-header {
  text-align: center;
  margin-bottom: 48px;
}

.section-title {
  font-size: 40px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 12px;
}

.section-subtitle {
  font-size: 18px;
  color: var(--text-secondary);
}

.filters {
  margin-bottom: 40px;
}

.filter-group {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
}

.filter-label {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-secondary);
}

.filter-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 8px 20px;
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: var(--transition);
}

.filter-btn:hover {
  border-color: var(--primary-color);
  color: var(--primary-color);
}

.filter-btn.active {
  background: var(--primary-color);
  border-color: var(--primary-color);
  color: white;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 32px;
}

.product-card {
  background: white;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  transition: var(--transition);
}

.product-card:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-4px);
}

.product-image {
  position: relative;
  height: 240px;
  overflow: hidden;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.product-card:hover .product-image img {
  transform: scale(1.05);
}

.product-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: var(--transition);
}

.product-card:hover .product-overlay {
  opacity: 1;
}

.overlay-btn {
  padding: 12px 24px;
  background: white;
  border: none;
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  cursor: pointer;
  transition: var(--transition);
}

.overlay-btn:hover {
  background: var(--primary-color);
  color: white;
}

.product-content {
  padding: 24px;
}

.product-category {
  display: inline-block;
  padding: 4px 12px;
  background: var(--bg-secondary);
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
  color: var(--primary-color);
  margin-bottom: 12px;
}

.product-name {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 8px;
}

.product-description {
  font-size: 14px;
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: 16px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.product-features {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 20px;
}

.feature-tag {
  padding: 4px 10px;
  background: var(--bg-tertiary);
  border-radius: 4px;
  font-size: 12px;
  color: var(--text-secondary);
}

.product-footer {
  display: flex;
  justify-content: space-between;
  padding: 16px 0;
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
  margin-bottom: 16px;
}

.product-price,
.product-moq {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.price-label,
.moq-label {
  font-size: 12px;
  color: var(--text-secondary);
}

.price-value {
  font-size: 20px;
  font-weight: 700;
  color: var(--primary-color);
}

.moq-value {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
}

.inquiry-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px;
  background: var(--primary-color);
  border: none;
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 600;
  color: white;
  cursor: pointer;
  transition: var(--transition);
}

.inquiry-btn:hover {
  background: var(--primary-dark);
}

.empty-state {
  text-align: center;
  padding: 60px 0;
  color: var(--text-secondary);
}

@media (max-width: 768px) {
  .products-section {
    padding: 48px 0;
  }

  .section-title {
    font-size: 32px;
  }

  .products-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .filter-group {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
