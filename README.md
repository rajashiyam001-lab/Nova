# Nova Joestar

Assistant IA personnel avec une personnalité fixe, une mémoire et des émotions.
Projet tutoré UA332G, Licence pro ACSID, Cnam (Raja et Paul).

## Démarrer
1. `cp .env.example .env` puis remplir les valeurs
2. `docker compose up -d` (lance PostgreSQL + pgvector)
3. `python -m venv .venv` puis activer l'environnement
4. `pip install -r requirements.txt`

## Dossiers
- `coeur/` orchestrateur, bus d'événements, planificateur
- `emotion/` détecteur et moteur émotionnel
- `memoire/` souvenirs et recherche par le sens
- `cerveaux/` IA locale, Claude, ChatGPT
- `agents/` compétences de Nova (nutrition, sport, mails…)
- `outils/` actions extérieures (via n8n)
- `stockage/` accès à la base de données
- `interfaces/` application web
- `decisionnel/` entrepôt de données, ETL, tableaux de bord
- `tests/` tests et scénarios de validation
