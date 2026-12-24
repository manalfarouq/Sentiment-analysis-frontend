# zoroXP : frontend d'analyse de sentiment

Analyser le ton d'un commentaire dans une interface qui imite un bureau d'ordinateur du début des années 2000.

[Voir l'interface en ligne](https://sentiment-analysis-frontend-vert.vercel.app/) · [Code du backend](https://github.com/manalfarouq/Sentiment-analysis-backend-)

L'API est hébergée à part, sur Render : si elle est arrêtée, le bureau s'affiche mais l'analyse ne répond pas.

## Parcours

1. Double-cliquer sur **SignUp** pour créer un compte, puis sur **Login**.
2. Ouvrir **Analyse Sentiment** et écrire un commentaire.
3. Lire le résultat : négatif, neutre ou positif.

Construit avec Next.js 16, React 19, TypeScript et Tailwind CSS 3, avec la police « Press Start 2P ».

## Démarrage

Prérequis : Node.js 20 et le backend lancé sur le port 8000.

```bash
git clone https://github.com/manalfarouq/Sentiment-analysis-frontend.git
cd Sentiment-analysis-frontend
npm install
npm run dev
```

L'application s'ouvre sur `http://localhost:3000`. Pour une autre adresse d'API, définir `NEXT_PUBLIC_API_URL` dans `.env.local`.

## Structure

| Dossier | Contenu |
|---|---|
| `src/app` | bureau, connexion, inscription, analyse, à propos |
| `src/components` | bureau, barre de navigation, bannière animée |
| `src/lib/api.ts` | appels à l'API |

## Limites

- Le jeton JWT est gardé dans `localStorage`, lisible par tout script de la page.
- Le bureau est pensé pour un écran d'ordinateur : double-clic et petites icônes.
- Pas de tests automatisés.
