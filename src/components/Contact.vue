<script setup>
import { ref } from 'vue'

const form = ref({ name: '', email: '', subject: '', message: '' })
const sent = ref(false)

const send = () => {
  const { name, email, subject, message } = form.value
  const body = encodeURIComponent(`Bonjour Ethan,\n\n${message}\n\n— ${name}`)
  const s = encodeURIComponent(subject || 'Nouveau projet')
  window.location.href = `mailto:contact@ethanrietz.dev?subject=${s}&body=${body}`
  sent.value = true
  setTimeout(() => (sent.value = false), 4000)
}
</script>

<template>
  <section id="contact" class="section">
    <div class="container">
      <div class="contact-wrap">
        <div class="left">
          <div class="section-label reveal">Restons en contact</div>
          <h2 class="section-title reveal">
            Prêt à donner vie à votre <span class="gradient-text">projet</span> ?
          </h2>
          <p class="section-subtitle reveal">
            Un besoin, une idée, une simple question ? Écrivez-moi. Je réponds sous 24-48h.
          </p>

          <div class="channels reveal">
            <a href="mailto:contact@ethanrietz.dev" class="channel">
              <div class="channel-icon">✉️</div>
              <div>
                <div class="channel-label">Email</div>
                <div class="channel-value">contact@ethanrietz.dev</div>
              </div>
            </a>
            <a href="https://github.com/EthanRTZ" target="_blank" rel="noopener" class="channel">
              <div class="channel-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .3a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2c-3.3.7-4-1.6-4-1.6-.6-1.4-1.4-1.8-1.4-1.8-1.1-.7.1-.7.1-.7 1.2.1 1.9 1.2 1.9 1.2 1.1 1.9 2.9 1.4 3.6 1 .1-.8.4-1.4.8-1.7-2.7-.3-5.5-1.3-5.5-6 0-1.2.5-2.3 1.3-3.1-.2-.4-.6-1.6 0-3.2 0 0 1-.3 3.3 1.2a11.5 11.5 0 0 1 6 0C17.3 4.7 18.3 5 18.3 5c.6 1.6.2 2.8 0 3.2.8.8 1.3 1.9 1.3 3.1 0 4.6-2.8 5.6-5.5 5.9.4.4.8 1.1.8 2.2v3.3c0 .3.2.7.8.6A12 12 0 0 0 12 .3"/></svg>
              </div>
              <div>
                <div class="channel-label">GitHub</div>
                <div class="channel-value">@EthanRTZ</div>
              </div>
            </a>
          </div>
        </div>

        <form class="form reveal" @submit.prevent="send">
          <div class="row">
            <label class="field">
              <span>Nom</span>
              <input v-model="form.name" type="text" required placeholder="Votre nom" />
            </label>
            <label class="field">
              <span>Email</span>
              <input v-model="form.email" type="email" required placeholder="vous@exemple.com" />
            </label>
          </div>
          <label class="field">
            <span>Sujet</span>
            <input v-model="form.subject" type="text" required placeholder="Site vitrine, appli web..." />
          </label>
          <label class="field">
            <span>Message</span>
            <textarea v-model="form.message" required rows="5" placeholder="Décrivez votre projet en quelques mots..."></textarea>
          </label>
          <button type="submit" class="btn btn-primary submit">
            <span v-if="!sent">Envoyer le message</span>
            <span v-else>✓ Ouverture de votre mail...</span>
            <svg v-if="!sent" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>
            </svg>
          </button>
          <p class="hint">Le message s'ouvrira dans votre client mail — aucune donnée stockée.</p>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-wrap {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.channels {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 40px;
}
.channel {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 18px 22px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: all 0.25s var(--ease);
}
.channel:hover {
  background: var(--surface-hover);
  border-color: var(--border-strong);
  transform: translateX(4px);
}
.channel-icon {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  background: var(--bg-alt);
  border-radius: 12px;
  font-size: 20px;
}
.channel-label {
  font-size: 12px;
  font-family: 'JetBrains Mono', monospace;
  color: var(--text-dim);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.channel-value { font-weight: 600; font-size: 15px; }

.form {
  padding: 36px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.field { display: flex; flex-direction: column; gap: 8px; }
.field span {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
}
.field input, .field textarea {
  padding: 14px 16px;
  background: var(--bg-alt);
  border: 1px solid var(--border);
  border-radius: 10px;
  color: var(--text);
  font-size: 15px;
  font-family: inherit;
  transition: all 0.2s var(--ease);
  resize: vertical;
}
.field input:focus, .field textarea:focus {
  outline: none;
  border-color: var(--accent);
  background: var(--bg);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.15);
}
.field input::placeholder, .field textarea::placeholder { color: var(--text-dim); }

.submit {
  justify-content: center;
  margin-top: 6px;
}
.hint {
  margin: 0;
  text-align: center;
  font-size: 12px;
  color: var(--text-dim);
  font-family: 'JetBrains Mono', monospace;
}

@media (max-width: 900px) {
  .contact-wrap { grid-template-columns: 1fr; gap: 40px; }
  .row { grid-template-columns: 1fr; }
  .form { padding: 24px; }
}
</style>
