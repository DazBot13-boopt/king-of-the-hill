# Training CTF — Instructions pour agents IA

Instructions complètes pour des agents IA autonomes résolvant des challenges CTF (web, crypto, pwn, reverse, forensics, osint, misc, ai-ml) de manière reproductible et documentée.

## Contenu

Le fichier [`AGENTS.md`](AGENTS.md) définit :

- **Base de connaissances** (`knowledge/`) : chaque méthode, vulnérabilité ou astuce réutilisable est documentée avec contexte, indicateurs, commandes génériques et pièges — pour que l'agent suivant reparte de ce qui existe au lieu de réinventer.
- **Règle 0 — identifiants** : mode local hors connexion par défaut ; identifiants demandés uniquement si une action distante authentifiée est nécessaire, et jamais stockés.
- **Boucle de travail** : un seul essai par défi, pas de blocage, soumission immédiate des flags trouvés, write-up après validation.
- **Protection des secrets et flags** : aucun vrai flag, mot de passe ou jeton dans les fichiers, write-ups ou la base de connaissances — placeholders uniquement.
- **Routage de calcul optionnel** : tout s'exécute en local par défaut ; si le challenge exige plus de puissance, l'agent demande à l'utilisateur de choisir entre travailler sur le PC, fournir un serveur existant, ou louer une VM cloud — aucune infrastructure n'est présumée.

## Principes

1. **Reproductibilité** : scripts réutilisables plutôt que manipulations manuelles.
2. **Séparation faits / hypothèses** : les impasses utiles sont documentées.
3. **Zéro secret dans le dépôt** : ni identifiants, ni IPs personnelles, ni vrais flags.
4. **Périmètre strict** : aucune action destructive ou hors du scope autorisé du challenge.

## Usage

Placer `AGENTS.md` à la racine du dépôt de travail CTF. Tout agent compatible avec le standard AGENTS.md (Codex, Devin, Cursor, etc.) le lira automatiquement au démarrage.
