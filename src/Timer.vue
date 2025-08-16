<template>
<div>Temps : <span class="text-success">Min : {{min}} , sec :   {{time}}</span></div>
</template>
<script setup>
import {onMounted, onUnmounted, ref} from "vue";

const  time = ref(58)
const min = ref(0)
let timer  ;
onMounted(()=>{
  setInterval(()=>{
    if(time.value >= 60 )
    {
      time.value = 0
      min.value ++
    }
    time.value++ ;
  }, 1000)
})


onUnmounted(()=>{
  clearInterval(timer);
})
</script>
