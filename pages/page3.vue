<template>
  <div class="ucl-table-page">
    <div class="particles" id="particles"></div>
    
    <div class="header-section">
      <h1>UEFA Champions League</h1>
      <p class="season">2025-26 Season</p>
    </div>

    <div class="table-container">
      <table class="standings-table">
        <thead>
          <tr>
            <th class="position-col">#</th>
            <th class="team-col">Team</th>
            <th class="points-col">PTS</th>
            <th class="matches-col">MP</th>
            <th class="results-col">W</th>
            <th class="results-col">L</th>
            <th class="results-col">D</th>
            <th class="goals-col">GF</th>
            <th class="goals-col">GA</th>
            <th class="goals-col">GD</th>
            <th class="form-col">Last 5</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="team in teams" :key="team.id" :class="['team-row', `pos-${team.position}`]">
            <td class="position">{{ team.position }}</td>
            <td class="team-name">
              <div class="team-info">
                {{ team.name }}
              </div>
            </td>
            <td class="points">{{ team.points }}</td>
            <td class="matches">{{ team.played }}</td>
            <td class="wins">{{ team.wins }}</td>
            <td class="losses">{{ team.losses }}</td>
            <td class="draws">{{ team.draws }}</td>
            <td class="goals-for">{{ team.goalsFor }}</td>
            <td class="goals-against">{{ team.goalsAgainst }}</td>
            <td class="goal-difference" :class="{
              positive: team.goalDifference > 0,
              negative: team.goalDifference < 0
            }">
              {{ team.goalDifference > 0 ? '+' : '' }}{{ team.goalDifference }}
            </td>
            <td class="form">
              <div class="form-icons">
                <span v-for="(result, index) in team.last5" :key="index" 
                      :class="['form-icon', `form-${result}`]"
                      :title="getFormTitle(result)">
                  {{ getFormIcon(result) }}
                </span>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="legend">
      <div class="legend-item">
        <div class="qualification cl"></div>
        <span>Round of 16</span>
      </div>
      <div class="legend-item">
        <div class="qualification el"></div>
        <span>Europa League</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UCLTable',
  data() {
    return {
      teams: [
        { id: 1, position: 1, name: 'Bayern Munich', points: 12, played: 4, wins: 4, losses: 0, draws: 0, goalsFor: 14, goalsAgainst: 3, goalDifference: 11, last5: ['W', 'W', 'W', 'W', '-'] },
        { id: 2, position: 2, name: 'Arsenal', points: 12, played: 4, wins: 4, losses: 0, draws: 0, goalsFor: 11, goalsAgainst: 0, goalDifference: 11, last5: ['W', 'W', 'W', 'W', '-'] },
        { id: 3, position: 3, name: 'PSG', points: 9, played: 4, wins: 3, losses: 1, draws: 0, goalsFor: 14, goalsAgainst: 5, goalDifference: 9, last5: ['W', 'W', 'W', 'L', '-'] },
        { id: 4, position: 4, name: 'Inter', points: 9, played: 3, wins: 3, losses: 0, draws: 0, goalsFor: 9, goalsAgainst: 0, goalDifference: 9, last5: ['W', 'W', 'W', '-', '-'] },
        { id: 5, position: 5, name: 'Real Madrid', points: 9, played: 4, wins: 3, losses: 1, draws: 0, goalsFor: 8, goalsAgainst: 2, goalDifference: 6, last5: ['W', 'W', 'W', 'L', '-'] },
        { id: 6, position: 6, name: 'Liverpool', points: 9, played: 4, wins: 3, losses: 1, draws: 0, goalsFor: 9, goalsAgainst: 4, goalDifference: 5, last5: ['W', 'L', 'W', 'W', '-'] },
        { id: 7, position: 7, name: 'Tottenham', points: 8, played: 4, wins: 2, losses: 0, draws: 2, goalsFor: 7, goalsAgainst: 2, goalDifference: 5, last5: ['W', 'D', 'D', 'W', '-'] },
        { id: 8, position: 8, name: 'Borussia Dortmund', points: 7, played: 3, wins: 2, losses: 0, draws: 1, goalsFor: 12, goalsAgainst: 7, goalDifference: 5, last5: ['D', 'W', 'W', '-', '-'] },
        { id: 9, position: 9, name: 'Manchester City', points: 7, played: 3, wins: 2, losses: 0, draws: 1, goalsFor: 6, goalsAgainst: 2, goalDifference: 4, last5: ['W', 'D', 'W', '-', '-'] },
        { id: 10, position: 10, name: 'Chelsea', points: 7, played: 4, wins: 2, losses: 1, draws: 1, goalsFor: 9, goalsAgainst: 6, goalDifference: 3, last5: ['L', 'W', 'W', 'D', '-'] },
        { id: 11, position: 11, name: 'Sporting Lisbon', points: 7, played: 4, wins: 2, losses: 1, draws: 1, goalsFor: 8, goalsAgainst: 5, goalDifference: 3, last5: ['W', 'L', 'W', 'D', '-'] },
        { id: 12, position: 12, name: 'Qarabag', points: 7, played: 4, wins: 2, losses: 1, draws: 1, goalsFor: 8, goalsAgainst: 7, goalDifference: 1, last5: ['W', 'W', 'L', 'D', '-'] },
        { id: 13, position: 13, name: 'Newcastle United', points: 6, played: 3, wins: 2, losses: 1, draws: 0, goalsFor: 8, goalsAgainst: 2, goalDifference: 6, last5: ['L', 'W', 'W', '-', '-'] },
        { id: 14, position: 14, name: 'Barcelona', points: 6, played: 3, wins: 2, losses: 1, draws: 0, goalsFor: 9, goalsAgainst: 4, goalDifference: 5, last5: ['W', 'L', 'W', '-', '-'] },
        { id: 15, position: 15, name: 'Atletico Madrid', points: 6, played: 4, wins: 2, losses: 2, draws: 0, goalsFor: 10, goalsAgainst: 9, goalDifference: 1, last5: ['L', 'W', 'L', 'W', '-'] },
        { id: 16, position: 16, name: 'Galatasaray', points: 6, played: 3, wins: 2, losses: 1, draws: 0, goalsFor: 5, goalsAgainst: 6, goalDifference: -1, last5: ['L', 'W', 'W', '-', '-'] },
        { id: 17, position: 17, name: 'PSV', points: 5, played: 4, wins: 1, losses: 1, draws: 2, goalsFor: 9, goalsAgainst: 7, goalDifference: 2, last5: ['L', 'D', 'W', 'D', '-'] },
        { id: 18, position: 18, name: 'Monaco', points: 5, played: 4, wins: 1, losses: 1, draws: 2, goalsFor: 4, goalsAgainst: 6, goalDifference: -2, last5: ['L', 'D', 'D', 'W', '-'] },
        { id: 19, position: 19, name: 'Pafos FC', points: 5, played: 4, wins: 1, losses: 1, draws: 2, goalsFor: 2, goalsAgainst: 5, goalDifference: -3, last5: ['D', 'L', 'D', 'W', '-'] },
        { id: 20, position: 20, name: 'Atalanta', points: 4, played: 3, wins: 1, losses: 1, draws: 1, goalsFor: 2, goalsAgainst: 5, goalDifference: -3, last5: ['L', 'W', 'D', '-', '-'] },
        { id: 21, position: 21, name: 'Eintracht Frankfurt', points: 4, played: 4, wins: 1, losses: 2, draws: 1, goalsFor: 7, goalsAgainst: 11, goalDifference: -4, last5: ['W', 'L', 'L', 'D', '-'] },
        { id: 22, position: 22, name: 'Napoli', points: 4, played: 4, wins: 1, losses: 2, draws: 1, goalsFor: 4, goalsAgainst: 9, goalDifference: -5, last5: ['L', 'W', 'L', 'D', '-'] },
        { id: 23, position: 23, name: 'Marseille', points: 3, played: 3, wins: 1, losses: 2, draws: 0, goalsFor: 6, goalsAgainst: 4, goalDifference: 2, last5: ['L', 'W', 'L', '-', '-'] },
        { id: 24, position: 24, name: 'Juventus', points: 3, played: 4, wins: 0, losses: 1, draws: 3, goalsFor: 7, goalsAgainst: 8, goalDifference: -1, last5: ['D', 'D', 'L', 'D', '-'] },
        { id: 25, position: 25, name: 'Club Brugge', points: 3, played: 3, wins: 1, losses: 2, draws: 0, goalsFor: 5, goalsAgainst: 7, goalDifference: -2, last5: ['W', 'L', 'L', '-', '-'] },
        { id: 26, position: 26, name: 'Athletic Bilbao', points: 3, played: 3, wins: 1, losses: 2, draws: 0, goalsFor: 4, goalsAgainst: 7, goalDifference: -3, last5: ['L', 'L', 'W', '-', '-'] },
        { id: 27, position: 27, name: 'Saint-Gilloise', points: 3, played: 4, wins: 1, losses: 3, draws: 0, goalsFor: 4, goalsAgainst: 12, goalDifference: -8, last5: ['W', 'L', 'L', 'L', '-'] },
        { id: 28, position: 28, name: 'Bodo/Glimt', points: 2, played: 4, wins: 0, losses: 2, draws: 2, goalsFor: 5, goalsAgainst: 8, goalDifference: -3, last5: ['D', 'D', 'L', 'L', '-'] },
        { id: 29, position: 29, name: 'Bayer Leverkusen', points: 2, played: 3, wins: 0, losses: 1, draws: 2, goalsFor: 5, goalsAgainst: 10, goalDifference: -5, last5: ['D', 'D', 'L', '-', '-'] },
        { id: 30, position: 30, name: 'Slavia Prague', points: 2, played: 4, wins: 0, losses: 2, draws: 2, goalsFor: 2, goalsAgainst: 8, goalDifference: -6, last5: ['D', 'L', 'D', 'L', '-'] },
        { id: 31, position: 31, name: 'Olympiacos', points: 2, played: 4, wins: 0, losses: 2, draws: 2, goalsFor: 2, goalsAgainst: 9, goalDifference: -7, last5: ['D', 'L', 'L', 'D', '-'] },
        { id: 32, position: 32, name: 'Villarreal', points: 1, played: 4, wins: 0, losses: 3, draws: 1, goalsFor: 2, goalsAgainst: 6, goalDifference: -4, last5: ['L', 'D', 'L', 'L', '-'] },
        { id: 33, position: 33, name: 'Copenhagen', points: 1, played: 4, wins: 0, losses: 3, draws: 1, goalsFor: 4, goalsAgainst: 12, goalDifference: -8, last5: ['D', 'L', 'L', 'L', '-'] },
        { id: 34, position: 34, name: 'Kairat Almaty', points: 1, played: 3, wins: 0, losses: 2, draws: 1, goalsFor: 1, goalsAgainst: 9, goalDifference: -8, last5: ['L', 'L', 'D', '-', '-'] },
        { id: 35, position: 35, name: 'Benfica', points: 0, played: 3, wins: 0, losses: 3, draws: 0, goalsFor: 2, goalsAgainst: 7, goalDifference: -5, last5: ['L', 'L', 'L', '-', '-'] },
        { id: 36, position: 36, name: 'Ajax', points: 0, played: 3, wins: 0, losses: 3, draws: 0, goalsFor: 1, goalsAgainst: 11, goalDifference: -10, last5: ['L', 'L', 'L', '-', '-'] }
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
    },
    getFormIcon(result) {
      switch(result) {
        case 'W': return '✓';
        case 'D': return '=';
        case 'L': return '✕';
        default: return '•';
      }
    },
    getFormTitle(result) {
      switch(result) {
        case 'W': return 'Win';
        case 'D': return 'Draw';
        case 'L': return 'Loss';
        default: return 'Not played';
      }
    }
  }
}
</script>

<style scoped>
.ucl-table-page {
  background-color: #000;
  min-height: 100vh;
  padding: 40px 20px;
  position: relative;
  overflow-x: auto;
  color: white;
}

.ucl-table-page::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 10% 20%, rgba(0, 70, 140, 0.8) 0%, transparent 50%),
    radial-gradient(circle at 90% 80%, rgba(0, 50, 120, 0.6) 0%, transparent 50%),
    radial-gradient(circle at 50% 50%, rgba(0, 40, 100, 0.4) 0%, transparent 50%);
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

.header-section {
  text-align: center;
  margin-bottom: 40px;
}

h1 {
  font-size: 3rem;
  margin-bottom: 10px;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: white;
}

.season {
  font-size: 1.3rem;
  opacity: 0.8;
  margin-bottom: 25px;
  color: white;
}

.navigation {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.nav-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 12px 24px;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9rem;
  font-weight: 500;
}

.nav-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

.nav-btn.active {
  background: rgba(255, 255, 255, 0.3);
  color: white;
  font-weight: 600;
}

.table-container {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 30px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 
    0 0 0 1px rgba(255, 255, 255, 0.1),
    0 0 30px rgba(255, 255, 255, 0.1);
  margin-bottom: 30px;
}

.standings-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
  min-width: 1000px;
}

.standings-table th {
  background: rgba(255, 255, 255, 0.1);
  padding: 15px 8px;
  text-align: center;
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.8rem;
  letter-spacing: 0.5px;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2);
  color: white;
}

.team-col {
  text-align: left;
  padding-left: 20px !important;
}

.position-col {
  width: 50px;
}

.points-col {
  background: rgba(255, 255, 255, 0.2) !important;
  font-weight: 700 !important;
}

.matches-col, .results-col {
  width: 45px;
}

.goals-col {
  width: 50px;
}

.form-col {
  width: 150px;
}

.team-row {
  transition: all 0.3s ease;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  color: white;
}

.team-row:hover {
  background: rgba(255, 255, 255, 0.03);
}

.pos-1, .pos-2, .pos-3, .pos-4, .pos-5, .pos-6, .pos-7, .pos-8 {
  background: linear-gradient(90deg, rgba(255, 255, 255, 0.1), transparent);
}

.pos-9, .pos-10, .pos-11, .pos-12, .pos-13, .pos-14, .pos-15, .pos-16 {
  background: linear-gradient(90deg, rgba(255, 255, 255, 0.05), transparent);
}

.position {
  font-weight: 700;
  text-align: center;
  color: white;
}

.team-name {
  padding: 12px 8px 12px 20px;
  text-align: left;
  font-weight: 500;
  color: white;
}

.team-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.team-logo {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.standings-table td {
  padding: 12px 8px;
  text-align: center;
  font-weight: 500;
  color: white;
}

.points {
  font-weight: 700;
  font-size: 1rem;
  color: white;
}

.wins, .draws, .losses, .goals-for, .goals-against {
  color: white;
}

.goal-difference.positive, .goal-difference.negative {
  font-weight: 700;
  color: white;
}

.form-icons {
  display: flex;
  justify-content: center;
  gap: 4px;
}

.form-icon {
  width: 20px;
  height: 20px;
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7rem;
  font-weight: 600;
  color: black;
}

.form-W {
  background: #00ff1e;
}

.form-D {
  background: #647072;
}

.form-L {
  background: #ff0101;
}

.form-icon:not(.form-W):not(.form-D):not(.form-L) {
  background: rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.5);
}

.legend {
  display: flex;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9rem;
  opacity: 0.8;
  color: white;
}

.qualification {
  width: 15px;
  height: 15px;
  border-radius: 3px;
}

.cl {
  background: linear-gradient(45deg, #ffffff, #cccccc);
}

.el {
  background: linear-gradient(45deg, #cccccc, #999999);
}

@media (max-width: 768px) {
  .ucl-table-page {
    padding: 20px 10px;
  }
  
  h1 {
    font-size: 2rem;
  }
  
  .navigation {
    gap: 10px;
  }
  
  .nav-btn {
    padding: 10px 16px;
    font-size: 0.8rem;
  }
  
  .table-container {
    padding: 20px 15px;
  }
  
  .standings-table {
    font-size: 0.8rem;
  }
  
  .team-name {
    padding: 10px 6px 10px 15px;
  }
  
  .standings-table th,
  .standings-table td {
    padding: 10px 6px;
  }
}
</style>