# 🏢 Nom de l'entreprise

## 🎯 Rôle

Mémoire réelle de l'entreprise : profil, chiffres, décisions, risques et dossiers de tâche.
Les agents qui travaillent dessus viennent de [POSSAD-Off](https://github.com/PierreThoumsin/POSSAD-Off).

## 🔒 Confidentialité

⚠️ Ce dépôt DOIT rester **privé**. Les pièces brutes (pièces d'identité, relevés bancaires, contrats signés,
données de salariés ou de clients) vont dans `private/`, jamais envoyé sur GitHub.

## 🚀 Démarrer

1. Créer un dépôt **privé** vide sur GitHub, puis y copier les fichiers de `templates/company-repo/` de POSSAD-Off.
2. Remplacer « Nom de l'entreprise » dans le titre ci-dessus.
3. Cloner la méthode dans le dossier `possad/`, à la racine de ce dépôt :

   ```bash
   git clone https://github.com/PierreThoumsin/POSSAD-Off.git possad
   ```

4. Copier `possad/templates/company/company-profile.md` dans `company/company-profile.md`.
5. Ouvrir **ce dépôt** dans Claude Code : `CLAUDE.md` charge la méthode depuis `possad/`.

Sans `possad/`, ce dépôt n'a pas d'agents. Pour mettre les agents à jour : `git pull` dans `possad/`.

## 📂 Structure

```text
.
├── CLAUDE.md     charge la méthode depuis possad/
├── .github/      modèle de PR et appel des contrôles de POSSAD-Off
├── company/      profil, chiffres clés, registres des décisions et des risques
├── documents/    versions validées : business plan, pitch deck, supports
├── tasks/        un dossier par tâche : AAAA-MM-JJ-sujet-court/
├── private/      pièces brutes, ignoré par Git
└── possad/       clone de POSSAD-Off, ignoré par Git
```

`documents/` et `tasks/` sont créés à leur premier usage.

## 📏 Règles

Les conventions de POSSAD-Off s'appliquent ici. Chaque PR est contrôlée par les workflows de POSSAD-Off,
appelés depuis `.github/workflows/possad-checks.yml` : aucune règle n'est recopiée dans ce dépôt.
