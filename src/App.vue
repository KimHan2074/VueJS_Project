<script setup>
import { ref, reactive, computed } from 'vue'
  const text = ref('Hello')
  const multiLineText = ref('')
  const checked = ref()
  const checkedNames = ref([])
  const radioChecked = ref()
  const selected = ref()

  const firstOption = ref('first option')
  const secondOption = ref('second option')
  
</script>

<template>
  <h1>Form Input Bindings</h1>
  <!-- input -->
  <p>Text: {{text}}</p>
  <input type="text" v-model.number="text"/>
    <!-- modifier: .trim để loại bỏ những khoảng trắng thừa khi gửi dữ liệu lên -->
    <!-- modifier: .number giúp chúng ta tự động chuyển dữ liệu sang dạng number khi nhập vào ô input. Nếu nhập chữ nó vẫn để type là string chứ k lỗi -->
  <!-- v-model nó đã bao gồm :value: để lấy giá trị ô input và @input để set giá trị ô input người dùng nhập vào cho biến text -->
  <!-- v-model nó 2 chiều--> 

  <!-- textarea -->
  <p>MultiLineText: {{multiLineText}}</p>
  <textarea v-model.lazy="multiLineText" placeholder="Input your message" />
    <!-- modifier lazy có tác dụng khi người dùng nhập xong bấm ra ngoài nó mới cập nhật biến multiLineText -->

  <!-- select -->
  <p>Select: {{selected}}</p>
  <select v-model="selected" >
    <option disabled value=''>---Please select one---</option>
    <option :value="{name: 'Hanna'}">A</option>
    <option :value="{name: 'Hannaaa'}">B</option>
    <option :value="{name: 'Hannie'}">C</option>
  </select>

  <!-- Checkbox -->
  <p>Checkbox: {{ checked }}</p>
  <input type="checkbox" id="a" v-model="checked" true-value="yes" false-value="no"/>

  <!-- Multiple checkbox -->
  <p>MultipleCheckbox: {{ checkedNames }}</p>

  <input type="checkbox" id="a" v-model="checkedNames" :value="firstOption" />
  <label for="a">A</label>

  <input type="checkbox" id="b" v-model="checkedNames" :value="secondOption" />
  <label for="b">B</label>

  <!-- radio -->
  <p>Radio: {{radioChecked}}</p>
  <input type="radio" id="a" v-model="radioChecked" value="A" />
  <label for="a">A</label>
  <input type="radio" id="b" v-model="radioChecked" value="B" />
  <label for="b">B</label>
</template>

<style>

</style>
