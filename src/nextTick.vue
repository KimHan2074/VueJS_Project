<script setup>
import { ref, nextTick } from 'vue'

const count = ref(0)

const increase = async() => {
  count.value++
  console.log(document.getElementById('count').innerText); //tăng chưa đồng bộ
  await nextTick()
  console.log(document.getElementById('count').innerText); //tăng chưa đồng bộ
}
</script>

<template>
  <p id="count">Count: {{ count }}</p>
  <button @click="increase">Increase</button>
</template>

<style scoped></style>