<template>
  <div class="language-switcher">
    <button
      :class="['lang-btn', { active: locale === 'zh' }]"
      @click="changeLanguage('zh')"
    >
      中文
    </button>
    <span class="divider">/</span>
    <button
      :class="['lang-btn', { active: locale === 'en' }]"
      @click="changeLanguage('en')"
    >
      EN
    </button>
  </div>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { locale } = useI18n()

const changeLanguage = (lang) => {
  locale.value = lang
  localStorage.setItem('locale', lang)
  document.documentElement.lang = lang
}
</script>

<style scoped>
.language-switcher {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  background: var(--bg-secondary);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-color);
}

.lang-btn {
  background: none;
  border: none;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
  transition: var(--transition);
}

.lang-btn:hover {
  color: var(--primary-color);
}

.lang-btn.active {
  color: var(--primary-color);
  background: var(--bg-primary);
  font-weight: 600;
}

.divider {
  color: var(--border-color);
  font-size: 14px;
}
</style>
