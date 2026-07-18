<script setup>
import { ref, computed } from 'vue'

const projects = [
  {
    title: 'Poké Projet',
    slug: 'poke_proj',
    category: 'app',
    description: 'Application autour de l\'univers Pokémon — logique métier, structure de données, interface soignée.',
    techs: ['Python', 'Interface', 'API'],
    accent: '#f59e0b',
    icon: '🐍',
    url: 'https://github.com/EthanRTZ/poke_proj'
  },
  {
    title: 'PokeUnit',
    slug: 'PokeUnit',
    category: 'game',
    description: 'Jeu Pokémon développé sous Unity — mécaniques de combat, système d\'unités, gameplay tour par tour.',
    techs: ['Unity', 'C#', 'Game design'],
    accent: '#a855f7',
    icon: '🎮',
    url: 'https://github.com/EthanRTZ/PokeUnit'
  },
  {
    title: 'FPSUnity',
    slug: 'FPSUnity',
    category: 'game',
    description: 'Prototype de FPS en Unity — physique, contrôleur joueur, système d\'armes et environnement 3D.',
    techs: ['Unity', 'C#', '3D'],
    accent: '#ec4899',
    icon: '🔫',
    url: 'https://github.com/EthanRTZ/FPSUnity'
  },
  {
    title: 'SAE 2.126',
    slug: 'SAE_2.126',
    category: 'school',
    description: 'Projet universitaire Java — Situation d\'Apprentissage et d\'Évaluation, travail en équipe avec Git.',
    techs: ['Java', 'POO', 'Git'],
    accent: '#22d3ee',
    icon: '☕',
    url: 'https://github.com/EthanRTZ/SAE_2.126'
  },
  {
    title: 'Ce portfolio',
    slug: 'portfolio',
    category: 'web',
    description: 'Le site que vous parcourez — Vue 3, Vite, animations sur-mesure, design responsive.',
    techs: ['Vue 3', 'Vite', 'CSS'],
    accent: '#6366f1',
    icon: '💼',
    url: 'https://github.com/EthanRTZ'
  }
]

const filters = [
  { key: 'all', label: 'Tous' },
  { key: 'web', label: 'Web' },
  { key: 'app', label: 'Applis' },
  { key: 'game', label: 'Jeux' },
  { key: 'school', label: 'École' }
]

const active = ref('all')

const filtered = computed(() =>
  active.value === 'all' ? projects : projects.filter((p) => p.category === active.value)
)
</script>

<template>
  <section id="projects" class="section">
    <div class="container">
      <div class="head">
        <div class="section-label reveal">Réalisations</div>
        <h2 class="section-title reveal">
          Quelques <span class="gradient-text">projets</span> à mon actif
        </h2>
        <p class="section-subtitle reveal">
          Une sélection issue de mes travaux personnels et universitaires, disponibles sur GitHub.
        </p>
      </div>

      <div class="filters reveal">
        <button
          v-for="f in filters"
          :key="f.key"
          class="filter"
          :class="{ active: active === f.key }"
          @click="active = f.key"
        >
          {{ f.label }}
        </button>
      </div>

      <transition-group name="grid" tag="div" class="projects-grid">
        <a
          v-for="(p, i) in filtered"
          :key="p.slug"
          :href="p.url"
          target="_blank"
          rel="noopener"
          class="project-card"
          :style="{ '--accent-color': p.accent, transitionDelay: `${i * 0.05}s` }"
        >
          <div class="project-visual">
            <span class="project-emoji">{{ p.icon }}</span>
            <div class="project-glow"></div>
          </div>
          <div class="project-body">
            <div class="project-head">
              <h3>{{ p.title }}</h3>
              <svg class="arrow" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <line x1="7" y1="17" x2="17" y2="7"/><polyline points="7 7 17 7 17 17"/>
              </svg>
            </div>
            <p>{{ p.description }}</p>
            <div class="techs">
              <span v-for="t in p.techs" :key="t" class="tech">{{ t }}</span>
            </div>
          </div>
        </a>
      </transition-group>

      <div class="see-all reveal">
        <a href="https://github.com/EthanRTZ" target="_blank" rel="noopener" class="btn btn-ghost">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .3a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2c-3.3.7-4-1.6-4-1.6-.6-1.4-1.4-1.8-1.4-1.8-1.1-.7.1-.7.1-.7 1.2.1 1.9 1.2 1.9 1.2 1.1 1.9 2.9 1.4 3.6 1 .1-.8.4-1.4.8-1.7-2.7-.3-5.5-1.3-5.5-6 0-1.2.5-2.3 1.3-3.1-.2-.4-.6-1.6 0-3.2 0 0 1-.3 3.3 1.2a11.5 11.5 0 0 1 6 0C17.3 4.7 18.3 5 18.3 5c.6 1.6.2 2.8 0 3.2.8.8 1.3 1.9 1.3 3.1 0 4.6-2.8 5.6-5.5 5.9.4.4.8 1.1.8 2.2v3.3c0 .3.2.7.8.6A12 12 0 0 0 12 .3"/></svg>
          Voir tous mes repos sur GitHub
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.head { max-width: 720px; margin-bottom: 40px; }

.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 40px;
}
.filter {
  padding: 10px 18px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 100px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-muted);
  transition: all 0.2s var(--ease);
}
.filter:hover { color: var(--text); border-color: var(--border-strong); }
.filter.active {
  background: var(--gradient);
  color: white;
  border-color: transparent;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.35);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 24px;
}

.project-card {
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  transition: all 0.35s var(--ease);
  position: relative;
}
.project-card:hover {
  transform: translateY(-6px);
  border-color: var(--accent-color);
  box-shadow: 0 20px 60px color-mix(in oklab, var(--accent-color) 25%, transparent);
}
.project-card:hover .arrow { transform: translate(3px, -3px); color: var(--accent-color); }
.project-card:hover .project-glow { opacity: 1; transform: scale(1.1); }

.project-visual {
  height: 140px;
  position: relative;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, color-mix(in oklab, var(--accent-color) 18%, transparent), transparent);
  border-bottom: 1px solid var(--border);
  overflow: hidden;
}
.project-emoji {
  font-size: 56px;
  position: relative;
  z-index: 1;
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.3));
}
.project-glow {
  position: absolute;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: radial-gradient(circle, color-mix(in oklab, var(--accent-color) 50%, transparent), transparent 70%);
  filter: blur(30px);
  opacity: 0.5;
  transition: all 0.5s var(--ease);
}

.project-body { padding: 24px; flex: 1; display: flex; flex-direction: column; }

.project-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 10px;
}
.project-head h3 {
  margin: 0;
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -0.01em;
}
.arrow {
  color: var(--text-dim);
  transition: all 0.3s var(--ease);
  flex-shrink: 0;
}

.project-body p {
  color: var(--text-muted);
  font-size: 14.5px;
  line-height: 1.6;
  margin: 0 0 20px;
  flex: 1;
}

.techs { display: flex; flex-wrap: wrap; gap: 6px; }
.tech {
  padding: 5px 10px;
  background: var(--bg-alt);
  border: 1px solid var(--border);
  border-radius: 6px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: var(--text-muted);
}

.see-all { text-align: center; margin-top: 50px; }

/* Grid transitions */
.grid-move, .grid-enter-active, .grid-leave-active {
  transition: all 0.4s var(--ease);
}
.grid-enter-from, .grid-leave-to {
  opacity: 0;
  transform: scale(0.9);
}
.grid-leave-active { position: absolute; }
</style>
