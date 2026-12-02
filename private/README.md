# 🔒 private

## 🎯 Rôle

Emplacement local des **dépôts privés des entreprises** accompagnées par POSSAD-Off.
Tout ce dossier est ignoré par Git, sauf ce `README.md` : rien d'autre n'est jamais publié.

## 📂 Contenu

Chaque sous-dossier est le **clone d'un dépôt privé** distant, un par entreprise :

```text
private/
├── README.md          ce fichier, seul fichier publié
└── acme-company/      clone du dépôt privé d'une entreprise (exemple fictif)
    ├── company/       mémoire de l'entreprise
    ├── documents/     documents de référence validés
    ├── tasks/         dossiers de tâche
    └── private/       pièces brutes, ignorées par Git dans ce dépôt aussi
```

## 🚀 Ajouter une entreprise

1. Créer sur GitHub un dépôt **privé** pour l'entreprise.
2. Le cloner ici : `git clone <adresse-du-depot-prive> private/<nom-du-depot>`.
3. Enregistrer et pousser ses modifications **depuis ce sous-dossier** : elles vont dans le dépôt de l'entreprise, jamais dans POSSAD-Off.

## 📏 Règles

- Ce `README.md` NE DOIT contenir **aucune donnée réelle**, pas même un nom d'entreprise ou de client.
- Le détail est dans `docs/operating-model.md` (section 5) et `docs/conventions.md` (section 7).
