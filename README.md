# Vue 3 - Guide des Concepts Fondamentaux

Ce projet est un tutoriel pratique sur **Vue 3** avec l'**API Composition** et la syntaxe `<script setup>`. Il couvre les concepts essentiels pour créer des applications interactives.

---

## Table des matières

1. [Configuration du projet](#configuration-du-projet)
2. [Réactivité avec `ref()`](#réactivité-avec-ref)
3. [Liaison de données (Data Binding)](#liaison-de-données-data-binding)
4. [Gestion des événements](#gestion-des-événements)
5. [Rendu conditionnel](#rendu-conditionnel)
6. [Rendu de listes](#rendu-de-listes)
7. [Gestion des formulaires](#gestion-des-formulaires)
8. [Classes et styles dynamiques](#classes-et-styles-dynamiques)

---

## Configuration du projet

### Installation et démarrage

```bash
npm install          # Installer les dépendances
npm run dev          # Lancer le serveur de développement
npm run build        # Créer un build de production
```

### Structure du projet

```
tuto-vue/
├── src/
│   ├── main.js       # Point d'entrée de l'application
│   └── App.vue       # Composant racine avec les exemples
├── public/           # Assets statiques
├── index.html        # Point d'entrée HTML
└── vite.config.js    # Configuration Vite
```

---

## Réactivité avec `ref()`

### Concept

Vue 3 utilise la **réactivité** pour mettre à jour automatiquement l'interface lorsque les données changent. La fonction `ref()` crée une **référence réactive** à une valeur.

### Utilisation

```javascript
import { ref } from 'vue'

// Créer une valeur réactive
const count = ref(0)

// Accéder/modifier la valeur en JavaScript
count.value++  // On doit utiliser .value

// Dans le template, pas besoin de .value
// {{ count }} affichera automatiquement la valeur
```

### Points clés

- **En JavaScript** : utilisez `.value` pour lire ou modifier
- **Dans le template** : les refs sont automatiquement "déballées", pas besoin de `.value`
- **Objets réactifs** : pour un objet dans un ref, modifiez ses propriétés via `object.value.property`

### Exemple dans le projet

```javascript
const count = ref(0)
const increment = () => {
  count.value++  // Modification nécessite .value
}

const person = ref({
  name: "Doe",
  firstName: "John",
  age: 30
})
const randomAge = () => {
  person.value.age = Math.round(Math.random() * 100)  // Accès via .value
}
```

**Voir :** [App.vue:41-48](src/App.vue#L41-L48), [App.vue:64-71](src/App.vue#L64-L71)

---

## Liaison de données (Data Binding)

### 1. Interpolation de texte

La syntaxe **double moustache** `{{ }}` affiche des données dans le template :

```vue
<h1>Compteur : {{ count }}</h1>
```

**Voir :** [App.vue:2](src/App.vue#L2)

### 2. Liaison d'attributs avec `v-bind`

`v-bind:attribute` ou son raccourci `:attribute` lie dynamiquement des attributs HTML :

```vue
<!-- Forme complète -->
<h1 v-bind:id="`compteur-${count}`">Compteur</h1>

<!-- Raccourci (recommandé) -->
<h1 :id="`compteur-${count}`">Compteur</h1>
```

**Voir :** [App.vue:2](src/App.vue#L2)

### 3. Rendu HTML brut avec `v-html`

Pour insérer du HTML (attention aux risques XSS !) :

```vue
<p v-html="firstName"></p>
```

```javascript
const firstName = "<span>Patrick</span>"  // Sera rendu comme HTML
```

**Voir :** [App.vue:11](src/App.vue#L11), [App.vue:40](src/App.vue#L40)

---

## Gestion des événements

### Syntaxe

Utilisez `v-on:event` ou son raccourci `@event` pour écouter les événements :

```vue
<!-- Forme complète -->
<button v-on:click="increment">Incrémenter</button>

<!-- Raccourci (recommandé) -->
<button @click="increment">Incrémenter</button>

<!-- Expression inline -->
<button @click="count++">Incrémenter bis</button>
```

**Voir :** [App.vue:7-9](src/App.vue#L7-L9)

### Accès à l'événement

Les gestionnaires d'événements reçoivent automatiquement l'objet `event` :

```javascript
const increment = (event) => {
  console.log(event)  // Objet Event natif
  count.value++
}
```

**Voir :** [App.vue:42-45](src/App.vue#L42-L45)

### Modificateurs d'événements

Vue propose des **modificateurs** pour simplifier la gestion des événements :

```vue
<!-- Empêcher le comportement par défaut -->
<form @submit.prevent="addMovie">
  <input type="text">
  <button>Ajouter</button>
</form>

<button @click.prevent="randomAge">Changer age</button>
```

**Modificateurs courants :**
- `.prevent` : équivalent à `event.preventDefault()`
- `.stop` : équivalent à `event.stopPropagation()`
- `.once` : déclenché une seule fois
- `.enter`, `.esc`, etc. : filtres de touches clavier

**Voir :** [App.vue:15](src/App.vue#L15), [App.vue:33](src/App.vue#L33)

---

## Rendu conditionnel

### 1. `v-if` / `v-else`

**Supprime ou ajoute** l'élément dans le DOM selon la condition :

```vue
<div v-if="count >= 5">Bravo vous avez cliqué 5 fois</div>
<div v-else>Vous n'avez pas encore cliqué 5 fois</div>
```

- **Avantage** : économise des ressources si l'élément est rarement affiché
- **Inconvénient** : coût de suppression/création dans le DOM

**Voir :** [App.vue:5-6](src/App.vue#L5-L6)

### 2. `v-show`

**Masque l'élément** avec CSS (`display: none`) mais le garde dans le DOM :

```vue
<div v-show="count >= 5">Bravo vous avez cliqué 5 fois</div>
```

- **Avantage** : basculement rapide (pas de manipulation du DOM)
- **Inconvénient** : élément toujours présent dans le DOM

**Voir :** [App.vue:4](src/App.vue#L4)

### Quand utiliser quoi ?

- **`v-if`** : condition change rarement, ou élément coûteux à maintenir
- **`v-show`** : basculement fréquent d'affichage

---

## Rendu de listes

### Syntaxe `v-for`

Pour itérer sur un tableau et générer des éléments :

```vue
<ul>
  <li v-for="movie in movies" :key="movie">
    {{ movie }}
    <button @click="deleteMovie(movie)">Supprimer</button>
  </li>
</ul>
```

**Voir :** [App.vue:20-25](src/App.vue#L20-L25)

### L'attribut `:key`

**Obligatoire** pour que Vue puisse identifier efficacement chaque élément :

```vue
<li v-for="movie in movies" :key="movie">
```

- Utilisez une valeur **unique** (ID, nom unique, etc.)
- Évitez d'utiliser l'index si la liste peut changer d'ordre
- Permet à Vue d'optimiser les mises à jour du DOM

### Manipulation de listes

```javascript
const movies = ref(["Zero", "Matrix", "Le livre d'Ely"])

// Supprimer un élément
const deleteMovie = (movie) => {
  movies.value = movies.value.filter(m => m !== movie)
}

// Trier la liste
const sortMovies = () => {
  movies.value.sort()
}

// Ajouter un élément
const addMovie = () => {
  movies.value.push(movieName.value)
  movieName.value = ""
}
```

**Voir :** [App.vue:50-62](src/App.vue#L50-L62)

---

## Gestion des formulaires

### Liaison bidirectionnelle avec `v-model`

`v-model` crée une **liaison à double sens** entre un champ de formulaire et une variable :

```vue
<input type="text" placeholder="New film" v-model="movieName">
{{ movieName }}  <!-- Affiche la valeur en temps réel -->
```

```javascript
const movieName = ref("")
```

**Voir :** [App.vue:16](src/App.vue#L16), [App.vue:57](src/App.vue#L57)

### Fonctionnement

- L'utilisateur tape → `movieName` se met à jour automatiquement
- `movieName` change en JavaScript → le champ se met à jour
- Équivalent à `:value="movieName"` + `@input="movieName = $event.target.value"`

### Soumission de formulaire

```vue
<form @submit.prevent="addMovie">
  <input type="text" v-model="movieName">
  <button>Ajouter</button>
</form>
```

```javascript
const addMovie = (event) => {
  movies.value.push(movieName.value)
  movieName.value = ""  // Réinitialiser le champ
}
```

**Voir :** [App.vue:15-18](src/App.vue#L15-L18), [App.vue:59-62](src/App.vue#L59-L62)

---

## Classes et styles dynamiques

### 1. Classes conditionnelles

Ajoutez ou retirez des classes CSS selon une condition :

```vue
<p :class="{active: count > 5}">Test de class</p>
```

```css
.active {
  font-weight: bold;
  text-decoration: underline;
}
```

- La classe `active` s'applique **seulement si** `count > 5`
- Syntaxe : `:class="{nomClasse: condition}"`

**Voir :** [App.vue:3](src/App.vue#L3), [App.vue:76-79](src/App.vue#L76-L79)

### 2. Styles inline dynamiques

Appliquez des styles CSS directement selon des conditions :

```vue
<h1 :style="{color: count > 5 ? 'red' : 'green'}">Compteur : {{ count }}</h1>
```

- Syntaxe objet : propriétés en camelCase (`backgroundColor`, `fontSize`, etc.)
- Valeurs : strings entre guillemets (`'red'`, `'20px'`, etc.)

**Voir :** [App.vue:2](src/App.vue#L2)

---

## Résumé des concepts

| Concept | Syntaxe | Usage |
|---------|---------|-------|
| **Réactivité** | `ref()` | Créer des données réactives |
| **Interpolation** | `{{ variable }}` | Afficher des données |
| **Liaison d'attribut** | `:attr="value"` ou `v-bind:attr` | Lier dynamiquement des attributs |
| **Événements** | `@event="handler"` ou `v-on:event` | Écouter les événements utilisateur |
| **Rendu conditionnel** | `v-if`, `v-else`, `v-show` | Afficher/masquer des éléments |
| **Rendu de listes** | `v-for="item in items" :key="id"` | Générer des éléments dynamiquement |
| **Formulaires** | `v-model="variable"` | Liaison bidirectionnelle |
| **Classes dynamiques** | `:class="{classe: condition}"` | Appliquer des classes conditionnelles |
| **Styles dynamiques** | `:style="{prop: value}"` | Appliquer des styles inline |

---

## Pour aller plus loin

### Documentation officielle
- [Vue 3 Documentation](https://vuejs.org/)
- [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html)
- [API Reactivity](https://vuejs.org/api/reactivity-core.html)

### Concepts avancés à explorer
- **Composants réutilisables** : créer des composants personnalisés
- **Props et événements** : communication parent-enfant
- **Computed properties** : valeurs calculées et mises en cache
- **Watchers** : réagir aux changements de données
- **Lifecycle hooks** : exécuter du code à des moments précis
- **Composables** : réutiliser la logique métier

---

## Exercices pratiques

### Niveau débutant
1. Ajouter un bouton "Réinitialiser" qui remet le compteur à 0
2. Empêcher d'ajouter un film si le champ est vide
3. Afficher le nombre total de films dans la liste

### Niveau intermédiaire
4. Créer un filtre pour rechercher dans la liste des films
5. Ajouter une validation : empêcher les doublons dans la liste
6. Créer un compteur de clics avec historique des valeurs

### Niveau avancé
7. Implémenter un système d'édition des films existants
8. Créer un composant `MovieItem.vue` réutilisable
9. Ajouter la persistance dans le localStorage

---

## Ressources

Tutoriel vidéo original : https://youtu.be/uwmh8hc0qDQ?si=E4mOajVji7DJK7nN

---

## Licence

Projet éducatif - Libre d'utilisation pour l'apprentissage
