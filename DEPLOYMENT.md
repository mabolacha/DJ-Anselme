# Guide de déploiement

## Hébergement : Netlify

Le frontend est hébergé sur **Netlify**, connecté directement au repo GitHub (`mabolacha/dj-anselme`). Netlify build et déploie automatiquement à chaque push — pas de FTP, pas d'upload manuel.

Configuration du build (dans `netlify.toml`, déjà committé) :
- Commande : `npm run build`
- Dossier publié : `dist`
- Redirection SPA (`/* → /index.html`) pour que le routing React fonctionne

### Configuration initiale (une seule fois)

1. Sur [app.netlify.com](https://app.netlify.com), **Add new site → Import an existing project**
2. Connecter le compte GitHub, sélectionner le repo `dj-anselme`
3. Netlify détecte `netlify.toml` automatiquement — vérifier que build command = `npm run build` et publish directory = `dist`
4. Déployer
5. **Domaine personnalisé** : Site settings → Domain management → Add custom domain → `www.djanselme.com`
   - Suivre les instructions Netlify pour pointer les enregistrements DNS du domaine (CNAME ou nameservers selon où le domaine est enregistré)
   - Le certificat SSL (Let's Encrypt) est généré automatiquement une fois le DNS propagé

### Déploiements suivants

Rien à faire manuellement :
1. Développez en local, commitez et poussez sur une branche
2. Ouvrez une pull request vers `main` — GitHub Actions build/lint sert de garde-fou (`.github/workflows/build.yml`)
3. Mergez vers `main` → Netlify détecte le push et redéploie automatiquement (visible sur le dashboard Netlify)

Netlify garde également un historique des déploiements précédents : en cas de souci, un rollback vers une version antérieure se fait en un clic depuis le dashboard (**Deploys → [ancien déploiement] → Publish deploy**).

## Backend : Supabase

- Base de données PostgreSQL, authentification, storage, edge functions
- Reste hébergé indépendamment sur Supabase (projet `mcbdsmtxzyyeitjagmjb`)
- Les migrations SQL (`supabase/migrations/`) sont appliquées automatiquement en production par GitHub Actions à chaque push sur `main` qui en modifie

## Dépannage

**Le site affiche une page blanche ou erreur 404 sur une route** :
- Vérifier que `netlify.toml` contient bien la règle de redirection SPA
- Vérifier les logs de build dans le dashboard Netlify (Deploys → dernier déploiement)

**Le déploiement Netlify ne se déclenche pas** :
- Vérifier que l'intégration GitHub est toujours active (Site settings → Build & deploy → Continuous deployment)

**Les migrations Supabase échouent en CI** :
- Vérifier les secrets GitHub `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, `SUPABASE_DB_PASSWORD`
