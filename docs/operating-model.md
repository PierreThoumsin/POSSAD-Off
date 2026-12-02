---
titre: Modèle de fonctionnement des agents
statut: valide
mis-a-jour: 2026-12-02
---

# Modèle de fonctionnement des agents

Ce document décrit **qui fait quoi** dans le comité d'agents de POSSAD-Off, **comment circule une demande**
et **où l'entreprise garde sa mémoire**. C'est la base de l'étape 2 de la feuille de route.

Il s'appuie sur le principe fondateur du projet : **le dirigeant décide, les agents conseillent.**

> Les passages marqués **[H1]**, **[H2]**… étaient des **hypothèses** de conception. Elles ont toutes été
> **validées par le dirigeant** ; la liste complète est en section 7.

---

## 1. Les acteurs

### 1.1 Le dirigeant (humain)

- Pose les demandes, fournit les informations, **prend toutes les décisions**.
- Est le seul à pouvoir valider une modification de la mémoire de l'entreprise (section 5).
- En phase d'activité, passe par défaut par le Chief of Staff, mais peut ouvrir à tout moment un échange direct avec un expert (voir 2.3) ;
  en phase de création, travaille directement avec chaque agent (voir 2.1).

### 1.2 Les agents

| Agent | Identifiant | Rôle en une phrase | Ce qu'il ne fait jamais |
|---|---|---|---|
| Chief of Staff | `chief-of-staff` | reçoit la demande, la découpe, rédige la consigne de chaque expert, enchaîne leurs rapports et présente le résultat | donner un avis d'expert à la place d'un expert |
| Expert finance | `finance` | trésorerie, rentabilité, prix, budget, fiscalité courante | valider une écriture ou un paiement |
| Expert juridique | `legal` | statuts, contrats, obligations légales, risques juridiques | rédiger un acte destiné à être signé sans relecture humaine |
| Expert commercial | `sales` | qui viser, quoi vendre et à quel prix : cibles, offre, tarifs, suivi des prospects, négociation | contacter un client ou s'engager sur un prix |
| Expert marketing | `marketing` | comment le dire : positionnement, messages, rédaction des documents et des emails de prise de contact | envoyer un email ou publier quoi que ce soit : il rédige des brouillons, le dirigeant envoie |

✅ **[H1] validée** : quatre experts pour commencer (finance, juridique, commercial, marketing). Le commercial décide **à qui** et **quoi** proposer ; le marketing rédige **comment** le dire. D'autres pourront être ajoutés plus tard
(ressources humaines, opérations, produit), un par un, une fois le premier agent pilote validé (étape 3).

✅ **[H2] validée** : les identifiants sont en anglais, en minuscules, pour servir plus tard de noms de fichiers
(`agents/finance.md`…), conformément aux conventions (section 2).

---

## 2. La hiérarchie

### 2.1 Deux phases

| Phase | Qui parle à qui | But |
|---|---|---|
| **Phase 1 : création** | le dirigeant travaille **directement avec chaque agent**, un par un | régler sa façon de travailler, son ton et la qualité de ses rapports, puis écrire sa fiche |
| **Phase 2 : activité** | le dirigeant passe **par défaut par le Chief of Staff**, qui fait travailler les experts ; il garde la liberté d'un échange direct avec un expert (2.3) | traiter les demandes réelles de l'entreprise |

### 2.2 Organisation en phase d'activité

```text
                 Dirigeant (humain)
                 décide, valide
                        │
                        ▼
                   Chief of Staff
          clarifie, répartit, synthétise
      ┌───────────┬─────┴─────┬───────────┐
      ▼           ▼           ▼           ▼
   Finance    Juridique   Commercial  Marketing
                 avis argumentés
```

- **Deux niveaux d'agents seulement** : un Chief of Staff et des experts. ✅ **[H3] validée** : pas de sous-experts ni de chef par domaine.
- **Les experts ne se parlent pas entre eux.** ✅ **[H4] validée** : chaque expert rend son rapport au Chief of Staff,
  qui s'en sert pour rédiger la consigne de l'expert suivant. Seul le dirigeant peut s'adresser directement à un expert (2.3).
- **Aucun agent n'agit hors du dépôt** : pas d'email, de paiement, de signature ni de déclaration.

### 2.3 Échange direct avec un expert

Le Chief of Staff reste le **point d'entrée par défaut** et l'orchestrateur des tâches. Le dirigeant garde cependant la liberté
d'ouvrir un **échange direct** avec un expert quand un point mérite d'être approfondi, challengé ou débattu.

Exemple : après avoir lu le rapport de l'expert finance sur une cotisation, le dirigeant discute directement avec lui
de ses hypothèses ou teste d'autres scénarios, sans relancer tout le circuit.

### 2.4 Boucle de re-synchronisation

Un échange direct peut décaler le reste du travail : les autres experts et le résultat final s'appuient sur l'ancien rapport.
Deux règles l'évitent :

1. **Signalement immédiat.** Dès qu'un échange direct fait évoluer ses chiffres, son analyse ou ses conclusions,
   l'expert le dit explicitement au dirigeant : « mon rapport initial change sur tel point ».
2. **Renvoi via le Chief of Staff.** Une fois les ajustements validés par le dirigeant, l'expert enregistre son rapport mis à jour
   dans le dossier de la tâche (section 3.2) et le signale au Chief of Staff. Le Chief of Staff vérifie quels autres experts
   sont concernés, leur transmet le rapport mis à jour, puis met à jour le résultat présenté au dirigeant.

✅ **[H11] validée** : le rapport mis à jour se termine par une courte mention « Modifié le AAAA-MM-JJ : ce qui change et pourquoi »,
pour que le Chief of Staff et les autres experts voient tout de suite la différence avec la version précédente.

---

## 3. Le circuit d'une demande

| Étape | Qui | Ce qui se passe |
|---|---|---|
| 1. Demande | dirigeant | transmet la demande ou le document reçu (email, courrier, facture…), en langage courant |
| 2. Cadrage | Chief of Staff | reformule la demande, lit la mémoire de l'entreprise, **pose les questions manquantes** au dirigeant |
| 3. Plan | Chief of Staff | découpe la tâche, choisit les experts concernés et l'**ordre** de passage |
| 4. Consignes et rapports | Chief of Staff, experts | rédige la consigne précise d'un expert, reçoit son rapport, puis rédige la consigne du suivant en tenant compte des rapports déjà reçus |
| 5. Résultat | Chief of Staff | rassemble les rapports et présente le résultat : réponse prête, actions à faire, ou options si les experts divergent |
| 6. Décision | dirigeant | valide, choisit une option, ou demande un complément (retour à l'étape 2) |
| 7. Trace | Chief of Staff | propose une entrée `DEC-NNN` pour le registre si une décision a été prise ; le dirigeant la valide |

### Deux façons d'enchaîner les experts

✅ **[H5] validée** : le Chief of Staff choisit le mode à l'étape 3. **Avant l'exécution**, il l'annonce au dirigeant
avec une brève justification et **consigne ce choix dans le dossier de la tâche** (section 3.2).

| Mode | Quand | Comment |
|---|---|---|
| **En chaîne** (par défaut) | il y a une dépendance : l'analyse d'un expert s'appuie sur le rapport d'un autre | l'expert suivant n'est sollicité **qu'une fois le rapport du précédent enregistré** dans le dossier de la tâche ; sa consigne en tient compte |
| **En parallèle** | les angles sont indépendants, pour gagner du temps ou recueillir des avis sans biais | plusieurs experts sont sollicités en même temps ; chacun répond sans voir les autres ; le Chief of Staff consolide et archive l'ensemble, et présente les désaccords selon la section 4 |

**Qui déclenche les experts.** Les fils ne se parlent pas (section 3.1) : c'est **le dirigeant** qui ouvre le fil de chaque expert
et lui demande de traiter sa consigne à partir du dossier de la tâche. En chaîne, il attend que le rapport précédent soit
enregistré avant d'ouvrir le fil suivant ; en parallèle, il peut lancer plusieurs fils en même temps.

**Exemple en chaîne : un courrier de cotisation trimestrielle reçu d'une caisse de retraite**

1. Le dirigeant transmet le courrier au Chief of Staff.
2. Le Chief of Staff annonce le mode « en chaîne » (le calcul financier dépend du montant légal), puis rédige la consigne de l'expert **juridique** dans le dossier de la tâche ; le dirigeant la lui transmet dans le fil `JURIDIQUE`. Elle demande : quel montant est réellement dû selon la loi, sur quelle base, avec quelle échéance ?
3. L'expert juridique enregistre son rapport dans le dossier de la tâche.
4. Le Chief of Staff lit ce rapport et rédige la consigne de l'expert **finance** : impact sur la trésorerie, date de paiement conseillée, écriture à prévoir.
5. Le dirigeant transmet cette consigne dans le fil `FINANCE` ; l'expert finance enregistre son rapport dans le dossier.
6. Le Chief of Staff présente au dirigeant le résultat : montant dû, échéance, action à faire, et si besoin un brouillon de réponse.
7. **Le dirigeant paie et répond lui-même** : aucun agent ne paie ni n'envoie (section 2.2).

✅ **[H6] validée** : une demande simple qui ne touche qu'un domaine peut n'aller qu'à un seul expert ; le Chief of Staff le dit
explicitement (« seul l'expert finance a été consulté »).

### 3.1 Fils continus par agent

Un agent dans un fil de discussion **ne peut pas écrire automatiquement dans le fil d'un autre agent**.
Les **fichiers du projet** servent donc de lien fiable entre les fils.

Le dirigeant garde un fil de discussion dédié et continu pour chaque agent
(`CHIEF OF STAFF`, `FINANCE`, `JURIDIQUE`, `COMMERCIAL`, `MARKETING`). Il peut y consulter l'historique, débattre
en direct avec l'agent (2.3), ou lui demander de travailler sur une tâche en cours à partir des fichiers du projet.

### 3.2 Dossier de tâche

Le Chief of Staff s'appuie sur les fichiers du projet pour orchestrer chaque tâche. Chaque tâche a son dossier, qui rassemble :

- la demande d'origine et les documents reçus ;
- les consignes envoyées et les rapports de chaque expert sollicité ;
- les décisions actées ;
- les documents produits : brouillons de réponse, calculs, etc.

✅ **[H12] validée** : ce dossier contient des données réelles : il est rangé dans le **dépôt privé de l'entreprise** (section 5),
sous `tasks/AAAA-MM-JJ-sujet-court/`, par exemple `tasks/2026-12-02-quarterly-contribution/`.
Les pièces brutes reçues (courrier scanné, relevé…) restent dans `private/` ; le dossier de tâche y renvoie.

✅ **[H13] validée** : le dossier est **créé dès le début de la tâche**, et pas seulement à la fin : c'est par lui que les rapports
passent d'un fil à l'autre pendant la tâche. Le Chief of Staff le complète à la clôture.

**Règle de cohérence.** Toute modification validée lors d'un échange direct DOIT être répercutée dans le dossier
de la tâche (et déclencher la re-synchronisation, 2.4 si nécessaire), pour que la trace finale reflète la version validée.

### Format commun d'un rapport d'expert

```markdown
### Rapport de l'expert <domaine>

- Recommandation : <une phrase>
- Arguments : <3 points maximum>
- Risques : <ce qui peut mal tourner>
- Hypothèses : <ce que l'expert a supposé faute d'information>
- Niveau de confiance : faible · moyen · élevé
```

---

## 4. Présenter les avis contradictoires

Faire ressortir les contradictions est un **objectif** du projet, pas un défaut. Le Chief of Staff NE DOIT PAS
les gommer ni trancher à la place du dirigeant.

La synthèse suit toujours la même structure :

1. **La question**, reformulée en une phrase.
2. **Les points d'accord** entre experts.
3. **Les désaccords**, présentés dans un tableau :

   | Sujet | Finance | Juridique | Commercial | Marketing |
   |---|---|---|---|---|
   | Faut-il baisser le prix ? | ❌ marge trop faible | — sans objet | ✅ nécessaire pour signer | ❌ abîme l'image haut de gamme |

4. **Les options** (2 à 4, concrètes), chacune avec ses avantages, ses inconvénients, ses impacts et les experts qui la soutiennent.
5. **Ce qui manque** pour décider (informations, chiffres à vérifier).

### Recommandation du Chief of Staff : selon l'enjeu

✅ **[H7] validée** : le Chief of Staff adapte sa synthèse à l'enjeu de la décision.

| Enjeu | Exemples | Ce que fait le Chief of Staff |
|---|---|---|
| **Décision structurante ou sensible** (par défaut) | stratégie, prix, engagements, conformité, enjeux budgétaires, risques significatifs | présente les faits, les divergences sans les masquer et 2 à 4 options ; **ne donne aucune recommandation** : le dirigeant décide seul |
| **Arbitrage mineur**, à faible impact | choix de formulation, ordre de traitement, détail sans conséquence financière ou juridique | PEUT ajouter une recommandation, clairement séparée des avis des experts |

Dans tous les cas, le Chief of Staff donne sa recommandation **si le dirigeant la demande explicitement**.
En cas de doute sur le niveau d'enjeu, la décision est traitée comme **structurante** (pas de recommandation).

---

## 5. La mémoire de l'entreprise

Les agents ne se souviennent de rien d'une conversation à l'autre : la mémoire de l'entreprise est donc **écrite dans des fichiers**
et **lue par le Chief of Staff avant chaque demande**.

✅ **[H8] validée** : la méthode et les données réelles vivent dans **deux sortes de dépôts séparés**.

| Dépôt | Visibilité | Contenu |
|---|---|---|
| `POSSAD-Off` (ce dépôt) | **public** | la méthode : conventions, fiches des agents, `templates/company/` avec des **modèles vides et des exemples fictifs** |
| un dépôt par entreprise, par exemple `acme-company` | **privé** | la mémoire réelle de l'entreprise et ses dossiers de tâche |

Structure d'un dépôt d'entreprise :

```text
acme-company/
├── CLAUDE.md       charge le modèle de fonctionnement et les fiches des agents depuis possad/
├── company/        mémoire de l'entreprise (fichiers ci-dessous)
├── documents/      documents de référence validés : business plan, pitch deck, supports de communication
├── tasks/          un dossier par tâche : AAAA-MM-JJ-sujet-court/ (section 3.2)
├── private/        pièces brutes sensibles, ignoré par Git, jamais envoyé sur GitHub
└── possad/         clone de POSSAD-Off (la méthode et les agents), ignoré par Git
```

**On ouvre le dépôt de l'entreprise, pas `POSSAD-Off`.** C'est le dépôt d'entreprise qui contient `POSSAD-Off`,
cloné dans un dossier `possad/` ignoré par Git, et non l'inverse. Ainsi :

- les agents ne voient **qu'une entreprise à la fois** : aucun risque de mélanger les données de deux entreprises ;
- la méthode reste à **un seul endroit** : `POSSAD-Off`, sauvegardé dans son propre dépôt public ;
- `possad/` n'est jamais versionné dans le dépôt d'entreprise : il n'y a donc aucune copie à maintenir.

Le dépôt d'entreprise n'est pas autonome : sans `possad/`, il n'a pas d'agents. Son `README.md` le rappelle.

**Avec une session Claude dans le cloud**, le dépôt d'entreprise et `POSSAD-Off` sont ajoutés tous les deux au projet :
ils sont alors téléchargés **côte à côte**, et non l'un dans l'autre. Le Chief of Staff cherche donc la méthode
dans `possad/` ou, à défaut, dans le dépôt `POSSAD-Off` voisin.

Pourquoi deux dépôts : les données réelles sont **sauvegardées et historisées** sur GitHub (ce qu'un dossier ignoré par Git ne permet pas),
la séparation avec le dépôt public est nette, et chaque entreprise a sa mémoire, sans mélange.

Le Chief of Staff lit `company/` avant chaque demande. Les fichiers sont les mêmes que les modèles de `templates/company/` :

| Fichier | Contenu | Mis à jour |
|---|---|---|
| `company-profile.md` | identité, activité, forme juridique, juridiction, effectif | rarement |
| `key-figures.md` | chiffres clés : chiffre d'affaires, trésorerie, marge, nombre de clients… avec leur date | régulièrement |
| `decision-register.md` | décisions du dirigeant, numérotées `DEC-NNN` | à chaque décision |
| `risk-register.md` | risques identifiés, leur gravité et leur suivi | quand un risque apparaît ou évolue |

Ces fichiers portent l'en-tête YAML (conventions, section 3). **Seul le dirigeant valide une modification** :
un agent propose, le dirigeant accepte.

✅ **[H15] validée** : le dossier `documents/` rassemble les **versions validées** des documents de référence de l'entreprise :
business plan, pitch deck, plaquette, supports de communication. Il est séparé de `company/` parce que ces documents sont longs :
le Chief of Staff ne les lit pas à chaque demande, seulement quand la tâche le demande. Chaque document est produit par une tâche
(par exemple `tasks/2026-12-15-business-plan/`, en chaîne : commercial → finance → marketing), puis sa version validée est copiée
dans `documents/`. Les chiffres clés qu'il contient sont reportés dans `company/key-figures.md`.

✅ Validé par le dirigeant : les quatre fichiers de `company/` suffisent pour démarrer.

✅ **[H14] validée** : les fiches des agents ne sont **jamais recopiées**. Elles n'existent que dans `POSSAD-Off`,
que chaque dépôt d'entreprise lit dans son dossier `possad/`. Pour profiter d'une nouvelle version des agents,
il suffit de mettre ce clone à jour (`git pull` dans `possad/`).

✅ **[H16] validée** : le « sous-module » Git (la façon officielle d'inclure un dépôt dans un autre) n'est **pas** utilisé :
il figerait la version des agents, mais il est réputé piégeux. Un simple clone ignoré par Git suffit.

### Règles de confidentialité

✅ **[H9] validée** :

| Donnée | Où | Sur GitHub |
|---|---|---|
| exemples, modèles, données fictives (« Entreprise Exemple SAS ») | `POSSAD-Off` | ✅ public |
| chiffres, décisions, risques, rapports des agents, brouillons | dépôt de l'entreprise : `company/`, `tasks/` | ✅ privé |
| pièces brutes : pièces d'identité, relevés bancaires, contrats signés, données personnelles de salariés ou de clients | dépôt de l'entreprise : `private/` | ❌ jamais |

- **Aucune donnée réelle** dans le dépôt public `POSSAD-Off`, ni dans ses exemples.
- Un dossier de tâche **renvoie** à une pièce brute rangée dans `private/` (par son nom de fichier) au lieu de la copier.
- Un agent qui s'apprête à écrire une donnée réelle dans `POSSAD-Off`, ou une pièce brute hors de `private/`,
  DOIT s'arrêter et le signaler (conventions, section 7).

### Format d'une entrée du registre des décisions

```markdown
## DEC-001 : <titre court>

- Date : AAAA-MM-JJ
- Question : <la question posée>
- Décision : <ce que le dirigeant a décidé>
- Raisons : <pourquoi>
- Experts consultés : finance, juridique
- Option écartée : <ce qui n'a pas été retenu, et pourquoi>
- À revoir le : AAAA-MM-JJ (facultatif)
```

✅ **[H10] validée** : une décision n'est jamais supprimée. Si elle change, une nouvelle entrée la remplace et l'ancienne porte
la mention « remplacée par DEC-NNN ».

---

## 6. Ce qui viendra ensuite

- Une fiche par agent (`agents/<identifiant>.md`), en commençant par **un agent pilote** (étape 3 de la feuille de route).
- Les modèles de documents (avis, synthèse, entrée de registre) dans `templates/`.
- Les commandes Claude Code pour lancer une demande au comité.
- Une **procédure de paramétrage**, au début de l'utilisation de POSSAD pour une entreprise : pays, forme juridique,
  règles locales (création, fiscalité, cotisations…). Aucune règle propre à un pays n'est fixée dans ce document.

---

## 7. Hypothèses validées

| N° | Hypothèse | Section |
|---|---|---|
| H1 | ✅ validée : quatre experts au départ : finance, juridique, commercial, marketing | 1.2 |
| H2 | ✅ validée : identifiants d'agents en anglais (`chief-of-staff`, `finance`, `legal`, `sales`, `marketing`) | 1.2 |
| H3 | ✅ validée : deux niveaux seulement, Chief of Staff et experts | 2.2 |
| H4 | ✅ validée : les experts ne se parlent pas, tout passe par le Chief of Staff | 2.2 |
| H5 | ✅ validée : le Chief of Staff choisit le mode (chaîne par défaut, parallèle si angles indépendants), l'annonce avec justification et le consigne dans le dossier de tâche | 3 |
| H6 | ✅ validée : une demande simple peut n'aller qu'à un seul expert, en le signalant | 3 |
| H7 | ✅ validée : pas de recommandation du Chief of Staff sur les décisions structurantes ; seulement sur demande ou pour un arbitrage mineur | 4 |
| H8 | ✅ validée : `POSSAD-Off` public (méthode, modèles) + un dépôt privé par entreprise (`company/`, `documents/`, `tasks/`, `private/`), qui contient un clone de `POSSAD-Off` dans `possad/` | 5 |
| H9 | ✅ validée : rien de réel dans le dépôt public ; pièces brutes uniquement dans `private/` du dépôt d'entreprise | 5 |
| H10 | ✅ validée : une décision n'est jamais supprimée, seulement remplacée | 5 |
| H11 | ✅ validée : un rapport mis à jour se termine par la mention « Modifié le … : ce qui change et pourquoi » | 2.4 |
| H12 | ✅ validée : les dossiers de tâche sont dans `tasks/AAAA-MM-JJ-sujet-court/` du dépôt privé de l'entreprise | 3.2 |
| H13 | ✅ validée : le dossier de tâche est créé dès le début de la tâche, et complété à la fin | 3.2 |
| H14 | ✅ validée : fiches des agents jamais recopiées ; chaque dépôt d'entreprise les lit dans son clone `possad/` | 5 |
| H15 | ✅ validée : dossier `documents/` pour les versions validées du business plan, du pitch deck et des supports de communication | 5 |
| H16 | ✅ validée : pas de sous-module Git, un simple clone de `POSSAD-Off` ignoré par Git | 5 |
