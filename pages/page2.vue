<template>
  <div class="stats-page">
    <div class="particles" id="particles"></div>
    
    <h1>Top Football Players Stats</h1>
    <p class="subtitle">Last Season Performance</p>

    <div class="table-container">
      <table>
        <thead>
          <tr>
            <th class="player-col">Player</th>
            <th>Goals</th>
            <th>Assists</th>
            <th>Matches</th>
            <th>Rating</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(player, index) in players" :key="player.id" :class="`player-row player-${index + 1}`">
            <td class="player-name">{{ player.name }}</td>
            <td class="stat-goals">{{ player.goals }}</td>
            <td class="stat-assists">{{ player.assists }}</td>
            <td class="stat-matches">{{ player.matches }}</td>
            <td class="stat-rating">
              <div class="rating-value">{{ player.rating }}</div>
              <div class="rating-bar">
                <div class="rating-fill" :style="{ width: player.rating + '%' }"></div>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PlayerStats',
  data() {
    return {
      players: [
        { id: 1, name: 'Lionel Messi', goals: 38, assists: 23, matches: 48, rating: 94 },
        { id: 2, name: 'Cristiano Ronaldo', goals: 44, assists: 9, matches: 52, rating: 89 },
        { id: 3, name: 'Kylian Mbappé', goals: 41, assists: 13, matches: 50, rating: 91 },
        { id: 4, name: 'Erling Haaland', goals: 52, assists: 8, matches: 53, rating: 93 },
        { id: 5, name: 'Lamine Yamal', goals: 7, assists: 11, matches: 42, rating: 86 },
        { id: 6, name: 'Raphinha', goals: 12, assists: 15, matches: 45, rating: 87 },
        { id: 7, name: 'Ousmane Dembélé', goals: 8, assists: 18, matches: 38, rating: 88 },
        { id: 8, name: 'Mohamed Salah', goals: 25, assists: 14, matches: 44, rating: 90 }
      ]
    }
  },
  mounted() {
    this.createParticles();
  },
  methods: {
    createParticles() {
      const particlesContainer = document.getElementById('particles');
      if (!particlesContainer) return;
      
      const particleCount = 25;
      
      for (let i = 0; i < particleCount; i++) {
        const particle = document.createElement('div');
        particle.classList.add('particle');
        
        const size = Math.random() * 4 + 1;
        particle.style.width = `${size}px`;
        particle.style.height = `${size}px`;
        particle.style.left = `${Math.random() * 100}vw`;
        particle.style.top = `${Math.random() * 100}vh`;
        particle.style.animationDelay = `${Math.random() * 15}s`;
        particle.style.animationDuration = `${15 + Math.random() * 10}s`;
        
        particlesContainer.appendChild(particle);
      }
    }
  }
}
</script>

<style scoped>
.stats-page {
  background-color: #000;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  position: relative;
  overflow: hidden;
  color: white;
}

.stats-page::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 10% 20%, rgba(40, 40, 80, 0.8) 0%, transparent 50%),
    radial-gradient(circle at 90% 80%, rgba(80, 40, 40, 0.6) 0%, transparent 50%),
    radial-gradient(circle at 50% 50%, rgba(30, 30, 60, 0.4) 0%, transparent 50%);
  z-index: -1;
}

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
  animation: float 20s infinite linear;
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
  font-size: 3.5rem;
  margin-bottom: 10px;
  text-align: center;
  text-transform: uppercase;
  letter-spacing: 3px;
  position: relative;
  color: white;
}

h1::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 150px;
  height: 3px;
  background: linear-gradient(90deg, transparent, white, transparent);
}

.subtitle {
  font-size: 1.2rem;
  opacity: 0.8;
  margin-bottom: 40px;
  letter-spacing: 1px;
}

.table-container {
  width: 90%;
  max-width: 1000px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 30px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 
    0 0 0 1px rgba(255, 255, 255, 0.1),
    0 0 30px rgba(255, 255, 255, 0.1),
    0 0 60px rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
}

.table-container:hover {
  box-shadow: 
    0 0 0 1px rgba(255, 255, 255, 0.2),
    0 0 40px rgba(255, 255, 255, 0.15),
    0 0 80px rgba(255, 255, 255, 0.1);
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 16px;
}

th {
  background: rgba(255, 255, 255, 0.1);
  padding: 20px 15px;
  text-align: center;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
  font-size: 0.9rem;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2);
}

.player-col {
  text-align: left;
  padding-left: 30px;
}

.player-row {
  transition: all 0.3s ease;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.player-row:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(5px);
}

.player-row:last-child {
  border-bottom: none;
}

.player-name {
  padding: 20px 15px 20px 30px;
  text-align: left;
  font-weight: 600;
  font-size: 1.1rem;
}

td {
  padding: 20px 15px;
  text-align: center;
  font-weight: 500;
}

.stat-goals {
  color: #ff6b6b;
  font-weight: 700;
  font-size: 1.2rem;
}

.stat-assists {
  color: #4ecdc4;
  font-weight: 700;
  font-size: 1.2rem;
}

.stat-matches {
  color: #45b7d1;
  font-weight: 600;
}

.stat-rating {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.rating-value {
  font-weight: 700;
  font-size: 1.1rem;
}

.rating-bar {
  width: 80px;
  height: 6px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 3px;
  overflow: hidden;
}

.rating-fill {
  height: 100%;
  background: linear-gradient(90deg, #ffd89b, #19547b);
  border-radius: 3px;
  transition: width 1s ease;
}

@media (max-width: 768px) {
  h1 {
    font-size: 2.5rem;
  }
  
  .table-container {
    width: 95%;
    padding: 20px 15px;
  }
  
  .player-name {
    padding: 15px 10px 15px 20px;
  }
  
  th, td {
    padding: 15px 10px;
  }
}
</style>