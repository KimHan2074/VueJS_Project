<script setup>
import { ref, reactive, computed } from 'vue'
  
  const shoppingItems = ref([
    {
      name: 'apple',
      price: 7
    },
    {
      name: 'lemon',
      price: 4
    },
    {
      name: 'orange',
      price: 12
    }
  ])


</script>

<template>
  <!-- Lặp qua mảng
      Lặp qua đối tượng
      Sử dụng với template
      Truy cập vào chỉ số
      Sử dụng Key -->
  <ul>
    <li v-for = "item in shoppingItems" :key="item.name">{{item.name}} - {{ item.price }}</li>
  </ul>
  <!-- VD2 -->
   <span v-for = "n in 10" :key="n">{{ n }}</span>
</template>

<style>

</style>