<script setup>
import { ref, reactive, computed } from 'vue'
  
  const firstname = ref('Nguyễn Văn Vũ')
  const lastname = ref('Hậu')

  const fullname = computed( {
    get() {
      return firstname.value + ' ' + lastname.value
    },
    set(newValue) {
      [firstname.value, lastname.value] = newValue.split(',')
    }
  })

  const changeFullName = () => {
    fullname.value = 'Nguyễn Văn, B'
  }

</script>

<template>
  <p id="count">{{ firstname }}</p>
  <p id="count">{{ lastname }}</p>
  <p id="count">{{ fullname }}</p>
  <button @click="changeFullName">ChangeFullName</button>
</template>

<style scoped></style>