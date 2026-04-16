<template>
  <div class="about-page">
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1>关于 AI造梦机</h1>
          <p class="subtitle">用AI的力量，让每一个想法都有机会变成现实</p>
        </div>
      </div>
    </section>

    <section class="content">
      <div class="container">
        <div class="about-grid">
          <div class="main-content">
            <div class="card">
              <h2>🎯 我们的使命</h2>
              <p>AI造梦机是一个专注于「点子变现」的项目。我们相信每个人的想法都有价值，通过AI的加持，可以让创意更快地落地变成可用的工具或小程序。</p>
              <p>每周我们会在抖音视频的评论区中，选择一个高赞的想法，用AI辅助开发成实际的程序或工具，并免费提供下载使用。</p>
            </div>

            <div class="card">
              <h2>💡 如何参与</h2>
              <ol class="steps-list">
                <li>
                  <strong>关注抖音账号</strong>
                  <p>第一时间获取新视频发布通知</p>
                </li>
                <li>
                  <strong>在视频下方留言</strong>
                  <p>描述你想要的小程序或工具功能，越具体越好</p>
                </li>
                <li>
                  <strong>点赞支持</strong>
                  <p>让更多人看到你的想法，增加被选中的机会</p>
                </li>
                <li>
                  <strong>等待实现</strong>
                  <p>每周四更新，选择一个想法进行开发</p>
                </li>
              </ol>
            </div>

            <div class="card">
              <h2>🛠️ 技术支持</h2>
              <p>本项目由AI辅助开发，主要使用以下技术：</p>
              <div class="tech-grid">
                <div class="tech-item">
                  <span class="tech-icon">🐍</span>
                  <span>Python</span>
                </div>
                <div class="tech-item">
                  <span class="tech-icon">⚛️</span>
                  <span>Vue.js</span>
                </div>
                <div class="tech-item">
                  <span class="tech-icon">🤖</span>
                  <span>AI大模型</span>
                </div>
                <div class="tech-item">
                  <span class="tech-icon">☁️</span>
                  <span>云服务</span>
                </div>
              </div>
            </div>
          </div>

          <div class="sidebar">
            <div class="card stats-card">
              <h3>📊 项目统计</h3>
              <div class="stat-row">
                <span>已上线工具</span>
                <span class="stat-value text-glow-cyan">1</span>
              </div>
              <div class="stat-row">
                <span>已完成创意</span>
                <span class="stat-value text-glow-cyan">10+</span>
              </div>
              <div class="stat-row">
                <span>更新周期</span>
                <span class="stat-value">每周</span>
              </div>
            </div>

            <div class="card contact-card">
              <h3>📬 联系我们</h3>
              <p>有任何问题或建议，欢迎通过以下方式联系：</p>
              <div class="contact-links">
                <a href="https://www.douyin.com" target="_blank" rel="noopener" class="contact-item">
                  <span>📺</span> 抖音
                </a>
              </div>
            </div>

            <div class="card changelog-card">
              <h3>📝 更新日志</h3>
              <div class="changelog">
                <div class="changelog-item">
                  <span class="date">2026-04-16</span>
                  <span class="version">v1.0.0</span>
                  <p>未来预测终端 v1.0 发布</p>
                </div>
                <div class="changelog-item">
                  <span class="date">2026-04-15</span>
                  <span class="version">-</span>
                  <p>AI造梦机网站上线</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="disclaimer-section">
      <div class="container">
        <div class="disclaimer-box">
          <h3>⚠️ 免责声明</h3>
          <p>本网站所有内容仅供娱乐学习和研究参考使用。我们不对任何人因使用本站内容而造成的任何损失或后果承担责任。</p>
          <p>彩票本身具有随机性，历史数据分析不能预测未来结果。购买彩票需谨慎，理性消费。</p>
          <p class="highlight">彩票有风险，购买需谨慎，本软件仅供娱乐参考。</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
</script>

<style scoped>
.about-page {
  padding-bottom: 60px;
}

.hero {
  padding: 80px 0 60px;
  text-align: center;
}

.hero h1 {
  font-family: 'Orbitron', sans-serif;
  font-size: 36px;
  font-weight: 700;
  margin-bottom: 12px;
}

.subtitle {
  color: var(--text-dim);
  font-size: 16px;
}

.content {
  padding: 40px 0;
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 24px;
}

.main-content {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.main-content h2 {
  font-size: 20px;
  margin-bottom: 16px;
  color: var(--neon-cyan);
}

.main-content p {
  color: var(--text-dim);
  font-size: 14px;
  line-height: 1.8;
  margin-bottom: 12px;
}

.main-content p:last-child {
  margin-bottom: 0;
}

.steps-list {
  list-style: none;
  counter-reset: step;
}

.steps-list li {
  counter-increment: step;
  display: flex;
  gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid var(--border-color);
}

.steps-list li:last-child {
  border-bottom: none;
}

.steps-list li::before {
  content: counter(step, decimal-leading-zero);
  font-family: 'Orbitron', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: var(--neon-cyan);
  opacity: 0.5;
  flex-shrink: 0;
}

.steps-list strong {
  display: block;
  margin-bottom: 4px;
}

.steps-list p {
  font-size: 13px;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-top: 16px;
}

.tech-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  background: var(--bg-dark);
  border: 1px solid var(--border-color);
}

.tech-icon {
  font-size: 20px;
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.sidebar h3 {
  font-size: 16px;
  margin-bottom: 16px;
}

.stats-card .stat-row {
  display: flex;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid var(--border-color);
}

.stats-card .stat-row:last-child {
  border-bottom: none;
}

.stats-card .stat-value {
  font-weight: 700;
}

.contact-card p {
  font-size: 13px;
  color: var(--text-dim);
  margin-bottom: 16px;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px;
  background: var(--bg-dark);
  border: 1px solid var(--border-color);
  font-size: 14px;
}

.changelog-item {
  padding: 12px 0;
  border-bottom: 1px solid var(--border-color);
}

.changelog-item:last-child {
  border-bottom: none;
}

.changelog-item .date {
  font-size: 12px;
  color: var(--text-dim);
}

.changelog-item .version {
  font-size: 12px;
  color: var(--neon-cyan);
  margin-left: 8px;
}

.changelog-item p {
  font-size: 13px;
  margin-top: 4px;
}

.disclaimer-section {
  padding: 60px 0;
}

.disclaimer-box {
  padding: 32px;
  background: rgba(255, 0, 170, 0.05);
  border: 1px solid rgba(255, 0, 170, 0.2);
  text-align: center;
}

.disclaimer-box h3 {
  color: var(--neon-pink);
  margin-bottom: 16px;
}

.disclaimer-box p {
  color: var(--text-dim);
  font-size: 13px;
  line-height: 1.8;
  margin-bottom: 8px;
}

.disclaimer-box .highlight {
  color: var(--neon-pink);
  font-weight: 500;
  margin-top: 16px;
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>