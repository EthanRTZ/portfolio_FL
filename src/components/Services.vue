<script setup>
const services = [
  {
    icon: '🌐',
    title: 'Sites web vitrine',
    text: 'Sites élégants, rapides et responsive pour valoriser votre activité — artisans, PME, indépendants.',
    features: ['Design sur-mesure', 'SEO & performance', 'Formulaire de contact', 'Hébergement inclus'],
    tag: 'À partir de projets courts'
  },
  {
    icon: '⚙️',
    title: 'Applications web',
    text: 'Développement front & back — interfaces modernes, API, base de données. Vue.js, Node.js, Python.',
    features: ['Front-end réactif', 'API REST', 'Base de données', 'Authentification'],
    tag: 'Projets ambitieux'
  },
  {
    icon: '🎮',
    title: 'Jeux & expériences Unity',
    text: 'Prototypes, jeux 2D/3D, mini-expériences interactives — pour l\'entertainment ou la démo produit.',
    features: ['C# / Unity', '2D & 3D', 'Prototypage rapide', 'Cross-platform'],
    tag: 'Niche différenciante'
  },
  {
    icon: '🔧',
    title: 'Outils & automatisation',
    text: 'Scripts sur-mesure, automatisations, petits outils métier pour vous faire gagner du temps.',
    features: ['Python & shell', 'Scraping éthique', 'Traitement de données', 'Intégrations API'],
    tag: 'Livraison rapide'
  }
]
</script>

<template>
  <section id="services" class="section services">
    <div class="container">
      <div class="head">
        <div class="section-label reveal">Ce que je propose</div>
        <h2 class="section-title reveal">
          Des services <span class="gradient-text">adaptés</span> à votre besoin
        </h2>
        <p class="section-subtitle reveal">
          Quatre grands domaines d'intervention, une seule exigence : la qualité du livrable.
        </p>
      </div>

      <div class="grid">
        <div
          v-for="(s, i) in services"
          :key="i"
          class="card reveal"
          :style="{ transitionDelay: `${i * 0.08}s` }"
        >
          <div class="card-head">
            <div class="card-icon">{{ s.icon }}</div>
            <span class="card-tag">{{ s.tag }}</span>
          </div>
          <h3>{{ s.title }}</h3>
          <p class="card-text">{{ s.text }}</p>
          <ul class="card-features">
            <li v-for="f in s.features" :key="f">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
              {{ f }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.head { max-width: 720px; margin-bottom: 60px; }

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.card {
  padding: 34px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: all 0.35s var(--ease);
  position: relative;
  overflow: hidden;
}
.card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gradient);
  opacity: 0;
  transition: opacity 0.35s var(--ease);
  z-index: 0;
  border-radius: var(--radius);
  mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  mask-composite: exclude;
  padding: 1px;
}
.card:hover {
  transform: translateY(-6px);
  background: var(--surface-hover);
  border-color: transparent;
  box-shadow: 0 20px 60px rgba(99, 102, 241, 0.15);
}
.card:hover::before { opacity: 1; }
.card > * { position: relative; z-index: 1; }

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}
.card-icon {
  width: 56px;
  height: 56px;
  display: grid;
  place-items: center;
  font-size: 28px;
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(236, 72, 153, 0.15));
  border: 1px solid var(--border-strong);
  border-radius: 14px;
}
.card-tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: var(--text-dim);
  padding: 6px 10px;
  background: var(--bg-alt);
  border-radius: 100px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.card h3 {
  font-size: 22px;
  font-weight: 700;
  margin: 0 0 12px;
}
.card-text {
  color: var(--text-muted);
  font-size: 15px;
  margin: 0 0 20px;
  line-height: 1.65;
}

.card-features {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.card-features li {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: var(--text-muted);
}
.card-features svg {
  color: var(--accent-3);
  flex-shrink: 0;
}

@media (max-width: 800px) {
  .grid { grid-template-columns: 1fr; }
}
</style>
