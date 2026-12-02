# 🔒 private

## 🎯 Rôle

Dossier de sécurité : tout ce qu'il contient est ignoré par Git, sauf ce `README.md`.
Dans POSSAD-Off, dépôt public, il n'a pas vocation à recevoir des données.

## ⚠️ Où vont les vraies données

Chaque entreprise a son **propre dépôt privé**. C'est ce dépôt qu'on ouvre pour travailler,
et c'est **lui** qui contient POSSAD-Off, cloné dans un dossier `possad/` ignoré par Git :

```text
acme-company/          dépôt privé de l'entreprise (exemple fictif)
├── CLAUDE.md
├── company/
├── documents/
├── tasks/
├── private/           pièces brutes, ignorées par Git
└── possad/            clone de POSSAD-Off, ignoré par Git
```

## 📏 Règles

- Ce `README.md` NE DOIT contenir **aucune donnée réelle**, pas même un nom d'entreprise ou de client.
- Le détail est dans `docs/operating-model.md` (section 5) et `docs/conventions.md` (section 7).
