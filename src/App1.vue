<template>
  <button
      @click="showTimer = !showTimer"
      class="btn btn-dark mb-3 btn-md px-3 text-white ">
    {{showTimer ? "Hide" : "Show"}}
  </button>
  <Timer v-if="showTimer"/>
  <form action="" @submit.prevent="addTodo">
    <div class=" " >
      <div class="text-end mb-3">
        <button
            :disabled="newTodo.length === 0"
            class="bg-primary btn-sm   btn  rounded-2 text-white ">
          Ajouter
        </button>

      </div>
      <input type="text"
             v-model="newTodo"
             class="form-control  " name="" placeholder="Tache a effectué" id="">

    </div>
  </form>
  <div class="container border text-uppercase border-1 rounded-3 text-center  my-3 text-black col-md-12  py-2"
       v-if="todos.length === 0"
  >
    Vous n'avez pas de taches a faire
  </div>
  <div
      class="mt-4"
      v-else
  >
    <div class="d-flex justify-content-between">

      <label class="col ">
        <input type="checkbox" v-model="hideCompleted">
        Masquer les taches completées
      </label>
      <div class="text-end col  text-success"
           v-if="remainingTodos >0">
        {{ remainingTodos }} tache{{remainingTodos > 1 ? "s" : " "}} a completer
      </div>
      <div class="text-primary" v-else >
        Tous les taches sont bien compltés
      </div>
    </div>

    <hr>
    <ul>
      <li :class="{completed: todo.completed}"
          v-for="todo in sortedTodo "
          :key="todo.date"
      >
        <label>
          <Checkbox
              :label="todo.title"
              v-model="todo.completed"
              @check="console.log('checked')"
              @uncheck="console.log('unchecked')"
          />

        </label>

      </li>
    </ul>

  </div>
</template>
<script setup>
import {computed, onMounted, ref} from "vue";
import Checkbox from "@/Checkbox.vue";
import Timer from "@/Timer.vue";
const todos = ref([])
/*------------------------
* Life cycle components
-----------------------*/
onMounted(()=>{
  fetch('https://jsonplaceholder.typicode.com/todos')
      .then(r=>r.json())
      .then(v => todos.value = v.map(todo =>({...todo , date : todo.id})))
})
const newTodo = ref("")
const addTodo = () => {
  todos.value.push({
    title: newTodo.value,
    completed: false,
    date: Date.now()
  })
  newTodo.value = ""
}
/*-----------------------------
* Manage hiding completed tasks
* ----------------------------*/

const hideCompleted = ref(false )

/*---------------------------
* Sorted todo by completed task
---------------------------*/
const sortedTodo =computed( ()=>{
  console.log('tata')
  const sortedTodo =  todos.value.toSorted((a,b)=>a.completed > b.completed ? 1 : -1 )
  if(hideCompleted.value === true ){
    return sortedTodo.filter(t => t.completed === false  )
  }
  return sortedTodo
})

/*--------------------------------------
 Remaining todos (count the number of non completed tasks)
--------------------------------------*/
const remainingTodos = computed( ()=>{
  console.log("fire up the remaining fn ")
  return todos.value.filter(t=>t.completed === false ).length

})




/*----------------
* Manage Timer
* ----------------*/
const showTimer = ref(true);
</script>

<style>
li {
  list-style-type: none;
  margin-bottom: 10px  ;
}
.completed {
  opacity: .5;
  text-decoration: line-through;
}
</style>