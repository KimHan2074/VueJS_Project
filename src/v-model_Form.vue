<script setup>
import { ref, reactive, computed } from 'vue'
  const text = ref('Hello')
  const multiLineText = ref('')
  // const checked = ref(false)
   const checkedNames = ref([])
   const radioChecked = ref()
   const selected = ref()
  
</script>

<template>
  <h1>Form Input Bindings</h1>
  <!-- input -->
  <p>Text: {{text}}</p>
  <input type="text" v-model="text"/>
  <!-- v-model nó đã bao gồm :value: để lấy giá trị ô input và @input để set giá trị ô input người dùng nhập vào cho biến text -->
  <!-- v-model nó 2 chiều--> 

  <!-- textarea -->
  <p>MultiLineText: {{multiLineText}}</p>
  <textarea v-model="multiLineText" placeholder="Input your message" />

  <!-- select -->
  <p>Select: {{selected}}</p>
  <select v-model="selected" >
    <option disabled value=''>---Please select one---</option>
    <option>A</option>
    <option>B</option>
    <option>C</option>
  </select>

  <!-- checkbox -->
  <p>Checkbox: {{ checkedNames }}</p>

  <input type="checkbox" id="a" v-model="checkedNames" value="A" />
  <label for="a">A</label>

  <input type="checkbox" id="b" v-model="checkedNames" value="B" />
  <label for="b">B</label>

  <input type="checkbox" id="c" v-model="checkedNames" value="C" />
  <label for="c">C</label>

  <!-- radio -->
  <p>Radio: {{radioChecked}}</p>
  <input type="radio" id="a" v-model="radioChecked" value="A" />
  <label for="a">A</label>
  <input type="radio" id="b" v-model="radioChecked" value="B" />
  <label for="b">B</label>
</template>

<style>

</style>