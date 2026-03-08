<template>
  <section class="about-section">
    <div class="container">
      <div class="about-content">
        <div class="about-text">
          <h2 class="section-title">{{ t('about.title') }}</h2>
          <p class="about-description">{{ t('about.description') }}</p>

          <div class="stats-grid">
            <div class="stat-item">
              <div class="stat-number">15+</div>
              <div class="stat-label">{{ t('about.years') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">50+</div>
              <div class="stat-label">{{ t('about.countries') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">1000+</div>
              <div class="stat-label">{{ t('about.products_count') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-number">500+</div>
              <div class="stat-label">{{ t('about.clients') }}</div>
            </div>
          </div>
        </div>

        <div class="about-visual">
          <div class="visual-card">
            <div class="visual-icon">🌍</div>
            <h3>Global Reach</h3>
            <p>Exporting to over 50 countries worldwide</p>
          </div>
          <div class="visual-card">
            <div class="visual-icon">🏆</div>
            <h3>Quality First</h3>
            <p>ISO certified quality management system</p>
          </div>
          <div class="visual-card">
            <div class="visual-icon">🤝</div>
            <h3>Partnership</h3>
            <p>Long-term relationships with global clients</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
</script>

<style scoped>
.about-section {
  padding: 100px 0;
  background: white;
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.section-title {
  font-size: 40px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 20px;
}

.about-description {
  font-size: 18px;
  color: var(--text-secondary);
  line-height: 1.8;
  margin-bottom: 48px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
}

.stat-item {
  padding: 24px;
  background: var(--bg-secondary);
  border-radius: var(--radius-lg);
  text-align: center;
}

.stat-number {
  font-size: 36px;
  font-weight: 700;
  color: var(--primary-color);
  margin-bottom: 8px;
}

.stat-label {
  font-size: 14px;
  color: var(--text-secondary);
}

.about-visual {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.visual-card {
  padding: 32px;
  background: var(--bg-secondary);
  border-radius: var(--radius-lg);
  border-left: 4px solid var(--primary-color);
  transition: var(--transition);
}

.visual-card:hover {
  transform: translateX(8px);
  box-shadow: var(--shadow-md);
}

.visual-icon {
  font-size: 40px;
  margin-bottom: 16px;
}

.visual-card h3 {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 8px;
}

.visual-card p {
  font-size: 14px;
  color: var(--text-secondary);
}

@media (max-width: 968px) {
  .about-content {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .section-title {
    font-size: 32px;
  }

  .stats-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
  }

  .stat-item {
    padding: 16px;
  }

  .stat-number {
    font-size: 24px;
  }
}

@media (max-width: 640px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
