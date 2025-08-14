<script setup>
import { ref, reactive, computed } from 'vue'
  const count = ref(0)
  const increase = () => {
    count.value++
  }

  const sayHi = (name) => {
    alert (`Xin chào ${name}`)
  }
  

</script>

<template>
  <h1>Events Handling</h1>
  <p>{{count}}</p>
  <!-- <button @click = "count++">Increment</button> -->
   <button v-on:click = "increase">Increment</button>
   <button v-on:click = "sayHi('Nguyễn Vân Vũ Hậu')">Say Hi</button>
</template>

<style>

</style>