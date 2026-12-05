# Exercice récapitulatif JavaScript : agence de mercenaires (thème cyberpunk)

## Objectif

Tu diriges une agence de mercenaires dans une mégapole cyberpunk. Ton rôle : recruter les mercenaires, leur attribuer des contrats et gérer l'argent de l'agence.

Tu codes en JavaScript avec des classes, de l'héritage, des imports/exports et des tableaux d'objets. Pas de DOM : tout s'affiche dans la console.

---

## Arborescence

```
projet/
└── js/
    ├── main.js
    ├── Mercenaire.js
    ├── Netrunner.js
    ├── Solo.js
    ├── Contrat.js
    ├── Agence.js
    └── utils.js
```

---

## Partie 1 : classe Mercenaire

**Attributs :**

- `id`
- `pseudo`
- `age`
- `#credits` (champ privé)
- `reputation` (toujours entre 1 et 100)
- `actif` (booléen)
- `missions`

**Règles :**

- On ne doit pas pouvoir instancier `Mercenaire` directement. `new Mercenaire(...)` lève une erreur.
- Une propriété statique `Mercenaire.total` compte toutes les instances créées.
- Le getter `credits` permet de lire les crédits, mais il n'y a pas de setter.
- Le getter `rang` renvoie :
  - `"Rookie"` si la réputation est inférieure à 30
  - `"Pro"` si elle est inférieure à 70
  - `"Légende"` sinon
- Le getter `puissance` lève une erreur dans la classe de base. Chaque sous-classe doit le redéfinir.

**Méthodes :**

- `gagnerCredits(montant)` : refuse un montant inférieur ou égal à 0.
- `depenserCredits(montant)` : lève une erreur si les crédits sont insuffisants.
- `modifierReputation(points)` : accepte des points positifs ou négatifs, et garde la réputation entre 1 et 100.
- `afficher()`

---

## Partie 2 : héritage

### Netrunner extends Mercenaire

**Attributs ajoutés :** `implants` (tableau de chaînes), `piratagesReussis`

**Puissance :** `reputation + implants.length × 10`

**Méthodes :**

- `installerImplant(nom, prix)` : 5 implants maximum. Refuse un implant déjà installé.
- `pirater(difficulte)` (difficulté de 1 à 5) :
  - Réussite si `puissance ≥ difficulte × 20`.
  - En cas de réussite : +`difficulte × 3000` crédits, +5 de réputation, +1 piratage.
  - En cas d'échec : −1000 crédits. S'il n'a pas assez, ses crédits tombent à 0 et il passe inactif.
- `afficher()` : redéfinie, elle doit appeler `super.afficher()`.

### Solo extends Mercenaire

**Attributs ajoutés :** `arme`, `cybermembres`

**Puissance :** `reputation + cybermembres × 8`, plus 10 s'il a une arme.

**Méthodes :**

- `installerCybermembre(prix)` : 4 cybermembres maximum.
- `afficher()` : redéfinie, elle doit appeler `super.afficher()`.

---

## Partie 3 : classe Contrat

**Attributs :**

- `id`
- `titre`
- `recompense`
- `difficulte` (de 1 à 5)
- `statut` : `"ouvert"`, `"en cours"`, `"terminé"` ou `"échoué"`
- `mercenaireId` (vaut `null` au départ)

---

## Partie 4 : classe Agence

**Attributs :** `nom`, `mercenaires = []`, `contrats = []`, `tresorerie`

**Méthodes :**

- `recruter(...mercenaires)` : refuse ce qui n'est pas un Mercenaire et refuse un pseudo déjà pris (sans tenir compte de la casse).
- `licencier(id)` : refuse si le mercenaire a un contrat en cours.
- `rechercherParPseudo(pseudo)`
- `filtrerParType(Classe)`
- `disponibles()` : mercenaires actifs sans contrat en cours.
- `publierContrat(contrat)`
- `assignerContrat(idContrat, idMercenaire)` : le contrat doit être ouvert et le mercenaire disponible.
- `resoudreContrat(idContrat)` :
  - Réussite si `puissance ≥ difficulte × 20`.
  - En cas de réussite : le mercenaire touche 85 % de la récompense, l'agence garde 15 % dans sa trésorerie, le mercenaire gagne `difficulte × 2` de réputation et +1 mission.
  - En cas d'échec : le mercenaire perd `difficulte × 3` de réputation.
- `classement()` : trie par réputation décroissante, puis par crédits décroissants. Le tableau d'origine ne doit pas être modifié.
- `creditsTotaux()`
- `statistiquesParType()` : renvoie un objet de la forme `{ Netrunner: { nombre, credits }, Solo: { ... } }`.
- `plusRiche()` et `plusPauvre()` : avec `reduce()` uniquement, `sort()` interdit.
- `tousActifs()`
- `existeLegende()`

**Interdit dans Agence :** les boucles `for` et `while`.

---

## Partie 5 : utils.js

- `genererId(prefixe)` : renvoie des identifiants uniques et incrémentés pour chaque préfixe, par exemple `"MRC-0001"` ou `"CTR-0003"`.
- `aleatoireEntre(min, max)` : renvoie un entier, bornes incluses.
- `formaterCredits(montant)` : renvoie par exemple `"12 500 €$"`.

Le fichier doit contenir au moins un `export default` et au moins un export nommé.

---

## Partie 6 : main.js et simulations

**À créer :** 4 Netrunners, 4 Solos et 6 contrats de difficultés variées.

**Simulations à effectuer.** Chaque erreur doit être attrapée avec `try`/`catch`.

- 3 piratages, dont au moins un échec
- 1 installation d'implant valide et 1 qui doit échouer
- Recrutement d'un pseudo déjà pris
- `new Mercenaire(...)`
- 4 assignations de contrats, dont une invalide
- Résolution de tous les contrats assignés
- Licenciement d'un mercenaire

---

## Partie 7 : affichage

```
===== AGENCE NÉON =====
--- Classement ---
1. [Légende] Vex (Solo) — 45 000 €$ — rep 82
...
--- Statistiques ---
```

Affiche ensuite :

- les statistiques par type
- les crédits totaux
- la trésorerie de l'agence
- le mercenaire le plus riche et le plus pauvre
- les contrats, avec `console.table()`
- le résultat de `tousActifs()` et de `existeLegende()`

---

## Contraintes obligatoires

`import`, `export`, `export default`, `class`, `extends`, `constructor`, `super()`, `super.methode()`, `this`, `static`, `get`, `#privé`, `new.target`, `instanceof`, `throw`, `try`/`catch`, paramètres rest, déstructuration, `find()`, `findIndex()`, `filter()`, `map()`, `reduce()`, `sort()`, `some()`, `every()`, `includes()`

---

## Bonus

1. **`organiserRaid(difficulte)` dans Agence.** Tous les mercenaires disponibles y participent. Chacun gagne une somme aléatoire entre 5 000 et 20 000 €$, multipliée par 1,2 pour un Netrunner qui a au moins 3 implants. L'agence prélève 15 %. Affiche ensuite un résumé trié par gain.
2. **Version asynchrone du raid.** Chaque participation devient une `Promise` qui se termine au bout d'un délai aléatoire de 100 à 1000 ms. Utilise `async`/`await` et `Promise.all()`. Le résumé doit aussi indiquer la durée totale du raid.
