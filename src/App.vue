<template>
  <h1 v-bind:id="`compteur-${count}`" :style="{color: count > 5 ? 'red' : 'green'}">Compteur : {{ count }}</h1> <!--On peut mettre juste : à la place de v-bind-->
  <p :class="{active: count > 5}">Test de class</p> <!--On peut lier une classe dynamiquement-->
  <div v-show="count >= 5">Bravo vous avez cliqué 5 fois</div> <!--Afficher ou masque un élément-->
  <div v-if="count >= 5">Bravo vous avez cliqué 5 fois</div><!--Supprimer l'élément du DOM ou masquer-->
  <div v-else>Vous n'avez pas encore cliqué 5 fois</div>
  <button v-on:click="increment">Incrémenter</button>
  <button @:click="decrement">Décrémenter</button> <!--On peut remplacer v-on par @-->
  <button @:click="count++">Incrémenter bis</button> <!--On peut faire un simple count++ ici-->

  <p v-html="firstName"></p>

  <!--Les boucles-->
  <!--Ajouter nouveau film-->
  <form @submit.prevent="addMovie">
    <input type="text" placeholder="New film" v-model="movieName"> {{ movieName }}
    <button>Ajouter</button>
  </form>
  <button @click="sortMovies">Réorganiser</button>
  <ul>
    <li 
    v-for="movie in movies"
    :key="movie"
    >{{ movie }} <button @click="deleteMovie(movie)">Supprimer</button></li>
  </ul>

  <!--Personnes-->
  <ul>
    <li>{{ person.firstName }}</li>
    <li>{{ person.name }}</li>
    <li>{{ person.age }}</li>
  </ul>
  <button @click.prevent="randomAge">Changer age</button>
</template>


<script setup>
import {ref} from 'vue'

const firstName = "<span>Patrick</span>"
const count = ref(0)
const increment = (event) => {
  console.log(event) // listener d'event
  count.value++
}
const decrement = () => {
  count.value--
}

const movies = ref(["Zero", "Matrix", "Le livre d'Ely"])
const deleteMovie = (movie) => {
  movies.value = movies.value.filter(m => m != movie)
}
const sortMovies = () => {
  movies.value.sort()
}
const movieName = ref("")

const addMovie = (event) => {
  movies.value.push(movieName.value)
  movieName.value = ""
}

const person = ref({
  name: "Doe",
  firstName: "John",
  age: 30
})
const randomAge = () => {
  person.value.age = Math.round(Math.random() * 100)
}
</script>


<style>
.active {
  font-weight: bold;
  text-decoration: underline;
}
</style>