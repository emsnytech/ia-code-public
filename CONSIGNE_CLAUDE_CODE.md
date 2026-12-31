# Consigne pour Claude Code : relevé du 30 décembre 2026

Ce dossier, `ia-code-public-releve-2026-12-30`, contient une version NOUVELLE du site : données, pages, scripts et README. Elle n'est pas encore publiée. Le dossier `ia-code-public` contient la version d'octobre : ses consignes sont terminées, ne les relis pas.

**Contrôle de départ.** `docs/data/services-publics/services.csv` doit avoir une colonne `lu_le`, et le README doit annoncer « 23 dépôts sur 35 ». Sinon, ce n'est pas le bon dossier : arrête-toi et dis-le.

1. Dans un clone à jour de `emsnytech/ia-code-public`, crée la branche `releve-2026-12-30` depuis `origin/main`. Copies-y le contenu de ce dossier, sans toucher au dossier `.git` et sans supprimer de fichier. Ne touche pas au dépôt `form2026`.
2. Ne fusionne pas la branche `readme-35-depots` : le nouveau README la remplace.
3. Trois dépôts n'ont pas pu être relus : `MTES-MCT/trackdechets`, `SocialGouv/code-du-travail-numerique`, `betagouv/aides-jeunes`. Teste chacun avec `git ls-remote`. Si au moins un répond, lance dans le clone `rm -rf sources build && bash scripts/run_all.sh`. Seuls les dossiers `sources` et `build` du clone sont à effacer : ils ne contiennent que des téléchargements et des calculs intermédiaires.
4. Si les données changent, mets à jour les constats du README et la mention « Trois dépôts non relus » (README et onglet Méthode).
5. Teste en local : `python3 -m http.server 8000 --directory docs`. Vérifie les trois pages et la console.
6. Donne le tableau des écarts entre `main` et la branche : dépôts avec Claude, dépôts équipés, changements avec Claude, dont Démarche Numérique, part hors Démarche Numérique sur trois mois.
7. ARRÊT : attends l'accord avant de fusionner dans `main` et de pousser, ce qui publie le site.
