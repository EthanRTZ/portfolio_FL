# Portfolio — Ethan Rietz

Portfolio de développeur freelance construit avec **Vue 3 + Vite**.

## Démarrer

```bash
npm install
npm run dev       # dev server sur http://localhost:5173
npm run build     # build de prod dans /dist
npm run preview   # prévisualiser le build
```

## Structure

```
src/
├── App.vue              # Layout principal + IntersectionObserver pour animations
├── main.js
├── styles/main.css      # Variables CSS, reset, utilitaires
└── components/
    ├── NavBar.vue       # Nav sticky avec menu mobile
    ├── Hero.vue         # Hero + rotator de rôles animé
    ├── About.vue        # Présentation + points clés
    ├── Services.vue     # 4 domaines d'intervention
    ├── Skills.vue       # Stack technique regroupée
    ├── Projects.vue     # Projets filtrables (repos GitHub)
    ├── Contact.vue      # Formulaire mailto + coordonnées
    └── Footer.vue
```

## Personnalisation rapide

| Ce que tu veux changer      | Où                                   |
|----------------------------|--------------------------------------|
| Email de contact           | `Contact.vue` (2 occurrences)        |
| Projets affichés           | `Projects.vue` — tableau `projects`  |
| Stack / compétences        | `Skills.vue` — tableau `groups`      |
| Services proposés          | `Services.vue` — tableau `services`  |
| Couleurs / gradient        | `styles/main.css` — variables `:root`|
| Titre / meta               | `index.html`                         |

## Déploiement

**Vercel (le plus simple) :**
1. Pousse ce dossier sur un repo GitHub
2. Va sur [vercel.com](https://vercel.com), importe le repo
3. Vercel détecte Vite automatiquement, clic sur Deploy

**Netlify :** pareil avec `npm run build` → `dist/` comme dossier de sortie.

**GitHub Pages :** build → push `dist/` sur la branche `gh-pages`.

## Prochaines étapes suggérées

- [ ] Remplacer `contact@ethanrietz.dev` par ton vraie adresse
- [ ] Ajouter des screenshots réels des projets (dossier `public/projects/`)
- [ ] Acheter un nom de domaine (`.dev`, `.fr`)
- [ ] Ajouter Google Analytics ou Plausible si tu veux suivre les visites
- [ ] Créer un CV PDF téléchargeable et l'ajouter au Hero
- [ ] Ajouter des témoignages clients dès que tu en as
