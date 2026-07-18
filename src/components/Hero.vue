<script setup>
import { ref, onMounted } from 'vue'

const roles = ['sites web', 'applications', 'jeux Unity', 'outils sur-mesure']
const currentRole = ref(0)

onMounted(() => {
  setInterval(() => {
    currentRole.value = (currentRole.value + 1) % roles.length
  }, 2600)
})
</script>

<template>
  <section class="hero">
    <div class="container hero-inner">
      <div class="badge reveal">
        <span class="dot"></span>
        Disponible pour de nouveaux projets
      </div>

      <h1 class="hero-title reveal">
        Développeur freelance,<br />
        je conçois vos
        <span class="rotator">
          <transition name="slide" mode="out-in">
            <span :key="currentRole" class="gradient-text">{{ roles[currentRole] }}</span>
          </transition>
        </span>
      </h1>

      <p class="hero-sub reveal">
        Étudiant en 2ᵉ année de BUT Informatique, je transforme vos idées en produits digitaux
        soignés — du site vitrine à l'application web complète, en passant par les jeux et scripts sur-mesure.
      </p>

      <div class="hero-cta reveal">
        <a href="#contact" class="btn btn-primary">
          Démarrer un projet
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/>
          </svg>
        </a>
        <a href="#projects" class="btn btn-ghost">Voir mes projets</a>
      </div>

      <div class="hero-meta reveal">
        <div class="meta-item">
          <div class="meta-value gradient-text">17+</div>
          <div class="meta-label">projets sur GitHub</div>
        </div>
        <div class="meta-divider"></div>
        <div class="meta-item">
          <div class="meta-value gradient-text">8+</div>
          <div class="meta-label">technos maîtrisées</div>
        </div>
        <div class="meta-divider"></div>
        <div class="meta-item">
          <div class="meta-value gradient-text">100%</div>
          <div class="meta-label">passion & rigueur</div>
        </div>
      </div>
    </div>

    <div class="scroll-hint" aria-hidden="true">
      <span>scroll</span>
      <div class="scroll-bar"><div class="scroll-thumb"></div></div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 140px 0 100px;
  position: relative;
}

.hero-inner { text-align: center; }

.badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 8px 16px;
  background: var(--surface);
  border: 1px solid var(--border-strong);
  border-radius: 100px;
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 36px;
  font-family: 'JetBrains Mono', monospace;
}
.dot {
  width: 8px;
  height: 8px;
  background: #22c55e;
  border-radius: 50%;
  box-shadow: 0 0 0 4px rgba(34, 197, 94, 0.2);
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(34, 197, 94, 0.4); }
  50% { box-shadow: 0 0 0 8px rgba(34, 197, 94, 0); }
}

.hero-title {
  font-size: clamp(38px, 7vw, 76px);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.05;
  margin: 0 0 28px;
}

.rotator {
  display: inline-block;
  min-width: 280px;
  text-align: left;
  vertical-align: baseline;
}
.slide-enter-active, .slide-leave-active {
  transition: transform 0.5s var(--ease), opacity 0.4s;
  display: inline-block;
}
.slide-enter-from { transform: translateY(30px); opacity: 0; }
.slide-leave-to { transform: translateY(-30px); opacity: 0; }

.hero-sub {
  font-size: 19px;
  color: var(--text-muted);
  max-width: 640px;
  margin: 0 auto 44px;
  line-height: 1.6;
}

.hero-cta {
  display: flex;
  gap: 14px;
  justify-content: center;
  margin-bottom: 80px;
  flex-wrap: wrap;
}

.hero-meta {
  display: inline-flex;
  align-items: center;
  gap: 40px;
  padding: 28px 44px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 20px;
  backdrop-filter: blur(20px);
}
.meta-item { text-align: center; }
.meta-value {
  font-size: 34px;
  font-weight: 800;
  line-height: 1;
  margin-bottom: 6px;
}
.meta-label {
  font-size: 13px;
  color: var(--text-dim);
  font-family: 'JetBrains Mono', monospace;
}
.meta-divider {
  width: 1px;
  height: 40px;
  background: var(--border);
}

.scroll-hint {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  font-size: 11px;
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-dim);
  letter-spacing: 0.15em;
  text-transform: uppercase;
}
.scroll-bar {
  width: 2px;
  height: 40px;
  background: var(--border-strong);
  border-radius: 2px;
  overflow: hidden;
  position: relative;
}
.scroll-thumb {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 50%;
  background: var(--gradient);
  animation: scroll-slide 2.2s infinite;
}
@keyframes scroll-slide {
  0% { transform: translateY(-100%); }
  100% { transform: translateY(200%); }
}

@media (max-width: 640px) {
  .hero-meta {
    flex-direction: column;
    gap: 20px;
    padding: 24px;
  }
  .meta-divider { width: 60px; height: 1px; }
  .rotator { min-width: unset; display: block; text-align: center; }
}
</style>
