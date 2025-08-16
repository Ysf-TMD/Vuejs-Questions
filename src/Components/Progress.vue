<template xmlns="http://www.w3.org/1999/html">
  <div>
    Etape : {{ value + 1 }}/{{ max + 1 }}
    <div class=" mt-3">
      <progress :value="value" :max="max" class="form-control"></progress>
    </div>



  </div>
</template>
<script setup>
defineProps({
  value: Number,
  max: Number
})

</script>