# Design System Loto-Québec pour V0

Un design system personnalisé et un registre compatible avec [V0](https://v0.dev) basé sur l'identité visuelle de Loto-Québec.

## 🎨 Caractéristiques

- **Design Tokens personnalisés** : Couleurs, typographie et espacements inspirés de Loto-Québec
- **Composants UI de base** : Boutons, cartes, inputs, badges avec variantes Loto-Québec
- **Composants métier** :
  - `LotteryCard` : Carte de loterie avec jackpot et bouton d'achat
  - `WinnerBanner` : Bannière pour mettre en valeur les gagnants
  - `ResultDisplay` : Affichage des numéros gagnants
  - `PromoBanner` : Bannières promotionnelles avec gradients
- **Blocks complets** :
  - Page d'accueil de loteries
  - Tableau de bord utilisateur
  - Page de résultats de tirages
- **Compatible V0** : Registre complet pour génération de prototypes dans V0
- **Support MCP** : Intégration avec Cursor et Windsurf

## 🚀 Installation

```bash
# Cloner le projet
cd loto-quebec

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) pour voir le projet.

## 📁 Structure du projet

```
loto-quebec/
├── public/r/
│   └── registry.json           # Configuration du registre V0
├── src/
│   ├── app/
│   │   ├── globals.css         # Styles globaux
│   │   ├── tokens.css          # Design tokens Loto-Québec
│   │   ├── layout.tsx          # Layout principal
│   │   ├── page.tsx            # Page d'accueil
│   │   ├── demo/               # Pages de démonstration
│   │   │   ├── page.tsx        # Index des démos
│   │   │   ├── components/     # Démo des composants
│   │   │   ├── home/           # Démo page d'accueil
│   │   │   ├── dashboard/      # Démo tableau de bord
│   │   │   └── results/        # Démo page résultats
│   │   └── registry/           # Documentation du registre
│   ├── components/
│   │   ├── ui/                 # Composants UI de base
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── input.tsx
│   │   │   └── badge.tsx
│   │   └── loto/               # Composants Loto-Québec
│   │       ├── lottery-card.tsx
│   │       ├── winner-banner.tsx
│   │       ├── result-display.tsx
│   │       └── promo-banner.tsx
│   └── lib/
│       └── utils.ts            # Utilitaires
├── tailwind.config.ts          # Configuration Tailwind
├── tsconfig.json
└── package.json
```

## 🎨 Design Tokens

### Couleurs principales

```css
--loto-green: #2db053        /* Vert principal Loto-Québec */
--loto-green-dark: #228a41   /* Vert foncé pour hover */
--loto-gold: #ffd700         /* Or pour les gains */
--loto-red: #f05454          /* Rouge pour accents */
--loto-blue: #0080ff         /* Bleu pour liens */
```

### Utilisation dans Tailwind

```jsx
<div className="bg-loto-green text-white">
  Contenu avec couleur Loto-Québec
</div>

<Button variant="loto">Bouton Loto</Button>
<Button variant="gold">Bouton Or</Button>
```

## 🧩 Composants

### LotteryCard

Carte pour afficher une loterie avec son jackpot.

```jsx
<LotteryCard
  title="Lotto Max"
  jackpot="80 000 000 $"
  drawDate="Vendredi 8 novembre"
  description="Le jackpot le plus élevé"
  badge="Populaire"
  onBuy={() => console.log("Achat")}
/>
```

### WinnerBanner

Bannière pour célébrer les gagnants.

```jsx
<WinnerBanner
  name="Guillaume"
  amount="2 000 000 $"
  location="Montréal, QC"
  lottery="Lotto Max"
/>
```

### ResultDisplay

Affichage des numéros gagnants.

```jsx
<ResultDisplay
  title="Lotto Max"
  date="Tirage du 1er novembre"
  numbers={[7, 14, 21, 28, 35, 42, 49]}
  bonus={10}
/>
```

### PromoBanner

Bannière promotionnelle avec gradients.

```jsx
<PromoBanner
  variant="green"
  title="Célébration 2026"
  description="Notre tradition du temps des Fêtes"
  ctaText="Découvrir"
  ctaAction={() => console.log("Clic")}
/>
```

## 🔗 Intégration avec V0

### 1. Déployer le registre

Déployez ce projet sur Vercel :

```bash
npm run build
vercel deploy
```

### 2. Mettre à jour le baseUrl

Dans `public/r/registry.json`, remplacez le `baseUrl` par votre URL de déploiement :

```json
{
  "baseUrl": "https://votre-app.vercel.app"
}
```

### 3. Utiliser dans V0

- Naviguez vers vos pages de démo
- Utilisez l'URL du registre dans V0 : `https://votre-app.vercel.app/r/registry.json`
- V0 générera des interfaces qui respectent automatiquement votre design system

## 🔧 Intégration MCP (Cursor/Windsurf)

Pour utiliser ce registre dans Cursor ou Windsurf, ajoutez cette configuration MCP :

```json
{
  "mcpServers": {
    "loto-quebec": {
      "command": "npx",
      "args": ["-y", "shadcn@canary", "registry:mcp"],
      "env": {
        "REGISTRY_URL": "https://votre-app.vercel.app/r/registry.json"
      }
    }
  }
}
```

Cela permet à votre éditeur AI d'avoir un contexte centralisé sur votre design system.

## 🎯 Personnalisation

### Modifier les couleurs

Éditez `src/app/tokens.css` pour changer les couleurs de la marque :

```css
:root {
  --loto-green: 142 71% 45%;
  --loto-gold: 45 100% 51%;
  /* ... */
}
```

### Ajouter des composants

1. Créez un nouveau composant dans `src/components/loto/`
2. Ajoutez-le au `registry.json`
3. Créez une démo dans `src/app/demo/components/`

### Créer des blocks

1. Développez une nouvelle page dans `src/app/demo/`
2. Ajoutez-la au `registry.json` avec le type `registry:block`
3. Spécifiez les dépendances de composants

## 📚 Ressources

- [Documentation V0 Design Systems](https://v0.dev/docs/design-systems)
- [shadcn/ui Documentation](https://ui.shadcn.com)
- [Tailwind CSS](https://tailwindcss.com)
- [Next.js Documentation](https://nextjs.org/docs)

## 📝 Scripts disponibles

```bash
npm run dev      # Démarre le serveur de développement
npm run build    # Compile le projet pour la production
npm run start    # Démarre le serveur de production
npm run lint     # Vérifie le code avec ESLint
```

## 🎮 Pages de démonstration

- **/** : Page d'accueil du design system
- **/demo** : Index des démonstrations
- **/demo/components** : Showcase de tous les composants
- **/demo/home** : Démo d'une page d'accueil de loteries
- **/demo/dashboard** : Démo d'un tableau de bord utilisateur
- **/demo/results** : Démo d'une page de résultats de tirages
- **/registry** : Documentation du registre

## 🤝 Contribution

Ce projet est un template pour créer des design systems compatibles V0. N'hésitez pas à le personnaliser selon vos besoins !

## 📄 Licence

Ce projet est un exemple de design system. Adaptez-le selon vos besoins.

---

Créé avec ❤️ pour Loto-Québec | Propulsé par V0, Next.js et Tailwind CSS

