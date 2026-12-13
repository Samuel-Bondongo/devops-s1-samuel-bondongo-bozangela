# Charte de collaboration

## 1. Convention de nommage des branches
- `main` : branche principale stable contenant les livrables validés.
- `feature/<nom-court>` : développement d'une nouvelle fonctionnalité ou d'un document (ex. `feature/charte-collaboration`).
- `fix/<nom-court>` : correction ciblée d'un problème ou d'une erreur.

## 2. Règles de commits
- Faire des **commits atomiques** : un commit correspond à une modification cohérente et identifiable.
- Rédiger des messages à l'impératif, clairs et descriptifs (ex. `Ajouter le README avec prerequis et demarrage`).
- Éviter de mélanger des changements non liés ou des fichiers temporaires/sensibles dans le même commit.

## 3. Critères de revue
- Vérifier le périmètre des changements avec `git status` et `git diff`.
- S'assurer que la structure des dossiers et la mise en forme Markdown sont propres.
- Contrôler qu'aucun secret, jeton, mot de passe ou donnée personnelle sensible n'est introduit.

## 4. Traitement des conflits
- Mettre à jour sa branche avec `main` avant la fusion (`git fetch origin` puis `git merge origin/main` ou `git rebase origin/main` selon le besoin).
- Résoudre chaque conflit manuellement dans les fichiers concernés sans conserver les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
- Vérifier l'état final (`git status` et `git diff`) avant de valider et pousser.

## 5. Definition of Done (DoD)
- Les fichiers attendus sont créés, complets et placés dans les bons répertoires.
- Les commits sont poussés sur la branche distante et fusionnés proprement dans `main`.
- Un clone de vérification confirme la présence des fichiers et l'historique complet.
