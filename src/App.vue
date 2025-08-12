<template>
  <header>
    <div class="vue-to-do">
      <h1>My To-Do List</h1>
      <input v-model="newTask" type="text" placeholder="Enter a task please">
      <button @click="addTask">Add</button>

      <ul>
        <li v-for="task in tasks" :key="task.id">
          {{ task.text }}
          <button @click="deleteTask(task.id)">Delete</button>
        </li>
      </ul>
    </div>
  </header>
</template>


<script setup>
import { onMounted, ref, watch } from 'vue';

const newTask = ref("");
const tasks = ref([]);

onMounted(() => {
    //these codes work when app.vue compnent is loaded.
  const saved= localStorage.getItem("tasks")
  if (saved) tasks.value = JSON.parse(saved)
  
})

watch(
  tasks,
  (newVal) => { // thşs code tells what to after data changes
  localStorage.setItem("tasks", JSON.stringify(newVal))
  //turns string to JS Object (JSON)
  },
  { deep:true } //watch nested changes
)

function addTask() {
  if (newTask.value.trim() === "") {
    return;
}
tasks.value.push({
  id: Date.now(),
  text: newTask.value,
  completed: false
}
)
};
//Controlling if empty.

newTask.value = ""
//Clear input after all process

function deleteTask(id){
  tasks.value = tasks.value.filter((task) => task.id !== id);
}
//work

</script>


<style scoped>
.vue-to-do{
  text-align: center;
}

header {
  line-height: 1.5;
}

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
</style>
