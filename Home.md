# NetActivite

Bienvenue dans la documentation du projet **NetActivite**, un outil de surveillance d'état réseau, de détection de dérive et d'historisation dans **PostgreSQL**.

---

## Objectif du projet
Vérifier régulièrement si des cibles réseau ou services répondent correctement, repérer les écarts par rapport à l'état attendu (latence, disponibilité, état d'interfaces) et conserver un historique exploitable.

---

## Organisation des branches
- **`mamadou`** : développement morceau par morceau et tests personnels.
- **`dev`** (branche par défaut) : intégration et validation des morceaux terminés.
- **`main`** : version stable destinée au déploiement sur le serveur.

---

## Étapes d'avancement
1. **Cibles** : lister les équipements, adresses ou services à surveiller.
2. **Vérifications** : mesurer la disponibilité et le temps de réponse.
3. **Détection de dérive** : comparer l'état observé à l'état attendu et lever des alertes.
4. **Base de données** : enregistrer les mesures et alertes dans PostgreSQL.
5. **Consultation & serveur** : exposer les résultats et déployer via `main`.

---

## Pages du Wiki à enrichir
- `Architecture` : schéma des blocs et circulation des données.
- `Cibles-et-Regles` : exemples de cibles surveillées et seuils d'alerte.
- `Base-de-donnees` : tables, champs et notes sur PostgreSQL.
- `Deploiement` : étapes de mise à jour sur le serveur depuis `main`.