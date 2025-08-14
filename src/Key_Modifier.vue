<script setup>
import { ref, reactive, computed } from 'vue'
  const submit = () => {
    alert("Form submitted")
  }
  
</script>

<template>
  <input @keyup.enter.alt="submit" placeholder="Nhập tên của bạn"/>
  <button @click.shift="submit">Submit</button>
</template>

<style>

</style>