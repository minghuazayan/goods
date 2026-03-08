<template>
  <div id="app" :class="{ 'lang-zh': locale === 'zh', 'lang-en': locale === 'en' }">
    <header class="header">
      <div class="container">
        <div class="header-content">
          <div class="logo">
            <span class="logo-icon">◆</span>
            <span class="logo-text">GlobalTrade</span>
          </div>

          <nav class="nav">
            <a
              v-for="item in navItems"
              :key="item.key"
              :class="['nav-item', { active: currentView === item.key }]"
              @click="currentView = item.key"
            >
              {{ t(`nav.${item.key}`) }}
            </a>
          </nav>

          <div class="header-actions">
            <LanguageSwitcher />
            <button class="admin-btn" @click="showAdmin = !showAdmin">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="3"/>
                <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </header>

    <main class="main">
      <HeroSection v-if="currentView === 'home'" />
      <ProductsSection
        v-if="currentView === 'products'"
        :products="products"
        @view-details="viewProductDetails"
      />
      <AboutSection v-if="currentView === 'about'" />
      <ContactSection v-if="currentView === 'contact'" />

      <ProductAdmin
        v-if="showAdmin"
        :products="products"
        @add="addProduct"
        @update="updateProduct"
        @delete="deleteProduct"
        @close="showAdmin = false"
      />
    </main>

    <footer class="footer">
      <div class="container">
        <p>&copy; 2024 GlobalTrade. {{ locale === 'zh' ? '保留所有权利' : 'All rights reserved.' }}</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import HeroSection from './components/HeroSection.vue'
import ProductsSection from './components/ProductsSection.vue'
import AboutSection from './components/AboutSection.vue'
import ContactSection from './components/ContactSection.vue'
import ProductAdmin from './components/ProductAdmin.vue'

const { t, locale } = useI18n()

const currentView = ref('home')
const showAdmin = ref(false)

const navItems = [
  { key: 'home' },
  { key: 'products' },
  { key: 'about' },
  { key: 'contact' }
]

// 商品数据
const products = ref([
  {
    id: 1,
    name: '智能手表',
    nameEn: 'Smart Watch',
    description: '多功能智能手表，支持心率监测、运动追踪',
    descriptionEn: 'Multi-functional smart watch with heart rate monitoring and fitness tracking',
    category: 'electronics',
    price: 29.99,
    moq: 100,
    image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400',
    features: ['心率监测', '防水设计', '长续航']
  },
  {
    id: 2,
    name: '纯棉T恤',
    nameEn: 'Cotton T-Shirt',
    description: '100%纯棉面料，舒适透气，多色可选',
    descriptionEn: '100% cotton fabric, comfortable and breathable, multiple colors available',
    category: 'clothing',
    price: 5.99,
    moq: 500,
    image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400',
    features: ['纯棉面料', '透气舒适', '环保染料']
  },
  {
    id: 3,
    name: '北欧风格台灯',
    nameEn: 'Nordic Table Lamp',
    description: '简约北欧设计，LED光源，护眼台灯',
    descriptionEn: 'Minimalist Nordic design, LED light source, eye-caring table lamp',
    category: 'home',
    price: 15.99,
    moq: 200,
    image: 'https://images.unsplash.com/photo-1507473885765-e6ed057f782c?w=400',
    features: ['LED节能', '护眼设计', '可调光']
  },
  {
    id: 4,
    name: '数控机床',
    nameEn: 'CNC Machine',
    description: '高精度数控机床，适用于精密零件加工',
    descriptionEn: 'High precision CNC machine for precision parts manufacturing',
    category: 'machinery',
    price: 15000,
    moq: 1,
    image: 'https://images.unsplash.com/photo-1565193566173-7a0ee3dbe261?w=400',
    features: ['高精度', '自动化', '稳定性强']
  }
])

const addProduct = (product) => {
  products.value.push({
    ...product,
    id: Date.now()
  })
}

const updateProduct = (id, updatedProduct) => {
  const index = products.value.findIndex(p => p.id === id)
  if (index !== -1) {
    products.value[index] = { ...products.value[index], ...updatedProduct }
  }
}

const deleteProduct = (id) => {
  products.value = products.value.filter(p => p.id !== id)
}

const viewProductDetails = (product) => {
  console.log('View product:', product)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-color: #2563eb;
  --primary-dark: #1d4ed8;
  --primary-light: #3b82f6;
  --secondary-color: #64748b;
  --text-primary: #1e293b;
  --text-secondary: #64748b;
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-tertiary: #f1f5f9;
  --border-color: #e2e8f0;
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --transition: all 0.3s ease;
}

body {
  font-family: 'Inter', 'Noto Sans SC', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: var(--text-primary);
  background: var(--bg-primary);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.lang-zh body {
  font-family: 'Noto Sans SC', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

/* Header */
.header {
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
  z-index: 100;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 24px;
  font-weight: 700;
  color: var(--text-primary);
  cursor: pointer;
}

.logo-icon {
  color: var(--primary-color);
  font-size: 28px;
}

.nav {
  display: flex;
  gap: 32px;
}

.nav-item {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-secondary);
  text-decoration: none;
  cursor: pointer;
  transition: var(--transition);
  position: relative;
}

.nav-item:hover {
  color: var(--primary-color);
}

.nav-item.active {
  color: var(--primary-color);
}

.nav-item.active::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--primary-color);
  border-radius: 2px;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.admin-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: transparent;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  cursor: pointer;
  color: var(--text-secondary);
  transition: var(--transition);
}

.admin-btn:hover {
  background: var(--bg-secondary);
  color: var(--primary-color);
  border-color: var(--primary-color);
}

/* Main */
.main {
  min-height: calc(100vh - 72px - 80px);
}

/* Footer */
.footer {
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-color);
  padding: 24px 0;
  text-align: center;
  color: var(--text-secondary);
  font-size: 14px;
}

/* Responsive */
@media (max-width: 768px) {
  .header-content {
    height: 64px;
  }

  .nav {
    display: none;
  }

  .logo {
    font-size: 20px;
  }

  .container {
    padding: 0 16px;
  }
}
</style>
