<template>
  <div class="admin-overlay" @click.self="$emit('close')">
    <div class="admin-panel">
      <div class="admin-header">
        <h2>{{ t('admin.title') }}</h2>
        <button class="close-btn" @click="$emit('close')">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"/>
            <line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div class="admin-content">
        <button class="add-btn" @click="showAddForm = true">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="12" y1="5" x2="12" y2="19"/>
            <line x1="5" y1="12" x2="19" y2="12"/>
          </svg>
          {{ t('admin.add_product') }}
        </button>

        <div class="products-list">
          <div
            v-for="product in products"
            :key="product.id"
            class="product-item"
          >
            <img :src="product.image" :alt="product.name" class="product-thumb" />
            <div class="product-info">
              <h4>{{ locale === 'zh' ? product.name : product.nameEn }}</h4>
              <p>${{ product.price }} · MOQ: {{ product.moq }}</p>
            </div>
            <div class="product-actions">
              <button class="action-btn edit" @click="editProduct(product)">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
                  <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
                </svg>
              </button>
              <button class="action-btn delete" @click="confirmDelete(product)">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <polyline points="3 6 5 6 21 6"/>
                  <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Add/Edit Form Modal -->
      <div v-if="showAddForm || editingProduct" class="form-modal" @click.self="closeForm">
        <div class="form-content">
          <h3>{{ editingProduct ? t('admin.edit_product') : t('admin.add_product') }}</h3>

          <form @submit.prevent="saveProduct" class="product-form">
            <div class="form-group">
              <label>{{ t('admin.product_name') }}</label>
              <input v-model="formData.name" type="text" required />
            </div>

            <div class="form-group">
              <label>{{ t('admin.product_name_en') }}</label>
              <input v-model="formData.nameEn" type="text" required />
            </div>

            <div class="form-group">
              <label>{{ t('admin.description') }}</label>
              <textarea v-model="formData.description" rows="3" required></textarea>
            </div>

            <div class="form-group">
              <label>{{ t('admin.description_en') }}</label>
              <textarea v-model="formData.descriptionEn" rows="3" required></textarea>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label>{{ t('admin.category') }}</label>
                <select v-model="formData.category" required>
                  <option value="electronics">{{ t('products.electronics') }}</option>
                  <option value="clothing">{{ t('products.clothing') }}</option>
                  <option value="home">{{ t('products.home') }}</option>
                  <option value="machinery">{{ t('products.machinery') }}</option>
                </select>
              </div>

              <div class="form-group">
                <label>{{ t('admin.price') }}</label>
                <input v-model.number="formData.price" type="number" step="0.01" required />
              </div>
            </div>

            <div class="form-group">
              <label>{{ t('admin.moq') }}</label>
              <input v-model.number="formData.moq" type="number" required />
            </div>

            <div class="form-group">
              <label>{{ t('admin.image') }} URL</label>
              <input v-model="formData.image" type="url" required />
            </div>

            <div class="form-actions">
              <button type="button" class="cancel-btn" @click="closeForm">
                {{ t('admin.cancel') }}
              </button>
              <button type="submit" class="save-btn">
                {{ t('admin.save') }}
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- Delete Confirmation -->
      <div v-if="deletingProduct" class="confirm-modal" @click.self="deletingProduct = null">
        <div class="confirm-content">
          <p>{{ t('admin.confirm_delete') }}</p>
          <div class="confirm-actions">
            <button class="cancel-btn" @click="deletingProduct = null">
              {{ t('admin.cancel') }}
            </button>
            <button class="delete-btn" @click="handleDelete">
              {{ t('admin.delete_product') }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

const props = defineProps({
  products: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['close', 'add', 'update', 'delete'])

const showAddForm = ref(false)
const editingProduct = ref(null)
const deletingProduct = ref(null)

const formData = reactive({
  name: '',
  nameEn: '',
  description: '',
  descriptionEn: '',
  category: 'electronics',
  price: 0,
  moq: 100,
  image: '',
  features: []
})

const editProduct = (product) => {
  editingProduct.value = product
  Object.assign(formData, {
    name: product.name,
    nameEn: product.nameEn,
    description: product.description,
    descriptionEn: product.descriptionEn,
    category: product.category,
    price: product.price,
    moq: product.moq,
    image: product.image,
    features: product.features || []
  })
}

const saveProduct = () => {
  const productData = { ...formData }

  if (editingProduct.value) {
    emit('update', editingProduct.value.id, productData)
  } else {
    emit('add', productData)
  }

  closeForm()
}

const closeForm = () => {
  showAddForm.value = false
  editingProduct.value = null
  Object.assign(formData, {
    name: '',
    nameEn: '',
    description: '',
    descriptionEn: '',
    category: 'electronics',
    price: 0,
    moq: 100,
    image: '',
    features: []
  })
}

const confirmDelete = (product) => {
  deletingProduct.value = product
}

const handleDelete = () => {
  if (deletingProduct.value) {
    emit('delete', deletingProduct.value.id)
    deletingProduct.value = null
  }
}
</script>

<style scoped>
.admin-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 24px;
}

.admin-panel {
  background: white;
  border-radius: var(--radius-lg);
  width: 100%;
  max-width: 800px;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.admin-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px;
  border-bottom: 1px solid var(--border-color);
}

.admin-header h2 {
  font-size: 24px;
  font-weight: 600;
  color: var(--text-primary);
}

.close-btn {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  border-radius: var(--radius-md);
  cursor: pointer;
  color: var(--text-secondary);
  transition: var(--transition);
}

.close-btn:hover {
  background: var(--bg-secondary);
  color: var(--text-primary);
}

.admin-content {
  padding: 24px;
  overflow-y: auto;
  flex: 1;
}

.add-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  margin-bottom: 24px;
}

.add-btn:hover {
  background: var(--primary-dark);
}

.products-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.product-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: var(--bg-secondary);
  border-radius: var(--radius-md);
  transition: var(--transition);
}

.product-item:hover {
  background: var(--bg-tertiary);
}

.product-thumb {
  width: 60px;
  height: 60px;
  object-fit: cover;
  border-radius: var(--radius-sm);
}

.product-info {
  flex: 1;
}

.product-info h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.product-info p {
  font-size: 14px;
  color: var(--text-secondary);
}

.product-actions {
  display: flex;
  gap: 8px;
}

.action-btn {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: var(--transition);
}

.action-btn.edit {
  color: var(--primary-color);
}

.action-btn.edit:hover {
  background: var(--primary-color);
  color: white;
  border-color: var(--primary-color);
}

.action-btn.delete {
  color: #ef4444;
}

.action-btn.delete:hover {
  background: #ef4444;
  color: white;
  border-color: #ef4444;
}

/* Form Modal */
.form-modal,
.confirm-modal {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1001;
  padding: 24px;
}

.form-content,
.confirm-content {
  background: white;
  border-radius: var(--radius-lg);
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
  padding: 32px;
}

.form-content h3,
.confirm-content p {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 24px;
}

.product-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
}

.form-group input,
.form-group textarea,
.form-group select {
  padding: 10px 14px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  font-size: 14px;
  font-family: inherit;
  transition: var(--transition);
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.form-actions,
.confirm-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 8px;
}

.cancel-btn {
  padding: 10px 20px;
  background: white;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: var(--transition);
}

.cancel-btn:hover {
  background: var(--bg-secondary);
}

.save-btn {
  padding: 10px 20px;
  background: var(--primary-color);
  border: none;
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 500;
  color: white;
  cursor: pointer;
  transition: var(--transition);
}

.save-btn:hover {
  background: var(--primary-dark);
}

.delete-btn {
  padding: 10px 20px;
  background: #ef4444;
  border: none;
  border-radius: var(--radius-md);
  font-size: 14px;
  font-weight: 500;
  color: white;
  cursor: pointer;
  transition: var(--transition);
}

.delete-btn:hover {
  background: #dc2626;
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .admin-panel {
    max-height: 100vh;
    border-radius: 0;
  }
}
</style>
