<template>
  <div class="download-page">
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <div class="badge animate-pulse-glow">🎰 首款工具</div>
          <h1>未来预测终端</h1>
          <p class="subtitle">中国体育彩票历史数据分析与趋势预测工具</p>
        </div>
      </div>
    </section>

    <section class="content">
      <div class="container">
        <div class="content-grid">
          <div class="main-info">
            <div class="card screenshot-card">
              <div class="screenshot-placeholder">
                <span>📊</span>
                <p>软件界面预览</p>
              </div>
            </div>

            <div class="features-list card">
              <h2>✨ 核心功能</h2>
              <ul>
                <li>
                  <span class="icon">📈</span>
                  <div>
                    <strong>历史数据分析</strong>
                    <p>支持大乐透、竞彩足球等多种玩法，查看近500期历史数据</p>
                  </div>
                </li>
                <li>
                  <span class="icon">🔥</span>
                  <div>
                    <strong>冷热趋势分析</strong>
                    <p>统计号码/球队出现频率，生成可视化热力图</p>
                  </div>
                </li>
                <li>
                  <span class="icon">⏰</span>
                  <div>
                    <strong>遗漏追踪</strong>
                    <p>计算哪些号码/结果已经很久没有出现，辅助决策</p>
                  </div>
                </li>
                <li>
                  <span class="icon">🤖</span>
                  <div>
                    <strong>智能预测</strong>
                    <p>基于机器学习算法，生成今日/明日推荐方案</p>
                  </div>
                </li>
                <li>
                  <span class="icon">📋</span>
                  <div>
                    <strong>方案分级</strong>
                    <p>保守型/激进型两种策略，满足不同风险偏好</p>
                  </div>
                </li>
              </ul>
            </div>
          </div>

          <div class="sidebar">
            <div class="card download-card">
              <h3>📥 下载安装</h3>
              <div class="version-info">
                <span class="label">当前版本</span>
                <span class="value">v1.0.0</span>
              </div>
              <div class="version-info">
                <span class="label">更新日期</span>
                <span class="value">2026-04-16</span>
              </div>
              <div class="version-info">
                <span class="label">文件大小</span>
                <span class="value">约 45MB</span>
              </div>
              <div class="version-info">
                <span class="label">支持系统</span>
                <span class="value">Windows / Mac</span>
              </div>
              <a href="#" class="btn btn-primary download-btn">
                <span>⬇️</span> 立即下载
              </a>
              <p class="backup-link">网盘备份下载（若链接失效）</p>
            </div>

            <div class="card tech-card">
              <h3>🔧 技术栈</h3>
              <div class="tech-tags">
                <span class="tech-tag">Python 3.11</span>
                <span class="tech-tag">PySide6</span>
                <span class="tech-tag">Pandas</span>
                <span class="tech-tag">NumPy</span>
                <span class="tech-tag">Scikit-learn</span>
                <span class="tech-tag">Matplotlib</span>
              </div>
            </div>

            <div class="card disclaimer-card">
              <h3>⚠️ 重要声明</h3>
              <p>本软件仅供娱乐参考和学习研究使用。彩票本身具有随机性，历史数据分析不能预测未来结果。购买彩票需谨慎，理性消费，中奖与否与软件预测无必然关系。</p>
              <p class="highlight">彩票有风险，购买需谨慎</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
</script>

<style scoped>
.download-page {
  padding-bottom: 60px;
}

.hero {
  padding: 80px 0 60px;
  text-align: center;
  background: linear-gradient(180deg, rgba(0, 240, 255, 0.03) 0%, transparent 100%);
}

.hero-content {
  max-width: 600px;
  margin: 0 auto;
}

.badge {
  display: inline-block;
  padding: 6px 16px;
  font-size: 12px;
  color: var(--neon-pink);
  border: 1px solid var(--neon-pink);
  margin-bottom: 24px;
  letter-spacing: 1px;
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

.content-grid {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 24px;
}

.screenshot-card {
  margin-bottom: 24px;
}

.screenshot-placeholder {
  aspect-ratio: 16 / 10;
  background: var(--bg-dark);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  border: 2px dashed var(--border-color);
}

.screenshot-placeholder span {
  font-size: 64px;
  opacity: 0.5;
}

.screenshot-placeholder p {
  color: var(--text-dim);
  font-size: 14px;
}

.features-list h2 {
  font-size: 20px;
  margin-bottom: 24px;
  color: var(--neon-cyan);
}

.features-list ul {
  list-style: none;
}

.features-list li {
  display: flex;
  gap: 16px;
  padding: 16px 0;
  border-bottom: 1px solid var(--border-color);
}

.features-list li:last-child {
  border-bottom: none;
}

.features-list .icon {
  font-size: 24px;
  flex-shrink: 0;
}

.features-list strong {
  display: block;
  margin-bottom: 4px;
  color: var(--text-main);
}

.features-list p {
  font-size: 13px;
  color: var(--text-dim);
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.download-card h3 {
  font-size: 18px;
  margin-bottom: 20px;
}

.version-info {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid var(--border-color);
}

.version-info .label {
  color: var(--text-dim);
  font-size: 14px;
}

.version-info .value {
  color: var(--neon-cyan);
  font-size: 14px;
}

.download-btn {
  width: 100%;
  justify-content: center;
  margin-top: 20px;
  margin-bottom: 12px;
}

.backup-link {
  text-align: center;
  font-size: 12px;
  color: var(--text-dim);
}

.tech-card h3 {
  font-size: 16px;
  margin-bottom: 16px;
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tech-tag {
  padding: 6px 12px;
  font-size: 12px;
  background: var(--bg-dark);
  border: 1px solid var(--border-color);
  color: var(--text-dim);
}

.disclaimer-card h3 {
  font-size: 16px;
  margin-bottom: 12px;
  color: var(--neon-pink);
}

.disclaimer-card p {
  font-size: 12px;
  color: var(--text-dim);
  line-height: 1.7;
}

.disclaimer-card .highlight {
  margin-top: 12px;
  color: var(--neon-pink);
  font-weight: 500;
}

@media (max-width: 900px) {
  .content-grid {
    grid-template-columns: 1fr;
  }

  .sidebar {
    order: -1;
  }
}
</style>