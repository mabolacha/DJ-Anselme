# DJ Anselme — Site web

Site professionnel pour DJ Anselme : présentation, portfolio, réservations/devis, lecteur audio, interface d'administration.

## Stack technique

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS
- Supabase (base de données, authentification, stockage, edge functions)

## Développement local

Prérequis : Node.js & npm ([installer avec nvm](https://github.com/nvm-sh/nvm#installing-and-updating))

```sh
# Cloner le repository
git clone https://github.com/mabolacha/dj-anselme.git
cd dj-anselme

# Installer les dépendances
npm install

# Démarrer le serveur de développement
npm run dev
```

Le site est servi sur `http://localhost:8080`.

## Déploiement

Voir [DEPLOYMENT.md](./DEPLOYMENT.md) pour le pipeline CI/CD et [MAINTENANCE.md](./MAINTENANCE.md) pour l'architecture et les opérations courantes.
