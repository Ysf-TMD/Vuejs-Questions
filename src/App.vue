<template>

  <div v-if="state.value == 'error'">
    Impossible de charger le quiz
  </div>
  <div >
    <Quiz :quiz="quiz"  v-if="quiz"/>
  </div>
</template>
<script setup>
import Quiz from "@/Components/Quiz.vue";
import {onMounted, ref} from "vue";
/*------------------
Initialise Quiz component
* ------------------------*/
const quiz = ref(null)
const state = ref("loading")
onMounted(() => {
  fetch("/quiz.json")
      .then(r => {
        if (r.ok) {
          return r.json()
        }
        throw new Error("Impossible de recuperer le Fichier Json ")
      })
      .then(data => {
        quiz.value = data;
        state.value = "idle";
        console.log(state.value)
      })
      .catch(err => {
        state.value = "error"
        console.log(state.value)
      })
})
</script>