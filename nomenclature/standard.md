# HashCode Founder Lab — Standard de nomenclature

**Fichier :** `nomenclature/standard.md`
**Version :** `1.0`
**Statut :** Draft de référence
**Périmètre :** dépôt `hashcode-founder-lab`

---

## 1. Objet

Ce document définit les conventions officielles de nommage et d'identification utilisées dans le référentiel **HashCode Founder Lab**.

Il constitue la référence pour :

* les identifiants ;
* les codes des objets pédagogiques ;
* les conventions de nommage ;
* la hiérarchie des objets ;
* le versioning ;
* les statuts ;
* les relations entre objets ;
* l'utilisation de ces identifiants dans GitHub et dans l'interface future.

L'objectif est de garantir une nomenclature :

* cohérente ;
* stable ;
* unique ;
* lisible ;
* extensible ;
* exploitable par une interface logicielle.

---

# 2. Principes fondamentaux

## 2.1 Un identifiant identifie

Un identifiant sert à identifier un objet de manière unique.

Il ne doit pas contenir inutilement toutes les informations relatives à cet objet.

Exemple :

```text
HFL-KDQ-01-S01
```

identifie une séance.

Le titre, la description, le niveau, le statut ou la version sont des **métadonnées**.

---

## 2.2 Les métadonnées décrivent

Un objet peut être décrit par des propriétés telles que :

```yaml
id: HFL-KDQ-01-S01
name: Cadrage
type: session
parent: HFL-KDQ-01
version: 1.0
status: draft
```

Le changement d'une métadonnée ne doit pas modifier l'identifiant de l'objet.

---

## 2.3 Les identifiants sont stables

Une fois attribué, un identifiant officiel :

* ne change pas lorsque le nom change ;
* ne change pas lorsque le contenu évolue ;
* ne dépend pas d'une version ;
* ne doit pas être réutilisé pour un autre objet.

Exemple :

```text
HFL-KDQ-01-S01
```

reste l'identifiant de la séance 1 même si son titre évolue.

---

## 2.4 Les identifiants sont uniques

Deux objets différents ne doivent jamais partager le même identifiant.

Exemple interdit :

```text
HFL-KDQ-01-S01 = Cadrage

HFL-KDQ-01-S01 = Introduction
```

Un changement de contenu nécessite une évolution de l'objet, pas une réutilisation de son identifiant pour un autre objet.

---

## 2.5 Identité et version sont séparées

L'identifiant indique **quel objet** nous sommes en train de consulter.

La version indique **quelle évolution de cet objet** est utilisée.

Exemple :

```text
ID       : HFL-KDQ-01-S01
Version  : 1.2
```

Une nouvelle version ne crée donc pas un nouvel identifiant.

---

# 3. Hiérarchie des objets pédagogiques

Le périmètre initial de HFL-KDQ-01 utilise la hiérarchie suivante :

```text
Programme
    ↓
Séance
    ↓
Notion
    ↓
Exercice
    ↓
Activité
    ↓
Livrable
    ↓
Évaluation
```

Cette hiérarchie représente la structure pédagogique principale du curriculum.

Les objets transverses tels que les feedbacks ou les validations sont associés aux objets pédagogiques par leurs relations et leurs métadonnées.

---

# 4. Programme

## 4.1 Format

```text
HFL-KDQ-01
```

## 4.2 Décomposition

```text
HFL = HashCode Founder Lab
KDQ = Knowledge, Documentation & Quality
01  = premier curriculum de cette famille
```

## 4.3 Exemple

```text
HFL-KDQ-01
```

**Nom :**

> Knowledge, Documentation & Quality

---

# 5. Séance

Une séance représente une unité principale d'enseignement dans le curriculum.

## 5.1 Format

```text
HFL-KDQ-01-S01
```

## 5.2 Exemple

```text
HFL-KDQ-01-S01
```

**Nom :**

> Séance 1 — Cadrage

---

## 5.3 Séquence

Les séances sont numérotées de manière séquentielle :

```text
HFL-KDQ-01-S01
HFL-KDQ-01-S02
HFL-KDQ-01-S03
HFL-KDQ-01-S04
HFL-KDQ-01-S05
HFL-KDQ-01-S06
```

---

# 6. Notion

Une notion représente un concept pédagogique enseigné dans une séance.

## 6.1 Format

```text
HFL-KDQ-01-S01-N01
```

## 6.2 Exemple

```text
HFL-KDQ-01-S01-N01
```

**Nom :**

> Cadrage

Autre exemple :

```text
HFL-KDQ-01-S01-N08
```

**Nom :**

> Information, procédure et preuve

---

# 7. Exercice

Un exercice représente une activité pédagogique destinée à vérifier ou renforcer la compréhension d'une notion.

## 7.1 Format

```text
HFL-KDQ-01-S01-EX01
```

## 7.2 Exemple

```text
HFL-KDQ-01-S01-EX01
```

**Nom :**

> Contexte ou problème ?

---

# 8. Activité

Une activité représente une activité pratique ou collaborative réalisée dans le cadre de la séance.

## 8.1 Format

```text
HFL-KDQ-01-S01-ACT01
```

## 8.2 Exemple

```text
HFL-KDQ-01-S01-ACT01
```

**Nom :**

> Cartographie des besoins

---

# 9. Livrable

Un livrable représente un résultat concret attendu du programme.

## 9.1 Format

Pour un livrable global du programme :

```text
HFL-KDQ-01-LIV01
```

## 9.2 Exemple

```text
HFL-KDQ-01-LIV01
```

**Nom :**

> Bibliothèque de 10 prompts utiles

Autres exemples :

```text
HFL-KDQ-01-LIV02
```

> Checklist QA

```text
HFL-KDQ-01-LIV03
```

> Squelette du guide d'intégration

```text
HFL-KDQ-01-LIV04
```

> Modèle de journal de bord

---

## 9.3 Relation avec une séance

Un livrable peut être produit pendant une séance donnée sans intégrer le code de cette séance dans son identifiant principal.

Exemple :

```text
HFL-KDQ-01-LIV02
```

peut être construit pendant :

```text
HFL-KDQ-01-S05
```

La relation entre les deux est enregistrée dans les métadonnées.

---

# 10. Évaluation

Une évaluation permet de vérifier les acquis ou la qualité d'un livrable.

## 10.1 Format

```text
HFL-KDQ-01-S01-EVAL01
```

## 10.2 Exemple

```text
HFL-KDQ-01-S01-EVAL01
```

**Nom :**

> Évaluation — Cadrage

---

# 11. Objets transverses

Certains objets peuvent être associés à plusieurs types de ressources.

Ils utilisent une nomenclature indépendante de la hiérarchie pédagogique.

## Exemple : feedback

```text
FB-001
```

Le feedback contient ensuite les métadonnées permettant de déterminer sa cible :

```yaml
id: FB-001
target: HFL-KDQ-01-S01-EX01
author: ...
date: ...
status: ...
```

Le principe est :

> **Ne pas encoder dans l'identifiant les relations qui peuvent évoluer.**

---

# 12. Registre des identifiants

Tout identifiant officiel doit être enregistré dans :

```text
nomenclature/registry.yml
```

Le registre constitue la source de vérité des identifiants attribués.

Aucun identifiant officiel ne doit être créé uniquement :

* dans un nom de fichier ;
* dans une issue GitHub ;
* dans une Pull Request ;
* dans l'interface ;
* dans une conversation.

L'identifiant doit d'abord être enregistré dans le registre officiel.

---

# 13. Convention de nommage des identifiants

Les identifiants suivent les règles suivantes :

### 13.1 Majuscules

Les codes sont écrits en majuscules.

Correct :

```text
HFL-KDQ-01-S01
```

Incorrect :

```text
hfl-kdq-01-s01
```

---

### 13.2 Séparateur

Le séparateur utilisé entre les niveaux est :

```text
-
```

---

### 13.3 Numérotation

Les séquences locales utilisent deux chiffres lorsque cela est applicable :

```text
01
02
03
...
09
10
11
```

---

### 13.4 Aucun espace

Un identifiant ne contient jamais d'espace.

Correct :

```text
HFL-KDQ-01-S01-N01
```

Incorrect :

```text
HFL KDQ 01 S01 N01
```

---

# 14. Convention de nommage des fichiers

Les fichiers doivent utiliser :

* des lettres minuscules ;
* des chiffres lorsque nécessaires ;
* des tirets pour séparer les mots ;
* une extension cohérente avec le contenu.

Exemples :

```text
syllabus.md
objectives.md
session-01-cadrage.md
exercise-01-contexte-probleme.md
```

Les noms de fichiers sont des noms techniques.

Ils ne remplacent pas l'identifiant officiel de l'objet.

---

# 15. Métadonnées minimales

Chaque objet pédagogique doit pouvoir être décrit par un bloc de métadonnées adapté à son type.

Structure minimale :

```yaml
id: HFL-KDQ-01-S01
type: session
name: Cadrage
parent: HFL-KDQ-01
version: 1.0
status: draft
```

Des propriétés supplémentaires peuvent être ajoutées selon le type d'objet.

Exemple pour une séance :

```yaml
id: HFL-KDQ-01-S01
type: session
name: Cadrage
parent: HFL-KDQ-01
version: 1.0
status: draft
duration_minutes: 120
```

---

# 16. Types d'objets

Le champ `type` utilise un vocabulaire contrôlé.

Jeu initial :

```text
program
session
notion
exercise
activity
deliverable
assessment
feedback
```

De nouveaux types peuvent être ajoutés uniquement après modification du présent standard.

---

# 17. Statuts

Le cycle de vie initial d'un objet utilise les statuts suivants :

```text
draft
review
active
deprecated
archived
```

## `draft`

Objet en cours de création.

## `review`

Objet soumis à une revue.

## `active`

Objet validé et utilisable.

## `deprecated`

Objet encore conservé mais qui ne doit plus être utilisé comme référence principale.

## `archived`

Objet conservé uniquement pour historique ou traçabilité.

---

# 18. Versioning

Le référentiel utilise une version sémantique simplifiée :

```text
vMAJOR.MINOR
```

Exemples :

```text
v1.0
v1.1
v1.2
v2.0
```

### Version majeure

Utilisée lorsqu'un changement important modifie la structure, le sens ou l'utilisation de l'objet.

### Version mineure

Utilisée pour :

* corrections ;
* précisions ;
* améliorations ;
* ajouts non destructifs.

---

# 19. Relation entre version et identifiant

Une version ne crée jamais un nouvel identifiant.

Exemple :

```text
HFL-KDQ-01-S01
```

peut évoluer :

```text
HFL-KDQ-01-S01
v1.0
    ↓
v1.1
    ↓
v2.0
```

L'identifiant reste inchangé.

---

# 20. Parenté et relations

Les relations hiérarchiques doivent être représentées par les champs de métadonnées.

Exemple :

```yaml
id: HFL-KDQ-01-S01-N03
type: notion
parent: HFL-KDQ-01-S01
```

Ainsi :

```text
HFL-KDQ-01
    └── HFL-KDQ-01-S01
            └── HFL-KDQ-01-S01-N03
```

Les relations supplémentaires peuvent être représentées explicitement :

```yaml
prerequisites:
  - HFL-KDQ-01-S01-N01

related_exercises:
  - HFL-KDQ-01-S01-EX03

related_deliverables:
  - HFL-KDQ-01-LIV03
```

---

# 21. Règles de non-réutilisation

Un identifiant supprimé, archivé ou déprécié ne doit jamais être attribué à un nouvel objet.

Exemple :

```text
HFL-KDQ-01-S03
```

si cette séance est supprimée, son identifiant reste réservé à cette ancienne séance.

Le prochain objet reçoit un nouvel identifiant.

---

# 22. Évolution de la nomenclature

Toute modification de ce standard doit :

1. être proposée ;
2. être revue ;
3. être validée ;
4. être versionnée ;
5. être inscrite dans le changelog.

Une modification du standard ne doit pas modifier rétroactivement l'identité des objets existants sans décision explicite.

---

# 23. Baseline structurelle

L'arborescence actuelle du dépôt constitue la **baseline structurelle** du projet.

Le présent standard définit les règles de nomenclature **à l'intérieur de cette architecture**.

Il ne permet pas de :

* renommer les répertoires existants sans décision ;
* déplacer les curricula ;
* remplacer l'organisation actuelle ;
* créer une seconde architecture parallèle.

Toute évolution structurelle doit être traitée comme une décision de gouvernance distincte.

---

# 24. Exemple complet

Pour une séance :

```yaml
id: HFL-KDQ-01-S01
type: session
name: Cadrage
parent: HFL-KDQ-01
version: 1.0
status: active
```

Une notion :

```yaml
id: HFL-KDQ-01-S01-N08
type: notion
name: Information, procédure et preuve
parent: HFL-KDQ-01-S01
version: 1.0
status: active
```

Un exercice :

```yaml
id: HFL-KDQ-01-S01-EX04
type: exercise
name: Information, procédure ou preuve
parent: HFL-KDQ-01-S01
version: 1.0
status: draft
```

Un livrable :

```yaml
id: HFL-KDQ-01-LIV02
type: deliverable
name: Checklist QA
parent: HFL-KDQ-01
version: 1.0
status: draft
```

---

# 25. Règle fondamentale

> **L'identifiant est stable. Le nom peut évoluer. Les métadonnées peuvent évoluer. La version évolue avec le contenu. Le registre conserve l'identité.**

Cette règle constitue le principe central de la nomenclature HashCode Founder Lab.
