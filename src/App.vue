<script setup>
// 僅保留 RouterView 的導入，因為 App.vue 只需要負責顯示當前頁面
import { RouterView } from 'vue-router'
</script>

<template>
  <RouterView />
</template>

<style scoped>
/* 這裡的樣式已被清空，因為原本的樣式都是針對已移除的 Header/Logo/Nav */
/* 如果你需要全域的樣式，可以考慮放在 src/assets/base.css 或在這邊新增不帶 scoped 的樣式 */
</style>
