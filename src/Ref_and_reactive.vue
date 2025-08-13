<script setup>
import { reactive } from 'vue'

const object = reactive({
  count: 1,
  user: {
    name: 'John',
    age: 30
  },
  array: [1,2,3,4,5,6,7,8]
})

function change (){
  object.count++;
}
</script>

<template>
  <div>
    <button @click="change">Click: {{object.count}}</button>
  </div>
</template>

<style scoped></style>