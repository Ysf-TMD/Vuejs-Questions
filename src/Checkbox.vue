<template>
  <label >
    <input type="checkbox"
           v-model="model"
           @change="onChange" id="">
    {{label}}
  </label>
</template>
<script setup>
defineProps({
  label: String
})
const model = defineModel();
const emits = defineEmits(["check","uncheck"])
const onChange = (event)=>{
  if(event.currentTarget.checked){
    emits('check',event.currentTarget.checked)
  }else {
    emits('uncheck',event.currentTarget.checked)
  }
}
</script>