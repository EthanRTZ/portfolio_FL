<script setup>
const groups = [
  {
    title: 'Front-end',
    color: '#6366f1',
    items: ['Vue.js', 'Vuetify', 'JavaScript', 'HTML5', 'CSS3', 'Figma']
  },
  {
    title: 'Back-end',
    color: '#ec4899',
    items: ['Node.js', 'Express.js', 'Python', 'Flask', 'Java']
  },
  {
    title: 'Bases de données',
    color: '#22d3ee',
    items: ['PostgreSQL', 'MySQL', 'SQL']
  },
  {
    title: 'Jeux & création',
    color: '#a855f7',
    items: ['Unity', 'C#', 'Krita', 'Canva']
  },
  {
    title: 'Outils & workflow',
    color: '#f59e0b',
    items: ['Git', 'GitHub', 'Linux', 'VS Code']
  }
]
</script>

<template>
  <section id="skills" class="section">
    <div class="container">
      <div class="head">
        <div class="section-label reveal">Ma boîte à outils</div>
        <h2 class="section-title reveal">
          Les <span class="gradient-text">technologies</span> que je manipule
        </h2>
        <p class="section-subtitle reveal">
          Une stack polyvalente, choisie et affinée au fil des projets d'école et personnels.
        </p>
      </div>

      <div class="skills-grid">
        <div
          v-for="(g, i) in groups"
          :key="g.title"
          class="skill-group reveal"
          :style="{ transitionDelay: `${i * 0.06}s`, '--group-color': g.color }"
        >
          <h3>
            <span class="dot" :style="{ background: g.color }"></span>
            {{ g.title }}
          </h3>
          <div class="chips">
            <span v-for="item in g.items" :key="item" class="chip">{{ item }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.head { max-width: 720px; margin-bottom: 60px; }

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.skill-group {
  padding: 28px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: all 0.3s var(--ease);
  position: relative;
}
.skill-group:hover {
  transform: translateY(-4px);
  border-color: var(--group-color);
  background: var(--surface-hover);
  box-shadow: 0 12px 40px color-mix(in oklab, var(--group-color) 20%, transparent);
}

.skill-group h3 {
  margin: 0 0 20px;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: -0.01em;
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: 'JetBrains Mono', monospace;
  text-transform: uppercase;
}
.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  box-shadow: 0 0 12px currentColor;
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.chip {
  padding: 8px 14px;
  background: var(--bg-alt);
  border: 1px solid var(--border);
  border-radius: 100px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-muted);
  transition: all 0.2s var(--ease);
  cursor: default;
}
.chip:hover {
  color: var(--text);
  border-color: var(--group-color);
  transform: translateY(-2px);
  background: color-mix(in oklab, var(--group-color) 10%, var(--bg-alt));
}
</style>
