<template>
  <div class="app">
    <nav class="navbar">
      <div class="nav-container">
        <div class="logo" @click="navigateTo('home')">
          <span class="logo-icon">🔮</span>
          <span class="logo-text">AI造梦机</span>
        </div>
        <div class="nav-links">
          <a @click="navigateTo('home')" :class="{ active: currentPage === 'home' }">首页</a>
          <a @click="navigateTo('download')" :class="{ active: currentPage === 'download' }">下载</a>
          <a @click="navigateTo('about')" :class="{ active: currentPage === 'about' }">关于</a>
        </div>
      </div>
    </nav>

    <main class="main-content">
      <transition name="page" mode="out-in">
        <Home v-if="currentPage === 'home'" @navigate="navigateTo" key="home" />
        <Download v-else-if="currentPage === 'download'" key="download" />
        <About v-else-if="currentPage === 'about'" key="about" />
      </transition>
    </main>

    <footer class="footer">
      <div class="footer-container">
        <div class="footer-links">
          <a href="https://www.douyin.com" target="_blank" rel="noopener">📺 抖音</a>
          <span class="divider">|</span>
          <span class="footer-text">© 2026 AI造梦机</span>
        </div>
        <p class="disclaimer">⚠️ 本网站所有内容仅供娱乐参考，购买彩票需谨慎，理性消费</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Home from './pages/Home.vue'
import Download from './pages/Download.vue'
import About from './pages/About.vue'

const currentPage = ref('home')

const navigateTo = (page) => {
  currentPage.value = page
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(10, 10, 15, 0.9);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.logo:hover {
  transform: scale(1.02);
}

.logo-icon {
  font-size: 24px;
}

.logo-text {
  font-family: 'Orbitron', sans-serif;
  font-size: 18px;
  font-weight: 700;
  color: var(--neon-cyan);
  text-shadow: 0 0 10px var(--neon-cyan);
  letter-spacing: 2px;
}

.nav-links {
  display: flex;
  gap: 32px;
}

.nav-links a {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-dim);
  cursor: pointer;
  padding: 8px 0;
  position: relative;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--neon-cyan);
  transition: width 0.3s ease;
}

.nav-links a:hover,
.nav-links a.active {
  color: var(--neon-cyan);
  text-shadow: 0 0 10px var(--neon-cyan);
}

.nav-links a.active::after,
.nav-links a:hover::after {
  width: 100%;
}

.main-content {
  flex: 1;
}

.footer {
  margin-top: auto;
  padding: 32px 0;
  border-top: 1px solid var(--border-color);
  background: var(--bg-card);
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  text-align: center;
}

.footer-links {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  margin-bottom: 12px;
}

.footer-links a {
  font-size: 14px;
}

.divider {
  color: var(--text-dim);
}

.footer-text {
  color: var(--text-dim);
  font-size: 14px;
}

.disclaimer {
  color: var(--text-dim);
  font-size: 12px;
}

@media (max-width: 768px) {
  .nav-container {
    flex-direction: column;
    gap: 16px;
  }

  .nav-links {
    gap: 24px;
  }
}
</style>