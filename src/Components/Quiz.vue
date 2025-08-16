<template>
  <div>
    <h1>
      {{ quiz.title }}
    </h1>
    <Progress :value="step" :max="quiz.questions.length -1 "/>
    <Question :question="question" v-if="state=='question'" @answer="addAnswer"/>
    <Recap v-if="state=='recap'" :answers="answers" :quiz="quiz"/>


  </div>
</template>
<script setup>
import Progress from "@/Components/Progress.vue";
import {computed, ref} from "vue";
import Question from "@/Components/Question.vue";
import Recap from "@/Components/Recap.vue";

const props = defineProps({
  quiz: Object
})

const step = ref(0);

const question = computed(() => {
  return props.quiz.questions[step.value]
})

const state = ref("question")
const answers = ref(props.quiz.questions.map(() => null))
const addAnswer = (answer) => {
  /* Get answer by step and save it in answers */
  answers.value[step.value] = answer
  if (step.value === props.quiz.questions.length - 1) {
    state.value = "recap"
  } else {
    step.value++
  }

}

</script>