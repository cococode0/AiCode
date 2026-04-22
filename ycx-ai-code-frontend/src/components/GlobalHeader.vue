<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, useRoute, useRouter } from 'vue-router'

type MenuItem = {
  key: string
  label: string
  path: string
}

const router = useRouter()
const route = useRoute()

const menuItems: MenuItem[] = [
  {
    key: 'home',
    label: '首页',
    path: '/',
  },
  {
    key: 'about',
    label: '关于我们',
    path: '/about',
  },
]

const selectedKeys = computed(() => {
  const matchedItem = menuItems.find((item) => route.path === item.path)
  return matchedItem ? [matchedItem.key] : []
})

const goTo = ({ key }: { key: string }) => {
  const target = menuItems.find((item) => item.key === key)
  if (target) {
    router.push(target.path)
  }
}
</script>

<template>
  <div class="global-header">
    <div class="global-header__inner">
      <div class="global-header__left">
        <RouterLink class="global-header__brand" to="/">
          <img class="global-header__logo" src="/logo.svg" alt="晴屿" />
          <span class="global-header__title">晴屿</span>
        </RouterLink>

        <a-menu
          mode="horizontal"
          :selected-keys="selectedKeys"
          class="global-header__menu"
          @click="goTo"
        >
          <a-menu-item v-for="item in menuItems" :key="item.key">
            {{ item.label }}
          </a-menu-item>
        </a-menu>
      </div>

      <div class="global-header__right">
        <a-button type="primary">登录</a-button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.global-header {
  width: 100%;
  background: #ffffff;
}

.global-header__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
}

.global-header__left {
  display: flex;
  align-items: center;
  flex: 1;
  gap: 24px;
  min-width: 0;
}

.global-header__brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: #24332b;
  text-decoration: none;
  white-space: nowrap;
}

.global-header__logo {
  width: 46px;
  height: 46px;
  border-radius: 16px;
  object-fit: contain;
  box-shadow: 0 8px 20px rgba(186, 224, 214, 0.24);
}

.global-header__title {
  font-size: 20px;
  font-weight: 600;
  letter-spacing: 0.08em;
}

.global-header__menu {
  flex: 1;
  min-width: 0;
  border-bottom: none;
  background: transparent;
}

.global-header__right {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-shrink: 0;
}

:deep(.global-header__menu.ant-menu-horizontal) {
  line-height: 64px;
}

@media (max-width: 768px) {
  .global-header__inner {
    align-items: stretch;
    flex-direction: column;
    padding-top: 12px;
  }

  .global-header__left {
    align-items: stretch;
    flex-direction: column;
    gap: 8px;
  }

  .global-header__brand {
    justify-content: center;
  }

  .global-header__title {
    font-size: 18px;
  }

  .global-header__menu {
    overflow-x: auto;
  }

  .global-header__right {
    justify-content: center;
    padding-bottom: 12px;
  }

  :deep(.global-header__menu.ant-menu-horizontal) {
    justify-content: center;
    line-height: 46px;
  }
}
</style>
