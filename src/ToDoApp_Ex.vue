<script setup>
import { ref, reactive, computed } from 'vue'
  
  const newTodo = ref('')
  const todos = ref([
    {
      id: 1,
      text: 'Learn VueJs'
    },
    {
      id: 2,
      text: 'Learn English'
    },
    {
      id: 3,
      text: 'Build a Todo App'
    },
    {
      id: 4,
      text: 'Learn NodeJS'
    },
    {
      id: 5,
      text: 'Build a courses management page'
    },
    
  ])
  
  const addTodo = () => {
    if (newTodo.value.trim() === ''){
      return 
    }
    const todo = {
      id: todos.value.length + 1,
      text: newTodo.value
    }
    todos.value.push(todo)
    newTodo.value = ''
  }

</script>

<template>
  <div>
    <input type="text" v-model="newTodo" @keyup.enter="addTodo"/>
    <button @click="addTodo">Add Todo</button>
    <ul>
      <li v-for = "todo in todos" :key="todo.id">{{ todo.text }}</li>
    </ul>
  </div>
  <!-- Nếu muốn nhập xong bấm enter nó thực hiện hàm addTodo luôn thì dùng cái này: @keyup.enter="addTodo/Tên hàm add" -->
</template>

<style>

</style>