<template>
  <div class="video-page">
    <div class="particles" id="particles"></div>
    
    <h1>Football Highlights</h1>
    
    <div class="video-container">
      <video controls autoplay muted loop width="800">
        <source src="/videos/messi highlights.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
      <div class="video-overlay"></div>
    </div>
    
    <div class="controls-info">
      Use controls to play, pause, adjust volume and seek through the video
    </div>
    
    <div class="player-stats">
      <div class="stat">
        <div class="stat-value">672</div>
        <div class="stat-label">GOALS</div>
      </div>
      <div class="stat">
        <div class="stat-value">291</div>
        <div class="stat-label">ASSISTS</div>
      </div>
      <div class="stat">
        <div class="stat-value">7</div>
        <div class="stat-label">BALLON D'OR</div>
      </div>
      <div class="stat">
        <div class="stat-value">35</div>
        <div class="stat-label">TROPHIES</div>
      </div>
    </div>
    
    <div class="match-info">
      <h2>LIONEL MESSI - CAREER HIGHLIGHTS</h2>
      <p>Experience the magic of one of football's greatest legends. This compilation showcases extraordinary goals, mesmerizing dribbles, and game-changing moments from throughout his illustrious career.</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FootballHighlights',
  mounted() {
    this.createParticles();
  },
  methods: {
    createParticles() {
      const particlesContainer = document.getElementById('particles');
      if (!particlesContainer) return;
      
      const particleCount = 30;
      
      for (let i = 0; i < particleCount; i++) {
        const particle = document.createElement('div');
        particle.classList.add('particle');
        
        // Случайный размер
        const size = Math.random() * 5 + 1;
        particle.style.width = `${size}px`;
        particle.style.height = `${size}px`;
        
        // Случайная позиция
        particle.style.left = `${Math.random() * 100}vw`;
        particle.style.top = `${Math.random() * 100}vh`;
        
        // Случайная задержка анимации
        particle.style.animationDelay = `${Math.random() * 15}s`;
        
        // Случайная продолжительность анимации
        particle.style.animationDuration = `${15 + Math.random() * 10}s`;
        
        particlesContainer.appendChild(particle);
      }
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: #000;
  color: #fff;
  overflow-x: hidden;
}

.video-page {
  background-color: #000;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  position: relative;
  overflow: hidden;
}

/* Анимированный фон с градиентами */
.video-page::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 20% 80%, rgba(30, 30, 60, 0.8) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(60, 30, 30, 0.6) 0%, transparent 50%),
    radial-gradient(circle at 40% 40%, rgba(20, 20, 40, 0.4) 0%, transparent 50%);
  z-index: -1;
}

/* Анимированные частицы */
.particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

.particle {
  position: absolute;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float 15s infinite linear;
}

@keyframes float {
  0% {
    transform: translateY(0) translateX(0);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) translateX(100px);
    opacity: 0;
  }
}

h1 {
  font-size: 4rem;
  margin-bottom: 40px;
  text-align: center;
  text-transform: uppercase;
  letter-spacing: 3px;
  position: relative;
  color: white;
}

h1::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 2px;
  background: white;
}

.video-container {
  position: relative;
  width: 800px;
  max-width: 90vw;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 
    0 0 0 2px rgba(255, 255, 255, 0.3),
    0 0 30px rgba(255, 255, 255, 0.4),
    0 0 60px rgba(255, 255, 255, 0.3),
    0 0 100px rgba(255, 255, 255, 0.2);
  transition: all 0.4s ease;
  animation: glow-pulse 3s ease-in-out infinite;
}

.video-container::before {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  right: -4px;
  bottom: -4px;
  border-radius: 19px;
  background: linear-gradient(45deg, 
    rgba(255, 255, 255, 0.6), 
    rgba(255, 255, 255, 0.3), 
    rgba(255, 255, 255, 0.6));
  z-index: -1;
  opacity: 0.7;
  filter: blur(15px);
  transition: all 0.4s ease;
}

@keyframes glow-pulse {
  0%, 100% {
    box-shadow: 
      0 0 0 2px rgba(255, 255, 255, 0.3),
      0 0 30px rgba(255, 255, 255, 0.4),
      0 0 60px rgba(255, 255, 255, 0.3),
      0 0 100px rgba(255, 255, 255, 0.2);
  }
  50% {
    box-shadow: 
      0 0 0 2px rgba(255, 255, 255, 0.4),
      0 0 40px rgba(255, 255, 255, 0.6),
      0 0 80px rgba(255, 255, 255, 0.5),
      0 0 120px rgba(255, 255, 255, 0.3);
  }
}

.video-container:hover {
  transform: scale(1.02);
  animation: none;
  box-shadow: 
    0 0 0 3px rgba(255, 255, 255, 0.6),
    0 0 50px rgba(255, 255, 255, 0.8),
    0 0 100px rgba(255, 255, 255, 0.6),
    0 0 150px rgba(255, 255, 255, 0.4),
    0 0 200px rgba(255, 255, 255, 0.2);
}

.video-container:hover::before {
  opacity: 1;
  filter: blur(20px);
  background: linear-gradient(45deg, 
    rgba(255, 255, 255, 0.8), 
    rgba(255, 255, 255, 0.5), 
    rgba(255, 255, 255, 0.8));
}

video {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 15px;
}

.video-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, 
    rgba(0,0,0,0.3) 0%, 
    transparent 20%, 
    transparent 80%, 
    rgba(0,0,0,0.3) 100%);
  pointer-events: none;
  border-radius: 15px;
}

.controls-info {
  margin-top: 20px;
  text-align: center;
  color: white;
  font-size: 0.9rem;
  opacity: 0.8;
}

.player-stats {
  display: flex;
  justify-content: space-around;
  width: 800px;
  max-width: 90vw;
  margin-top: 40px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.stat {
  text-align: center;
}

.stat-value {
  font-size: 2rem;
  font-weight: bold;
  color: white;
}

.stat-label {
  font-size: 0.8rem;
  color: white;
  margin-top: 5px;
  opacity: 0.8;
}

.match-info {
  margin-top: 30px;
  text-align: center;
  max-width: 600px;
}

.match-info h2 {
  font-size: 1.5rem;
  margin-bottom: 10px;
  color: white;
}

.match-info p {
  color: white;
  line-height: 1.6;
  opacity: 0.9;
}

/* Адаптивность */
@media (max-width: 768px) {
  h1 {
    font-size: 2.5rem;
  }
  
  .player-stats {
    flex-direction: column;
    gap: 20px;
  }
  
  .video-container {
    box-shadow: 
      0 0 0 2px rgba(255, 255, 255, 0.3),
      0 0 20px rgba(255, 255, 255, 0.4),
      0 0 40px rgba(255, 255, 255, 0.3),
      0 0 70px rgba(255, 255, 255, 0.2);
  }
  
  .video-container:hover {
    box-shadow: 
      0 0 0 3px rgba(255, 255, 255, 0.6),
      0 0 30px rgba(255, 255, 255, 0.7),
      0 0 60px rgba(255, 255, 255, 0.5),
      0 0 100px rgba(255, 255, 255, 0.3);
  }
}
</style>