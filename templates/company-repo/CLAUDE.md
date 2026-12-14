# Dépôt d'entreprise

Ce dépôt contient la mémoire réelle d'une entreprise. La méthode et les agents viennent de POSSAD-Off,
cloné dans `possad/` (voir `README.md`). Les fichiers ci-dessous sont chargés depuis ce clone.

@possad/docs/conventions.md
@possad/docs/operating-model.md

Si `possad/` est absent (session dans le cloud, où les deux dépôts sont téléchargés côte à côte),
lis ces deux fichiers dans le dépôt `POSSAD-Off` voisin, en entier, avant toute action.
Si tu ne trouves la méthode nulle part, arrête-toi et signale-le au dirigeant.

## Règles propres à ce dépôt

- Les conventions de POSSAD-Off s'appliquent ici : langue, noms de fichiers, en-têtes YAML, commits.
- Une fiche agent (`agents/<id>.md`) se lit dans `possad/` au moment où l'agent est appelé. Elle n'est jamais recopiée ici.
- `possad/` est en lecture seule : ne le modifie pas. Une amélioration de la méthode se propose par une PR sur POSSAD-Off.
- Aucune donnée de ce dépôt ne doit être écrite dans `possad/` ni dans POSSAD-Off, qui est public.
- Les pièces brutes sensibles restent dans `private/` : un dossier de tâche les cite par leur nom, sans les copier.
