<template>
  <label :for="id" :class="classes">
    <input type="radio"

           name="answer"
           :id="id"
           @change="onChange"
           :value="value"
           :disabled="disabled"
           v-model="model"
    >
    {{ value }}
  </label>
</template>
<script setup>
import {computed} from "vue";

const props = defineProps({
  id: String,
  disabled: Boolean,
  value: String,
  correctAnswer: String,
})

const model = defineModel()
const classes = computed(() => ({
  disabled: props.disabled,
  right: props.disabled && props.value === props.correctAnswer,
  wrong: props.disabled && props.value !== props.correctAnswer && model.value == props.value,
}))


const emits = defineEmits(["change"])
const onChange = (event) => {
  emits("change", event)
}
</script>
<style>
.right {
  color: green;
  font-weight: bold;
}

.wrong {
  color: red;
  font-weight: bold;
}

.disabled {

}
</style>