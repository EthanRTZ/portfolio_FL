<script setup>
const highlights = [
  {
    icon: '🎓',
    title: 'BUT Informatique',
    text: '2ᵉ année en cours — formation solide en algorithmique, développement web, bases de données et gestion de projet.'
  },
  {
    icon: '💼',
    title: 'Approche freelance',
    text: 'Écoute du besoin, devis clair, livraison dans les délais. Je m\'engage sur des projets à taille humaine.'
  },
  {
    icon: '🚀',
    title: 'Toujours en veille',
    text: 'J\'apprends en continu — actuellement Vue.js, Node.js et C#. La curiosité, c\'est mon carburant.'
  }
]
</script>

<template>
  <section id="about" class="section">
    <div class="container">
      <div class="grid">
        <div class="left">
          <div class="section-label reveal">À propos</div>
          <h2 class="section-title reveal">
            Un développeur <span class="gradient-text">polyvalent</span><br />
            au service de vos idées
          </h2>
          <p class="lead reveal">
            Passionné par le code depuis mes débuts, je conçois des solutions numériques adaptées aux
            besoins réels. Que vous soyez artisan, entrepreneur, PME ou porteur d'un projet ambitieux,
            j'apporte le même sérieux et la même curiosité à chaque mission.
          </p>
          <p class="lead reveal">
            Mon parcours en <strong>BUT Informatique</strong> me donne des bases académiques solides,
            complétées par des projets personnels — développement web, applications, jeux Unity — qui
            me permettent d'aborder chaque défi avec une vision d'ensemble.
          </p>

          <div class="quick-facts reveal">
            <div class="fact">
              <span class="fact-label">📍 Basé en</span>
              <span class="fact-value">France</span>
            </div>
            <div class="fact">
              <span class="fact-label">🗣 Langues</span>
              <span class="fact-value">Français, Anglais</span>
            </div>
            <div class="fact">
              <span class="fact-label">⚡ Statut</span>
              <span class="fact-value">Ouvert aux missions</span>
            </div>
          </div>
        </div>

        <div class="right">
          <div
            v-for="(h, i) in highlights"
            :key="i"
            class="highlight-card reveal"
            :style="{ transitionDelay: `${i * 0.1}s` }"
          >
            <div class="icon">{{ h.icon }}</div>
            <h3>{{ h.title }}</h3>
            <p>{{ h.text }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}

.lead {
  color: var(--text-muted);
  font-size: 17px;
  line-height: 1.75;
  margin: 0 0 20px;
}
.lead strong {
  color: var(--text);
  font-weight: 600;
}

.quick-facts {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 36px;
  padding: 24px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
}
.fact {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px dashed var(--border);
}
.fact:last-child { border-bottom: none; }
.fact-label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  color: var(--text-muted);
}
.fact-value {
  font-weight: 600;
  font-size: 14px;
}

.right {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.highlight-card {
  padding: 28px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: all 0.3s var(--ease);
  position: relative;
  overflow: hidden;
}
.highlight-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 3px;
  height: 100%;
  background: var(--gradient);
  transform: scaleY(0);
  transform-origin: top;
  transition: transform 0.3s var(--ease);
}
.highlight-card:hover {
  transform: translateX(6px);
  background: var(--surface-hover);
  border-color: var(--border-strong);
}
.highlight-card:hover::before { transform: scaleY(1); }

.icon {
  font-size: 32px;
  margin-bottom: 12px;
}
.highlight-card h3 {
  margin: 0 0 8px;
  font-size: 18px;
  font-weight: 700;
}
.highlight-card p {
  margin: 0;
  color: var(--text-muted);
  font-size: 15px;
}

@media (max-width: 900px) {
  .grid {
    grid-template-columns: 1fr;
    gap: 50px;
  }
}
</style>
