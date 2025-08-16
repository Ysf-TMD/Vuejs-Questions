<template>
  <div class="question">
    <h3>{{ question.question }}</h3>
    <div class="mt-2">
      <ul>
        <li v-for="(choice , index )  in randomChoices" :key="choice">
          <Answer
              v-model="answer"
              :id="`answer${choice}`"
              :disabled="hasAnswer"
              :value="choice"
              :correctAnswer="question.correct_answer"
              @change="onAnswer"
          />

        </li>
      </ul>

      <!--<div class="text-end">
        <button
            :disabled="!hasAnswer"
            @click="emits('answer', answer)" class="btn btn-sm btn-primary">
          Question suivant
        </button>
      </div>
-->
    </div>
  </div>
</template>
<script setup>
import {computed, onMounted, onUnmounted, ref, watch} from "vue";
import {shuffleArray} from "@/functions/array.js";
import Answer from "@/Components/Answer.vue";

const props = defineProps({
  question: Object,
})
/*---------------------------------------------------
Binding This Component With The Parent Using  Emits
----------------------------------------------------*/
const answer = ref(null)
const emits = defineEmits(["answer"])


/*----------------------------------
* Manage button if the user does not select an answer
-------------------------------------*/
const hasAnswer = computed(() => answer.value !== null)


/*----------------------------------
* Use watcher to manage question changing and set to null
-------------------------------------*/
watch(() => props.question, () => {
  answer.value = null;
});


/* Manage random postion for choices */
const randomChoices = computed(() => shuffleArray(props.question.choices))


/* Manage question with  timer and not with button */
let timer;
onMounted(() => {
  timer = setTimeout(() => {
    emits('answer', answer.value);
  }, 3_000)
})
onUnmounted(() => {
  clearTimeout(timer);
})




const onAnswer = (event)=>{

  clearTimeout(timer);
  timer = setTimeout(() => {
    emits("answer",answer.value);
  },1000)
}
</script>


<style>
.question {
  padding-top: 2rem;
}

ul li {
  list-style: none;
}
</style>