<template>
  <section class="home-page">
    <div class="home-page__hero">
      <div class="home-page__content">
        <span class="home-page__tag">AI 应用生成平台</span>
        <h1 class="home-page__title">晴屿</h1>
        <p class="home-page__description">
          用更自然的方式组织灵感、页面与能力，把复杂的构建过程沉淀成轻盈流动的应用体验。
        </p>
      </div>

      <div class="home-page__visual" aria-hidden="true">
        <div class="home-page__logo-card">
          <img class="home-page__logo" src="/logo.svg" alt="晴屿 logo" />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.home-page {
  display: flex;
  align-items: center;
  min-height: 100%;
}

.home-page__hero {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(280px, 420px);
  align-items: center;
  gap: 48px;
  width: 100%;
  min-height: calc(100vh - 220px);
  padding: 24px 0 12px;
}

.home-page__content {
  max-width: 620px;
}

.home-page__tag {
  display: inline-flex;
  align-items: center;
  height: 34px;
  padding: 0 14px;
  color: #5f8f81;
  font-size: 14px;
  background: rgba(233, 246, 239, 0.9);
  border: 1px solid rgba(190, 228, 214, 0.8);
  border-radius: 999px;
}

.home-page__title {
  margin-top: 18px;
  color: #24332b;
  font-size: clamp(48px, 8vw, 76px);
  font-weight: 700;
  line-height: 1.02;
  letter-spacing: 0.08em;
}

.home-page__description {
  max-width: 540px;
  margin-top: 18px;
  color: #6d7d75;
  font-size: 17px;
  line-height: 1.9;
}

.home-page__visual {
  display: flex;
  justify-content: center;
}

.home-page__logo-card {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: min(100%, 360px);
  aspect-ratio: 1;
  background:
    radial-gradient(circle at top, rgba(218, 240, 232, 0.9), rgba(255, 255, 255, 0) 58%),
    linear-gradient(180deg, #fbfefd 0%, #f3f8f6 100%);
  border: 1px solid rgba(216, 235, 228, 0.95);
  border-radius: 40px;
  box-shadow:
    0 30px 70px rgba(202, 228, 219, 0.35),
    inset 0 1px 0 rgba(255, 255, 255, 0.9);
}

.home-page__logo-card::before {
  position: absolute;
  inset: 18px;
  content: '';
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.7), rgba(255, 255, 255, 0));
  border-radius: 28px;
}

.home-page__logo {
  position: relative;
  z-index: 1;
  width: 72%;
  max-width: 240px;
}

@media (max-width: 900px) {
  .home-page__hero {
    grid-template-columns: 1fr;
    gap: 32px;
    padding-top: 8px;
    text-align: center;
  }

  .home-page__content {
    max-width: none;
  }

  .home-page__description {
    max-width: none;
  }

  .home-page__tag {
    justify-content: center;
  }
}
</style>
