<script setup lang="ts">
import { ref, onUnmounted } from 'vue'

const root = document.documentElement
const isDarkMode = ref(root.dataset.bsTheme === 'dark')
const observer = new MutationObserver(() => {
  isDarkMode.value = root.dataset.bsTheme === 'dark'
})
observer.observe(root, { attributes: true, attributeFilter: ['data-bs-theme'] })
onUnmounted(() => observer.disconnect())

const toggleTheme = () => {
  window.dispatchEvent(new CustomEvent('portal-theme', { detail: isDarkMode.value ? 'light' : 'dark' }))
}
</script>

<template>
  <button
    class="btn btn-link p-1 fs-5 fs-md-3 d-flex align-items-center justify-content-center transition-500"
    @click="toggleTheme"
    aria-label="切换主题"
  >
    <div
      class="position-relative d-flex align-items-center justify-content-center"
      style="width: 1.2em; height: 1.2em"
    >
      <transition name="theme-toggle">
        <i v-if="!isDarkMode" key="moon" class="bi bi-sun"></i>
        <i v-else key="sun" class="bi bi-moon"></i>
      </transition>
    </div>
  </button>
</template>

<style lang="scss" scoped>
.btn-link {
  &:hover {
    color: var(--bs-primary);
  }
}

// 过渡动画样式
.theme-toggle-enter-active,
.theme-toggle-leave-active {
  transition: all 0.5s ease;
}

.theme-toggle-enter-from {
  opacity: 0;
  transform: rotate(-90deg) scale(0.5);
}

.theme-toggle-leave-to {
  opacity: 0;
  transform: rotate(90deg) scale(0.5);
}

.theme-toggle-enter-to,
.theme-toggle-leave-from {
  opacity: 1;
  transform: rotate(0) scale(1);
}
</style>
