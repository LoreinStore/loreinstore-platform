# Changelog - LoreinStore Platform

## - 2026-05-07

### Added

- **Infrastructure** : Mise en place de la Edge Gateway sur Cloudflare Workers (Bypass ISP).
- **Sécurité** : Chiffrement AES-256 des ventes en localstorage via CryptoJS.
- **Résilience** : Hook `useSync` pour la gestion des ventes hors-ligne.
- **Documentation** : Corpus complet de 01-Initiation à 05-Déploiement.

### Fixed

- Correction de l'erreur 502/503 liée au bridage des domaines Render/Railway au Cameroun.
- Optimisation de la latence via le Smart Placement de Cloudflare.

### Security

- Suppression des headers techniques (`X-Powered-By`) pour l'obscurcissement.
