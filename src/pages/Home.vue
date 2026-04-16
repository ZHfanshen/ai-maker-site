<template>
  <div class="home">
    <section class="hero">
      <div class="hero-bg"></div>
      <div class="hero-content">
        <div class="hero-badge animate-pulse-glow">🚀 你的想法，我来实现</div>
        <h1 class="hero-title">
          <span class="title-line">把</span>
          <span class="title-line text-glow-cyan">你的想法</span>
          <span class="title-line">变成现实</span>
        </h1>
        <p class="hero-subtitle">每周用AI打造一个小程序/工具，让创意落地</p>
        <div class="hero-actions">
          <button class="btn btn-primary" @click="$emit('navigate', 'download')">
            <span>📥</span> 立即下载
          </button>
          <a href="https://www.douyin.com" target="_blank" rel="noopener" class="btn btn-secondary">
            <span>📺</span> 抖音关注
          </a>
        </div>
        <div class="hero-stats">
          <div class="stat-item">
            <span class="stat-number text-glow-cyan">10+</span>
            <span class="stat-label">已实现想法</span>
          </div>
          <div class="stat-item">
            <span class="stat-number text-glow-pink">每周</span>
            <span class="stat-label">持续更新</span>
          </div>
          <div class="stat-item">
            <span class="stat-number text-glow-purple">100%</span>
            <span class="stat-label">AI驱动</span>
          </div>
        </div>
      </div>
      <div class="scroll-hint animate-float">↓</div>
    </section>

    <section class="features">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">🎯 如何参与</h2>
          <p class="section-desc">简单三步，让你的想法变成现实</p>
        </div>
        <div class="steps">
          <div class="step-card card">
            <div class="step-number">01</div>
            <div class="step-icon">💬</div>
            <h3>评论区留言</h3>
            <p>在抖音视频下方评论，描述你想要的小程序或工具功能</p>
          </div>
          <div class="step-card card">
            <div class="step-number">02</div>
            <div class="step-icon">👍</div>
            <h3>点赞支持</h3>
            <p>让更多人看到你的想法，点赞数越高越有可能被选中</p>
          </div>
          <div class="step-card card">
            <div class="step-number">03</div>
            <div class="step-icon">🎉</div>
            <h3>想法实现</h3>
            <p>每周选择一个高赞评论，用AI帮你实现并发布</p>
          </div>
        </div>
      </div>
    </section>

    <section class="tools">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">🛠️ 工具展示</h2>
          <p class="section-desc">已上线的工具和程序，持续更新中</p>
        </div>
        <div class="tools-grid">
          <div class="tool-card card">
            <div class="tool-icon">🎰</div>
            <h3>未来预测终端</h3>
            <p class="tool-desc">中国体育彩票历史数据分析与趋势预测工具，支持大乐透、竞彩足球等多种玩法</p>
            <div class="tool-tags">
              <span class="tag">Python</span>
              <span class="tag">数据分析</span>
              <span class="tag">预测模型</span>
            </div>
            <button class="btn btn-primary tool-btn" @click="$emit('navigate', 'download')">立即下载</button>
          </div>
          <div class="tool-card card coming-soon">
            <div class="tool-icon">🔒</div>
            <h3>即将上线</h3>
            <p class="tool-desc">更多工具正在开发中，期待你的想法...</p>
            <div class="tool-tags">
              <span class="tag">待定</span>
            </div>
            <button class="btn btn-secondary tool-btn" disabled>敬请期待</button>
          </div>
          <div class="tool-card card coming-soon">
            <div class="tool-icon">🔒</div>
            <h3>即将上线</h3>
            <p class="tool-desc">下一个工具，由你决定！</p>
            <div class="tool-tags">
              <span class="tag">待定</span>
            </div>
            <button class="btn btn-secondary tool-btn" disabled>敬请期待</button>
          </div>
        </div>
      </div>
    </section>

    <section class="cta">
      <div class="container">
        <div class="cta-box">
          <h2>准备好开启你的创意之旅了吗？</h2>
          <p>关注抖音，第一时间获取最新工具发布信息</p>
          <a href="https://www.douyin.com" target="_blank" rel="noopener" class="btn btn-primary">
            <span>📺</span> 立即关注
          </a>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
defineEmits(['navigate'])
</script>

<style scoped>
.home {
  overflow-x: hidden;
}

.hero {
  position: relative;
  min-height: 90vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 80px 24px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 20% 50%, rgba(0, 240, 255, 0.08) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 50%, rgba(255, 0, 170, 0.08) 0%, transparent 50%),
    radial-gradient(ellipse at 50% 100%, rgba(191, 0, 255, 0.05) 0%, transparent 50%);
  z-index: -1;
}

.hero-content {
  text-align: center;
  max-width: 800px;
}

.hero-badge {
  display: inline-block;
  padding: 8px 20px;
  font-size: 13px;
  color: var(--neon-cyan);
  border: 1px solid var(--neon-cyan);
  margin-bottom: 32px;
  letter-spacing: 2px;
}

.hero-title {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(32px, 8vw, 64px);
  font-weight: 900;
  line-height: 1.2;
  margin-bottom: 24px;
}

.title-line {
  display: block;
}

.hero-subtitle {
  font-size: 18px;
  color: var(--text-dim);
  margin-bottom: 40px;
}

.hero-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 60px;
}

.hero-stats {
  display: flex;
  justify-content: center;
  gap: 60px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-number {
  font-family: 'Orbitron', sans-serif;
  font-size: 32px;
  font-weight: 700;
}

.stat-label {
  font-size: 13px;
  color: var(--text-dim);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.scroll-hint {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 24px;
  color: var(--text-dim);
}

.features {
  padding: 100px 0;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-title {
  font-family: 'Orbitron', sans-serif;
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 12px;
}

.section-desc {
  color: var(--text-dim);
  font-size: 16px;
}

.steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}

.step-card {
  text-align: center;
  position: relative;
}

.step-number {
  position: absolute;
  top: 16px;
  right: 16px;
  font-family: 'Orbitron', sans-serif;
  font-size: 48px;
  font-weight: 900;
  color: var(--border-color);
  opacity: 0.5;
}

.step-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.step-card h3 {
  font-size: 18px;
  margin-bottom: 12px;
  color: var(--neon-cyan);
}

.step-card p {
  color: var(--text-dim);
  font-size: 14px;
}

.tools {
  padding: 100px 0;
  background: var(--bg-card);
}

.tools-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 24px;
}

.tool-card {
  display: flex;
  flex-direction: column;
}

.tool-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.tool-card h3 {
  font-size: 20px;
  margin-bottom: 12px;
}

.tool-desc {
  color: var(--text-dim);
  font-size: 14px;
  flex: 1;
  margin-bottom: 16px;
}

.tool-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 20px;
}

.tag {
  padding: 4px 12px;
  font-size: 12px;
  background: var(--bg-dark);
  border: 1px solid var(--border-color);
  color: var(--text-dim);
}

.tool-btn {
  align-self: flex-start;
}

.coming-soon {
  opacity: 0.6;
}

.coming-soon .tool-icon {
  filter: grayscale(1);
}

.cta {
  padding: 100px 0;
}

.cta-box {
  text-align: center;
  padding: 60px 40px;
  background: linear-gradient(135deg, rgba(0, 240, 255, 0.05), rgba(255, 0, 170, 0.05));
  border: 1px solid var(--border-color);
}

.cta-box h2 {
  font-family: 'Orbitron', sans-serif;
  font-size: 24px;
  margin-bottom: 12px;
}

.cta-box p {
  color: var(--text-dim);
  margin-bottom: 24px;
}

@media (max-width: 768px) {
  .hero-stats {
    gap: 30px;
  }

  .stat-number {
    font-size: 24px;
  }

  .steps {
    grid-template-columns: 1fr;
  }
}
</style>