<script setup lang="ts">
import { RouterView } from 'vue-router'

import GlobalFooter from '@/components/GlobalFooter.vue'
import GlobalHeader from '@/components/GlobalHeader.vue'
</script>

<template>
  <a-layout class="basic-layout">
    <a-layout-header class="basic-layout__header">
      <GlobalHeader />
    </a-layout-header>

    <a-layout-content class="basic-layout__content">
      <div class="basic-layout__content-inner">
        <RouterView />
      </div>
    </a-layout-content>

    <a-layout-footer class="basic-layout__footer">
      <GlobalFooter />
    </a-layout-footer>
  </a-layout>
</template>

<style scoped>
.basic-layout {
  min-height: 100vh;
  background: #f5f7fa;
}

.basic-layout__header {
  position: sticky;
  top: 0;
  z-index: 1000;
  height: auto;
  padding: 0;
  line-height: normal;
  background: #ffffff;
  border-bottom: 1px solid #f0f0f0;
}

.basic-layout__content {
  flex: 1;
  width: 100%;
  padding: 24px 16px;
}

.basic-layout__content-inner {
  width: 100%;
  max-width: 1200px;
  min-height: calc(100vh - 148px);
  margin: 0 auto;
}

.basic-layout__footer {
  margin-top: auto;
  padding: 0;
  background: #ffffff;
  border-top: 1px solid #f0f0f0;
}

@media (max-width: 768px) {
  .basic-layout__content {
    padding: 16px 12px;
  }

  .basic-layout__content-inner {
    min-height: calc(100vh - 172px);
  }
}
</style>
