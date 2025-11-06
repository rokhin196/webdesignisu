<template>
  <div class="minimal-news">
    <!-- Главный баннер -->
    <div class="hero-section">
      <img src="/assets/images/messi.webp" alt="Messi" class="hero-img left-img" />
      
      <div class="hero-title">
        <h1>FOOTBALL</h1>
        <h2>NEWS</h2>
      </div>

      <img src="/assets/images/ronaldo.webp" alt="Ronaldo" class="hero-img right-img" />
    </div>

    <!-- Новости -->
    <main class="main-content">
      <div class="container">

        <div class="news-grid">
          <article class="news-card">
            <div class="card-header">
              <span class="card-category">HIGHLIGHTS</span>
              <span class="card-time">LATEST</span>
            </div>
            <h3 class="card-title">Best Goals & Moments</h3>
            <p class="card-excerpt">Stunning strikes, incredible saves, and unforgettable moments from top matches. HD quality with multiple angles.</p>
          </article>

          <article class="news-card">
            <div class="card-header">
              <span class="card-category">STATISTICS</span>
              <span class="card-time">REAL-TIME</span>
            </div>
            <h3 class="card-title">Championship Analytics</h3>
            <p class="card-excerpt">Detailed team and player statistics. League tables, form guides, and advanced metrics for true football enthusiasts.</p>
          </article>

          <article class="news-card">
            <div class="card-header">
              <span class="card-category">PLAYERS</span>
              <span class="card-time">IN-DEPTH</span>
            </div>
            <h3 class="card-title">Top Performers Analysis</h3>
            <p class="card-excerpt">Comprehensive player statistics, performance ratings, and transfer news. Track your favorite stars across all competitions.</p>
          </article>

          <article class="news-card">
            <div class="card-header">
              <span class="card-category">MATCHES</span>
              <span class="card-time">LIVE</span>
            </div>
            <h3 class="card-title">Live Results & Fixtures</h3>
            <p class="card-excerpt">Real-time scores, upcoming fixtures, and match predictions. Never miss a game with our comprehensive schedule.</p>
          </article>

          <article class="news-card">
            <div class="card-header">
              <span class="card-category">TACTICS</span>
              <span class="card-time">EXPERT</span>
            </div>
            <h3 class="card-title">Strategic Breakdowns</h3>
            <p class="card-excerpt">Formation analysis, tactical insights, and coaching strategies. Understand the game at a deeper level.</p>
          </article>

          <article class="news-card">
            <div class="card-header">
              <span class="card-category">TRANSFERS</span>
              <span class="card-time">BREAKING</span>
            </div>
            <h3 class="card-title">Transfer Market Updates</h3>
            <p class="card-excerpt">Rumors, confirmed deals, and market analysis. Stay ahead of all player movements and club strategies.</p>
          </article>
        </div>        
      </div>
    </main>

    <!-- Футер -->
    <footer class="main-footer">
      <div class="container">
        <div class="footer-bottom">
          <p>&copy; 2025 Football News. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'IndexPage',
  head() {
    return {
      title: 'Football News - Minimal Football Coverage',
      meta: [
        {
          hid: 'description',
          name: 'description',
          content: 'Best goals, championship statistics, player analytics and live football updates'
        }
      ]
    }
  }
}
</script>

<style scoped>
.minimal-news {
  min-height: 100vh;
  background: #000000;
  color: #ffffff;
  font-family: 'Inter', 'Arial', sans-serif;
  line-height: 1.6;
}

/* Новый баннер */
.hero-section {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 40px;
  margin-top: 60px;
  text-align: center;
}

.hero-title h1, .hero-title h2 {
  font-size: 64px;
  font-weight: 700;
  margin: 0;
  line-height: 1;
  color: #fff;
}

.hero-img {
  width: 300px;
  height: auto;
  object-fit: contain;
  border-radius: 22px;
  filter: brightness(0.9) contrast(1.05);
  transition: all 0.4s ease;
  position: relative;
}

/* Фон-ореол за игроками */
.hero-img::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(circle, rgba(255,255,255,0.18), transparent 70%);
  z-index: -1;
  transform: scale(1.45);
}

/* Hover эффект */
.hero-img:hover {
  filter: brightness(1.15) contrast(1.15);
  transform: scale(1.06);
  box-shadow: 0 0 35px rgba(255,255,255,0.25);
}

/* Лёгкий glow у заголовка */
.hero-title h1, .hero-title h2 {
  text-shadow: 0 0 15px rgba(255,255,255,0.2);
}


.left-img {
  animation: fadeInLeft 2s ease;
}

.right-img {
  animation: fadeInRight 2s ease;
}

@keyframes fadeInLeft {
  from { opacity: 0; transform: translateX(-40px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes fadeInRight {
  from { opacity: 0; transform: translateX(40px); }
  to { opacity: 1; transform: translateX(0); }
}

/* Основной стиль */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.main-content {
  padding: 4rem 0;
}

.news-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 4rem;
}

.news-card {
  padding: 2rem;
  border: 1px solid #222;
  transition: all 0.3s ease;
  background: #0a0a0a;
  height: 100%;
}

.news-card:hover {
  border-color: #333;
  transform: translateY(-2px);
}

.card-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
  font-size: 0.8rem;
  text-transform: uppercase;
}

.card-title {
  font-size: 1.3rem;
  margin: 0 0 1rem 0;
  color: #fff;
}

.card-excerpt {
  color: #888;
}

.main-footer {
  background: #0a0a0a;
  padding: 3rem 0 1rem;
  border-top: 1px solid #222;
  text-align: center;
}

/* Адаптивность */
@media (max-width: 768px) {
  .hero-section {
    flex-direction: column;
    gap: 20px;
  }
  .hero-title h1, .hero-title h2 {
    font-size: 40px;
  }
}
</style>
