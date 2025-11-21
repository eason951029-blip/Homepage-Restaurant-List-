<style scoped>
/* A. 頂部固定標頭 */
.fixed-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: #f7f5f0; /* 背景色以避免內容透視 */
  padding: 15px 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  z-index: 10; /* 確保它在最上層 */
  display: flex;
  align-items: center;
}

.search-bar {
  flex-grow: 1;
  background: #fff;
  border-radius: 25px;
  padding: 8px 15px;
  margin: 0 15px;
  display: flex;
  align-items: center;
}

/* B. 內容區塊：實現垂直滾動 */
.content-wrapper {
  /* 將 80px 增加到 100px，確保有足夠的間距避開固定標頭 */
  padding-top: 100px;
  padding-left: 20px;
}

/* ====== 新增：頁面整體背景色 ====== */
.page-background {
  min-height: 100vh; /* 確保背景色至少覆蓋整個螢幕高度 */
  background-color: #f9f9f5;
}
/* ====== 新增結束 ====== */

/* ====== 調整：.page-background 顏色與文字顏色 ====== */
.page-background {
  min-height: 100vh;
  /* 新增：將內容區的文字預設顏色設為黑色 */
  color: #000;
}
/* ====== 調整結束 ====== */

/* C. 橫向店家列表：實現水平滾動 */
.store-list-wrapper {
  display: flex;
  overflow-x: auto; /* 核心：允許內容溢出時橫向滾動 */
  padding-bottom: 10px; /* 留出滾動條空間 */
}

/* D. 店家卡片樣式 */
.store-card {
  width: 120px; /* 固定寬度 */
  flex-shrink: 0; /* 核心：防止 Flex 容器壓縮它 */
  margin-right: 15px;
  text-align: center;
}

.placeholder-img {
  width: 100%;
  height: 80px;
  background: #c3e6cb; /* 模擬圖片區 */
  border-radius: 8px;
}

/* 確保卡片內的文字是清晰的黑色 */
.store-card p {
  color: #000;
  margin-top: 5px;
  font-size: 14px; /* 這裡可以調整字體大小 */
}
/* ... (其餘樣式保持不變) */
</style>
<script setup>
import { ref } from 'vue'

// 模擬店家資料
const stores = ref([
  { id: 1, name: '店家名 A' },
  { id: 2, name: '店家名 B' },
  { id: 3, name: '店家名 C' },
  { id: 4, name: '店家名 D' },
  { id: 5, name: '店家名 E' },
  { id: 6, name: '店家名 F' },
  { id: 7, name: '店家名 G' },
])

// 模擬多個列表區塊
const sections = ref([
  { title: '熱門店家', data: stores.value },
  { title: '快速方案', data: stores.value },
  { title: '美食推薦', data: stores.value },
  { title: '最新上架', data: stores.value },
  // 增加更多區塊來測試網頁的垂直滾動
])

const handleSearchClick = () => {
  console.log('搜尋框被點擊了！準備跳轉到搜尋頁面。')
  alert('你點擊了搜尋框！')
}

const handleUserClick = () => {
  console.log('使用者圖示被點擊了！')
}

const handleCartClick = () => {
  console.log('購物車圖示被點擊了！')
}
</script>

<template>
  <div class="page-background">
    <header class="fixed-header">
      <div style="font-size: 24px" @click="handleUserClick">👤</div>

      <div class="search-bar" @click="handleSearchClick">🔍 搜尋</div>

      <div style="font-size: 24px" @click="handleCartClick">🛒</div>
    </header>

    <main class="content-wrapper">
      <section v-for="(section, index) in sections" :key="index" style="margin-bottom: 30px">
        <h2 style="font-size: 18px; margin-bottom: 15px">{{ section.title }}</h2>

        <div class="store-list-wrapper">
          <div class="store-card" v-for="store in section.data" :key="store.id">
            <div class="placeholder-img"></div>
            <p style="margin-top: 5px">{{ store.name }}</p>
          </div>
        </div>
      </section>

      <div style="height: 50px"></div>
    </main>
  </div>
</template>
<style>
/* 這裡的樣式會作用於整個網頁的 body 標籤 */
body {
  margin: 0;
  padding: 0;
  background-color: #f9f9f5; /* 確保 body 本身就是我們想要的顏色 */
  min-height: 100vh;
}

/* 確保你組件最外層的 div 可以拿到 100% 的寬高 */
.page-background {
  width: 100%;
  min-height: 100%;
}
</style>
